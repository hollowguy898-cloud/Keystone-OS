# Network Stack

**Abstract**
This component owns the kernel-resident Ethernet, IPv4, IPv6, TCP, and UDP paths and the socket object model. Inputs are submission ring entries for send and receive, device completions, and socket operations. Outputs are delivered data in socket buffers, transmitted frames, and socket state transitions.

**Formal Definitions**
```text
Socket      = struct {
    id:       SockId,
    proto:    enum { Tcp, Udp },
    local:    EndPoint, remote: EndPoint,
    state:    TcpState,           // TCP only; UDP sockets are always Ready
    rx:       BoundedQueue<FrameId>,  // receive frames allocated from 10, charged to the
                                  // owning process's charged counter as kernel buffers
                                  // (25); cap 1024 frames (R7-R3-24);
                                  // ByteQuota is a
                                  // sub-limit inside the process frame quota, not an
                                  // independent budget (R2-R4-2)
    tx_q:     BoundedQueue<PinSet>,   // pinned user frames awaiting completion
    quota:    ByteQuota,          // per-socket sub-limit, default 4 MiB
}
EndPoint    = struct { addr: IpAddr, port: u16 }
IpAddr      = enum { V4([u8; 4]), V6([u8; 16]) }   // owned here (R8-R5-4)
TcpState    = enum { Closed, Listen, SynSent, Established, CloseWait, Closing, LastAck, TimeWait }  // owned here (R8-R5-4)
SockStats   = struct { drops: u64, bytes: u64, rtt_us: u64, cwnd: u32 }  // owned here (R8-R5-4)
FlowKey     = struct { src: IpAddr, dst: IpAddr, proto: u8, ports: (u16, u16) }
// hashed to a CPU via the RSS table published by the NIC; the kernel does not rehash
```
Checksum offload matrix (R1-R3-9). Devices on the supported list must provide the RX-verify and TX-compute offloads marked required; the stack computes or verifies elsewhere:

| Path | IPv4 header | TCP/UDP over IPv4 | TCP/UDP over IPv6 |
|---|---|---|---|
| RX verify | software (mandatory) | device required | device required |
| TX compute | software (mandatory) | device requested | device requested |

The TX descriptor carries two offload request bits (header checksum, L4 checksum) (R1-R3-9). Loopback reports checksum-not-offloaded in both directions, so the RX fallback verifies and the TX path computes before posting. The software fallback is one pass over the frame, O(frame length), fixed work per byte; the bound is this statement (THPCS 43.2).

**Algorithm**
Receive path (MSI-X completion on the RSS queue CPU):
1. The NIC DMAs into a posted receive frame (one frame per packet, headroom 128 bytes, MTU 1500 base; no jumbo frames).
2. The ISR dequeues the completion and hands the frame to the kworker on the same CPU; the stack processes in the kworker's task context (50).
3. Header parse in place with the per-protocol validation table below; every field access is preceded by a bounds check against the validated received length (enforcement: audit).
4. TCP processing on the flow CPU: lookup by FlowKey, apply the state machine, enqueue the frame in rx. At capacity, the frame is dropped and counted per socket; the stack never blocks in interrupt or deferred context.
5. Wake the socket's readable event; `recv` copies out through the buffer (one copy from the socket's receive frame, a 10-allocated kernel buffer charged to the owning process, to user memory; zero-copy grant receive is not implemented in R1; R8-R4-14).

Per-protocol validation table (R1-R4-19), checked in this order, each failure drops and counts:

| Layer | Checks (in order) | Bound |
|---|---|---|
| Ethernet | ethertype in the supported set; frame length at least the header | fixed |
| IPv4 | version; IHL >= 5; IHL*4 <= total length; total length <= received and >= IHL*4; segment length = total length - IHL*4, computed only after the check | fixed |
| IPv6 | version; payload length + 40 <= received (the payload length excludes the fixed 40-byte header, so the bound is checked against the received frame length minus 40); extension chain at most 8 headers, each length field bounded; segment length = payload length minus the extension-header chain bytes consumed, computed after the chain bound check (R3-R4-9, R7-R3-3) | chain <= 8 |
| IPv6 fragments | dropped and counted (no reassembly in R1) | fixed |
| IPv4 fragments | reassembly per the design below (R4-R4-2) | table cap 64 entries; datagram cap 64 KiB |
| TCP | data offset >= 5, data offset*4 <= segment length (segment length as defined in the IPv4 row for IPv4-carried segments and in the IPv6 row for IPv6-carried segments; R3-R4-9) | fixed |
| UDP | length field <= segment length and >= 8 (segment length as defined by the carrying IP row; R7-R3-3) | fixed |

Header definitions per row: Ethernet header is the fixed 14 bytes; the full IPv4 header is IHL*4 bytes; the fixed IPv4 part is 20 bytes; the UDP header is 8 bytes (R2-R4-14).

Send path (R4-R1-4): the submitting io_submit validates and pins the user pages (pinning stays on the submitting CPU) and enqueues a NetSend deferred item to the flow CPU's kworker; the kworker builds the segment headers from the socket state on the flow CPU (in the per-CPU header scratch, registered in the NIC's DmaDomain at ring creation, 50), requests the marked offloads, and posts the pinned set with a release-store doorbell (a barrier precedes the doorbell on KS-B, 05); completion drops the pins. All socket state manipulation is flow-CPU only, satisfying invariant 5. Congestion control: CUBIC. PC-52-2 now includes the deferral hop (90).

Retransmission timers ride the flow CPU's timer heap; on `KErr::Busy` (heap full), the flow CPU falls back to a bounded periodic retransmission scan once per RTT estimate, which degrades timing but preserves reliability (declared degradation, R1-R3-16).

IPv4 reassembly design (R4-R4-2, R5-R4-2, R5-R5-4): each partial datagram is keyed to the first fragment's RSS queue CPU; non-first fragments are handed to that CPU's kworker as deferred work, so one CPU owns each entry and the expiry timer is armed and cancelled locally (40's local-only rule). Owner discovery (R7-R3-18): the receiving CPU of a non-first fragment looks the owner up in a fixed-size, read-mostly map keyed by (src, dst, id, proto), written by the first fragment's CPU with a release store and read with an acquire load before the defer_to handoff; the map has 64 slots with round eviction and a drop-and-count overflow. The expiry callback drops by TimerId and treats absence as already completed (idempotent). The table cap is 64 concurrent datagrams, the datagram cap 64 KiB, the expiry 30 s; per-entry and table-cap overflow drop and count. Any overlapping fragment is rejected and counted (reject-and-count; R5-R5-7). Frames are charged to the destination socket's owning process once the flow is resolvable, and to the global kernel reassembly charge bucket declared in 25 before that: the bucket's 4 MiB limit is the enforcing bound — fragment admission checks KernelReassemblyCharge and drops-and-counts on breach, so the 64-CPU worst case is bounded at 4 MiB system-wide and the per-CPU table caps are secondary (R8-R3-4); the bucket is counted against the kernel reserve. Charge lifecycle (R7-R2-15): the bucket charge releases in the same step that a completed datagram's frames are enqueued to the socket queue (the process charge then applies), and at drop-and-count and expiry in the same step the frames are freed. Synchronization: the per-CPU entry tables are single-owner after the handoff and carry no lock; the owner map is the lock-free read-mostly structure above; no page-cache lock is involved (the per-volume page-cache class does not apply to reassembly; R7-R3-18, R7-R4-19). Watchdog interaction (R7-R3-13): when the 40 watchdog removes a CPU, the housekeeping kworker expires that CPU's reassembly entries (releasing their charges) and resets its sockets with an audit event, a one-time relaxation of the flow-CPU rule recorded here; the removed CPU's RSS queues are disabled in the NIC table before the removal is published.

Cost: parse O(1) per header with the chain bound; flow lookup O(1) hash; send path O(1) per segment plus the copy. Space: O(rx cap + tx queue) per socket.

**Invariants**
1. A frame handed to the stack is delivered to a socket queue, forwarded (not in R1), or dropped with a counter; never leaked, never double-enqueued (enforcement: audit).
2. Every header field access is preceded by a bounds check against the validated received length, per the table (enforcement: audit; the table is the check list).
3. A pinned send frame stays pinned until the device completion acknowledgement; the pin list is per request tag (enforcement: Audit: checked by the loop inventory at implementation; THPCS 14.2; R4-R5-5).
4. Socket queues are bounded by quota; the stack never blocks interrupt or deferred context on a full queue; socket-queued frames are excluded from page-cache eviction until delivered or dropped with a counter (enforcement: audit; R2-R4-2).
5. TCP state transitions are driven only on the flow CPU for a given socket; no two CPUs process one socket concurrently (enforcement: Audit: checked by the Tether source audit; R4-R5-5).

**Integration Points**
Depends on: 10 (receive frames), 25 (socket handles and queue charges), 15 (accessors for the recv copy), 40 (flow timers, deferred work), 50 (rings, completions, pinning, header scratch domain), 60 (socket readable events, waits), 05 (doorbell ordering, fences).
Depended on by: 30 (socket ops), 65 (the network service), 70 (init: NIC bring-up). The time service supplies bounded step-monotonic adjustments to 40.
Signatures at the boundary:
```text
fn socket_create(proto: Proto, local: EndPoint) -> Result<Handle, KErr>
fn socket_connect(h: Handle, remote: EndPoint) -> Result<(), KErr>
fn socket_stats(h: Handle) -> SockStats        // drops, bytes, rtt, cw
```

**Known Limitations**
Wired Ethernet only in R1; the supported NIC list requires MSI-X, multiple queues, and checksum offload per the matrix. IPv4 reassembly operates within the declared caps (64 concurrent datagrams, 64 KiB per datagram, 30 s expiry; R5-R5-3); IPv6 fragments are dropped and counted. `recv` performs one copy; grant-mapped zero-copy receive is deferred. No forwarding, no VLAN, no ECN in R1. Loopback is a virtual device on the same submission path.
