# I/O Completion Model

**Abstract**
This component owns per-process submission and completion rings, the NVMe storage driver, the IOMMU with per-device DMA domains, and the unified asynchronous I/O path. Inputs are validated submission batches from the syscall layer and device completions from interrupts. Outputs are completion entries published to user mode and storage operations in flight.

**Formal Definitions**
```text
RingCap     = u32                // power of two, 256..=4096
PrivIdx     = u32                // the authoritative kernel-side ring index copy,
                                  // validated against every user-published index
                                  // before use (R7-R3-23)

IoRing      = struct {
    id:      RingId,
    lock:    RawSpin,            // THPCS 16.5 field set (R8-R5-5): protects the ring
                                  // halves and the private indices; permitted
                                  // contexts: task only; reentrancy: none; fairness:
                                  // none; never blocks. The per-ring lock is the ring
                                  // class in 20's global order, outside the domain
                                  // class, never held across the transaction class or
                                  // the IOMMU arena's no-acquisition rules (R6-R2-3,
                                  // R8-R4-8)
    sq:      RingHalf,            // user writes entries, kernel consumes
    cq:      RingHalf,            // kernel writes entries, user consumes
    ksq_idx: PrivIdx,             // authoritative kernel copies of the indices (R1-R2-9):
    kcq_idx: PrivIdx,             // every user-published index is validated against
                                  // these before use; a violation returns KErr::Invalid
    owner:   ProcessId,
}

RingHalf    = struct {
    pages:   [FrameId],           // double-mapped: one frame set, two mappings; the
                                  // frame count per half is ceil(cap x entry_size /
                                  // 4096), pinned at ring creation and charged to the
                                  // owner's quota (R8-R2-16)
    head:    AtomicU32,           // consumer index
    tail:    AtomicU32,           // producer index
    cap:     RingCap,
}

Sqe         = struct {           // packed 48 bytes, 8-byte aligned (THPCS 3.8;
                                  // R8-R2-16)
    op:      Op,                  // Read | Write | Sync | NetSend | NetRecv
    handle:  Handle,              // Volume, File, or Socket with matching rights
                                  // (File added, R8-R3-5: the file data plane rides
                                  // io_submit; 55 owns the semantics)
    off:     u64, len: u32,
    buf:     UserPtr,             // validated; page alignment not required
    flags:   SqeFlags,            // SqeFlags = u8: bit 0 NOWAIT, bits 1..=7 reserved
                                  // zero (R8-R2-16)
    user_tag: u64,
}
Cqe         = struct { result: RetWord, user_tag: u64 }   // packed 16 bytes; RetWord is 30's ABI type (R7-R3-23, R8-R2-16)

DmaDomain   = struct {            // created and mapped before the controller is enabled;
                                 // there is no identity mapping window in R1
    dev:     PciAddr,
    arena:   IovaArena,           // per-device IOVA arena: queues mapped at controller
                                  // init, receive frames at posting, header scratch at
                                  // ring creation, per-ring descriptor pools (PRP lists
                                  // and equivalents) carved at ring creation and
                                  // pre-registered so the submission fast path performs
                                  // no per-request map or unmap, pinned user buffers per
                                  // request; removed at ring or device teardown.
                                  // The per-request map/unmap operations take exactly
                                  // the IOMMU arena class of 20's global order —
                                  // acquired under the ring class on the submission
                                  // path and with no other class held on the completion
                                  // path (R8-R4-8)
                                  // (R2-R3-6, R2-R2-14)
}
PoolCapacityRule: worst case one descriptor entry per pinned page minus one, per
in-flight request, bounded by ring capacity (R2-R3-6).
```
The double mapping is a registered unsafe operation (THPCS unsafe operation register) with the contract: the alias pair is created only by this component; both mappings are RW, never X; the frame set is pinned for the ring lifetime; no safe borrow spans both aliases. The direct map (15) and the ABI data alias (30) carry the same register style.

PRP model (R1-R3-6): PRP1 carries the buffer start at an arbitrary offset; PRP2 is either the second page or a pointer to a PRP list of 4 KiB-aligned pages; no contiguity is required anywhere; PRP lists cover arbitrary page counts, so SGL is an optional optimization reported by the device, never a correctness dependency.

**Algorithm**
`io_submit(ring, count)` (R1-R3-7, R1-R2-9):
1. Copy in the SQE batch. Validate every entry: handle resolution and rights, buffer bounds, offset and length overflow. A malformed batch aborts with `KErr::Invalid` and executes nothing.
2. Validate the user-published indices against the authoritative kernel copies: sq.tail monotonic non-decreasing, the difference from the consumed count bounded by capacity, masked at use; a violation returns `KErr::Invalid` with a logged counter; user tampering with kernel-written fields (cq.tail, sq.head) is detected by the same monotonicity check.
3. Pre-pin all entries: `pin` (15) elevates refc for every buffer page and registers the request's IOVA range in the device arena. A pin or map failure before the head advance aborts the whole batch atomically (invariant 6). Pressure discipline (R8-R2-1): an allocator call on this path that observes the memory-pressure shortfall runs stage 1 (clean reclaim, domain and page-cache classes only) in context and otherwise returns KErr::NoMem — the stage-2 writeback is posted to a kworker as deferred work per 80 and never runs under the ring lock.
4. Advance the SQ head with a release store; on KS-A a release store suffices, on KS-B an acquire load is required at the consumer (per-profile rule named per 05).
5. Submit per op class (R5-R3-2): storage ops (Read, Write, Sync) are submitted to the device queue within the syscall; NetSend and NetRecv are enqueued as deferred items to the flow CPU's kworker per 52, which performs the device submission. A per-entry failure at either hop produces an error CQE for that entry before the syscall returns or at the deferred hop's completion; the CQE count always equals the consumed count (invariant 6).

Completion path (in the kworker, never in the ISR; R1-R1-5): the ISR dequeues the completion (acquire load on the device index) and enqueues deferred work; the kworker driver routine reads completions, builds CQEs, and for each request: device completion acknowledgement (acquire), IOMMU unmap of the request's IOVA range, IOTLB invalidation, then unpin (R1-R2-14). After the pins drop, the CQ tail is published with a release store and waiters are woken via the ring's event handle (60). The doorbell store is a release store after the descriptor is fully written (THPCS 13.4); on KS-B a barrier precedes every doorbell store (05).

Teardown of a process with in-flight I/O: the 30 exit composition calls this component's cancel before 25's process_exit runs (25's composition rule, R7-R2-2): cancel, wait for completions; on timeout, the device reset path per THPCS 14.6 (controller disable, queue deletion, re-enable) before unmapping; the wait is bounded by the reset sequence (MAX_BOUNDED_SECTION, 40).

All device-visible memory (queues, posted receive frames, header scratch, per-request descriptor structures including PRP lists, pinned user buffers) is registered in the owning domain before the device can reference it (R1-R3-8, R2-R3-6).

R1 x86-64 DMA paths are cache coherent; the AArch64 port must define its cache maintenance at ownership transitions (THPCS 14.4) (R1-R2-14).

Cost: submission O(n) in batch size, O(1) per entry; completion O(1) per entry plus the unmap. Space: O(capacity) per ring half plus the arena.

**Invariants**
1. Kernel-held ring index copies are authoritative; a user-published index that violates monotonicity or capacity returns KErr::Invalid with a logged counter (enforcement: error; verified in 92 row VP-50-1).
2. A slot is reused only after the consumer published its head with a release store (enforcement: Construct, verified by 92 row VP-50-2; R4-R5-5).
3. A descriptor is never reused while the device may own it; the completion acknowledgement is the ownership transfer back to the CPU (enforcement: Construct, verified by 92 row VP-50-2; THPCS 14.5; R4-R5-5).
4. A pinned frame holds its refc and its IOVA mapping for the entire duration the device can address it; the teardown order is acknowledgement, unmap, IOTLB invalidate, unpin (enforcement: audit; the order is the check).
5. Ring pages are RW, never X; the double mapping is registered (enforcement: panic).
6. A failed io_submit before the head advance leaves all rings, pins, and arena state unchanged; after the head advance, every consumed entry receives exactly one CQE (enforcement: error).
7. The sibling-unmap race has a defined outcome: pins own the frame for the device's benefit and the device owns the content until the acknowledgement; the frame is released only after the pin drops, whatever the mapping state (enforcement: audit; stated as the defined behavior, R1-R3-5).

**Integration Points**
Depends on: 10 (frames), 15 (pin, unpin, direct map, accessors for the SQE copy), 40 (MSI-X, deferred work), 60 (event handles, waits), 05 (fences, per-profile doorbell ordering). Handle and ring-ownership resolution at the 30 composition point (00); no 25 edge exists (R6-R1-3, R7-R5-1).
Depended on by: 52 (net ops ride the same rings), 55 (page cache fill and writeback), 30 (entry), 70 (init: controller and ring bring-up).
Signatures at the boundary:
```text
fn io_ring_create(cap: RingCap) -> Result<Handle, KErr>
fn io_submit(ring: Handle, n: u32) -> Result<u32, KErr>
fn io_wait(rings: &[Handle], timeout: u64) -> Result<ReadySet, KErr>   // max 63 rings
fn io_cancel(ring: Handle, tag: u64) -> Result<(), KErr>
```

**Known Limitations**
Maximum 8 NVMe namespaces and 8 network ports in R1. Ring capacity is fixed at creation. io_cancel is best-effort for in-flight device requests; completed work is reported normally and cancel returns the final state. A ring handle transfers wholly; there is no shared submission across processes in R1. One outstanding batch per initiator per ring; concurrent submissions from one process serialize at the ring lock.
