# Interrupts, Time, and Entropy

**Abstract**
This component owns the interrupt controllers, interrupt delivery, deferred work buckets, the clock source, timers, the timekeeper, and the entropy pool that supplies the DRBG. Inputs are device interrupts, timer deadlines, clock read requests, and entropy samples. Outputs are delivered ISRs, deferred work executed by the per-CPU kernel workers (20), fired timers, published clock values, and random bytes.

**Formal Definitions**
```text
IrqVector   = u8                 // usable range 32..=254; vectors 0..=31 are
                                 // architecturally reserved for exceptions; 255 is
                                 // reserved for the local APIC spurious/error vector
                                 // (R7-R3-19)
IsrWcet     = 2_000 ns           // justified worst-case bound per registered ISR,
                                 // verified at qualification (row PC-40-1); the p99.9
                                 // distribution is supporting evidence (row PC-40-2)

WorkBucket  = struct {
    ring:     [DeferredWork; 256],
    seq:      [AtomicU32; 256],   // per-slot publication tags (R7-R3-2)
    head:     AtomicU32,          // consumer index, owned by the local kworker
    resv:     AtomicU32,          // reservation counter, fetch_add by every producer
}
DeferredWork = struct { fn_ptr: fn(ctx: &WorkCtx), ctx: WorkCtx }
WorkCtx     = struct { a: u64, b: u64, c: u64, d: u64 }  // opaque callback payload (R7-R1-20)

TimerEvent  = struct {
    id:        TimerId,
    deadline:  u64,               // monotonic ns
    kind:      TimerKind,
    target:    TimerTarget,
}
TimerKind   = enum { OneShot, OnIdle }   // OnIdle fires at the next idle entry (R7-R1-20)
TimerTarget = enum { Task(TaskId), Flow(SockId), Kernel }  // (R7-R1-20)
ClockKind   = enum { Monotonic, Realtime, ResolutionNs }   // clock_read selectors (R7-R1-20)
IrqId       = u32                // registered interrupt handle (R7-R1-20)
WcetBound   = u64                // ns; the registered ISR's justified worst case (R7-R1-20)
IrqCtx      = struct { vector: IrqVector, tsc: u64 }  // read-only ISR context (R7-R1-20)
ClockSource = struct { kind: enum { Tsc { hz: u64 } } }   // invariant TSC mandatory (01);
                                                          // HPET is the boot calibration
                                                          // reference, not a source; KS-B
                                                          // will use the architectural
                                                          // generic timer, unimplemented

EntropyPool  = struct {           // executed by this component per 80's policy
    state:   CsprngState,         // ChaCha20-based DRBG
    estimate: AtomicU64,          // bits of entropy mixed, per 80's credit table
    health:  HealthTests,         // RDRAND startup and continuous tests (01)
}
```
Per-CPU state: x2APIC base (MSR access; no MMIO window under x2APIC), one timer min-heap (capacity 4096) under an interrupt-disabling local lock (THPCS 17.4; THPCS 16.5 field set, R8-R1-9: protects the heap array and the armed-deadline word; permitted contexts: any, with local interrupts disabled; reentrancy: none; fairness: none; never blocks — interrupt-disable is the blocking answer), one WorkBucket, one kworker (20), the per-CPU interrupt stack 8 KiB (no IST selector; software depth-test switch, R4-R3-2), the NMI stack 4 KiB (IST2), the double-fault stack 4 KiB (IST3). The per-CPU fixed arrays (the heap, the bucket, the stacks, the NMI buffers) are statically placed in the kernel image: no runtime allocation and no failure path exist for them (R7-R3-14; the 80 register rows U1 and U6 record the same rule for the two ABI pages, R8-R4-12).

Ordering claims in this document follow the 05 per-profile rule (R2-R3-12, R4-R3-8).

Design parameters (recorded here, per the 90 boundary rule):

| Parameter | Value |
|---|---|
| ISR_WCET | 2000 ns |
| SKEW_TOLERANCE | 200 ns cross-CPU, checked every SKEW_CHECK |
| SKEW_CHECK | 60 s |
| TIMEKEEPER_INTERVAL | 1 ms |
| RESEED_INTERVAL | 300 s after first seed |
| FIRST_SEED | 256 bits |
| WATCHDOG_PING_INTERVAL | 30 ms (3 x SAFE_POINT_INTERVAL) |
| STALL_PING_COUNT | 5 recorded pings: the quiesce_gen read unchanged across the 4 successive ping intervals between the first and last compared ping (a 120 ms comparison span) with in_idle clear; the no-false-stall condition is MAX_BOUNDED_SECTION < (STALL_PING_COUNT - 1) x WATCHDOG_PING_INTERVAL (R8-R1-2, R8-R3-6, R8-R4-1) |
| MAX_BOUNDED_SECTION | 100 ms (the device reset path, which polls with interrupts enabled; safe-point-bound waits are bounded by MAX_BOUNDED_SECTION plus SAFE_POINT_INTERVAL; an explicit safe-point check is required between consecutive bounded sections, R8-R1-2) |
| MAX_IRQOFF | 1 ms: no ring-0 path holds interrupts disabled longer; shootdown waits are bounded by the target's interrupt-disabled stretch (MAX_IRQOFF) plus IPI delivery latency (R8-R3-11) |

**Algorithm**
Exception table (R3-R3-8, R5-R3-1): #PF is split by ring and fixup (R4-R3-1): ring-3 origin routes to 15's fault path (15 handles ring-3 faults only); ring-0 origin inside a registered accessor fixup region returns through the fixup to the accessor's error path, yielding KErr::Fault; ring-0 origin elsewhere is a kernel panic. Ring-3 #GP, #UD, #NM, #XM, #MF, #SS, #DE, #BP, #OF, #AC, and #DB (user TF) terminate the task with KErr::Fault and an audit event; the same vectors from ring 0 are a kernel panic under the no-unwind policy (no debugger exists in R1, so ring-0 #DB panics). Every architecturally defined vector not listed (#BR, #TS, #NP, reserved 9 and 15, and vectors 20..=31) carries the same default policy: from ring 3 it terminates the task with KErr::Fault and an audit event; from ring 0 it is a kernel panic (R7-R3-20). #MC (vector 18) halts with a declared message on the current stack; no IST is assigned (R6-R3-1). 05's bring-up sets CR4.MCE and clears CR0.AM so #AC cannot arise from user AC (R6-R3-1). No IST is assigned to #PF: ring-3 faults enter on the current task's stack via TSS.rsp0 (05).

Platform device drivers owned here (R3-R3-4, R3-R4-2): the PS/2 keyboard controller (initialization and ISR through the 05 pio abstraction at ports 0x60 and 0x64, IRQ1 via the IOAPIC platform path) exposing a bounded key-event queue; the serial console (init and write). The framebuffer is mapped by the kernel at spawn as a Device region (15) for the console service; this component owns no framebuffer registers.

Interrupt entry (all PCIe devices use MSI-X; IOAPIC serves the ACPI SCI, the platform path, and PS/2):
1. The entry stub saves scratch registers; if nesting depth is 0 it switches to the per-CPU interrupt stack; higher-priority vectors may nest, handled by the stack switch. Interrupt nesting is bounded: R1 allocates five vector classes (device, timer, platform, the shootdown IPI, and the resched IPI, 05), so the worst-case interrupt-stack nesting depth is 5; the irq_register contract carries a per-ISR stack bound (default 1 KiB) alongside the WCET, and the registration-time check sums the nested frames, the entry stubs, and the two IPI stub frames against the 8 KiB interrupt stack (THPCS 5.9; R7-R3-16, R8-R1-6, R8-R3-17). Same-vector re-entry on the same CPU is prevented by local APIC in-service blocking; source masking, when needed, uses the device's MSI-X per-vector mask bit (R1-R1-16, restored by R4-R3-2). Ring discipline (R2-R3-3): the stub tests the interrupted ring from the saved frame; if ring 3, swapgs; on return to ring 3, swapgs before iretq; kernel-origin interrupts perform no swapgs. The NMI path uses the 05 discovery mechanism, which is GS-free end to end, so the NMI interval performs no swapgs in either state (R3-R3-3).
2. The ISR runs within its registered WCET bound: no allocation, no blocking, no lock that a task context can hold. Interrupt context performs only lock-free per-CPU publication (the bucket slot reservation and release-published tag per the multi-producer discipline below, the accounting delta into per-Cpu fields, and, for the timer ISR, the fired-deadline event into per-Cpu state) and then returns. The timer ISR never extracts the expired-event list from the heap: the kworker extracts the expired events under the local lock before the callbacks run, consistent with invariant 5 (R7-R3-17). The publication is consumed at the interrupt return only when the interrupted context is task context with preempt_count zero; a nested ISR return never consumes, leaving the bits for the outer return; while preempt_count is nonzero the consumption defers to the next safe point, bounded by the declared bounded critical sections (MAX_BOUNDED_SECTION) rather than SAFE_POINT_INTERVAL (R2-R1-1, R4-R1-1, R7-R1-1). The interrupt return to a task context with preempt_count zero also increments quiesce_gen (05): combined with the scheduler's heartbeat rule (20 arms a deadline at least every SAFE_POINT_INTERVAL on every busy CPU with no nearer deadline, R8-R1-2), every busy CPU outside a bounded section advances quiesce_gen at least every SAFE_POINT_INTERVAL, so the only healthy long-gap case is a single bounded section, bounded by MAX_BOUNDED_SECTION with the required safe-point check between consecutive sections. Work that does not fit is enqueued as DeferredWork; a full bucket is logged once per source with a coalescing counter and the ISR falls back to polling the device at the next timer tick (declared degradation).
3. Bucket enqueue (multi-producer, R7-R3-2, R7-R1-11, R8-R3-1, R8-R1-1): the producer reserves a slot with fetch_add on resv; all index comparisons (the full test, the tag equality, and the head advance) are modulo-2^32 on the u32 counters, and the in-flight bound (resv - head) mod 2^32 < 256 is the invariant that keeps a ring slot's successive tags distinct (R8-R4-11). If the reservation exceeds head by 256 the bucket is full and the producer still publishes its reservation as a no-op item (a reserved null fn_ptr the consumer drops in O(1)), so the in-order consumer never wedges on an unpublished index (the no-wedge argument: every reservation index is published, as an item or a no-op, and head advances past both; R8-R1-1, R8-R3-1); an overflowing ISR additionally applies the declared degradation above (polling at the next timer tick), and a task-context producer, including defer_to, returns KErr::Busy and the caller retries in task context. Otherwise the producer writes the item into ring[i mod 256] and release-publishes the slot tag seq[i mod 256] = i + 1. The consumer (the kworker) acquires the tags and consumes the slots in reservation order: slot j is consumable when seq[j] == head + 1 (modulo 2^32), and head advances with each consumption, so no reservation is lost, no partially written slot is observed, and one overflow event never blocks later items. The enqueue sets the per-Cpu dwork_pending bit; the safe point activates the kworker (20). Deferred work, including timer callbacks, executes in the kworker's task context only, never in interrupt context; a firing timer removes its event from the heap and its callback runs as a DeferredWork item carrying the TimerEvent (R2-R1-1, invariant 8 of 20); if the kworker's own bucket enqueue of an extracted timer event returns KErr::Busy, the kworker re-inserts the event into the heap with a retry deadline one SAFE_POINT_INTERVAL ahead and re-extracts it there, so a fired event's callback is delayed but never dropped (R8-R1-8; VP-40-1's predicate includes it).

NMI context: NMI handlers take no locks, allocate nothing, are bounded, write only to NMI-safe per-CPU ring buffers, and read quiesce_gen and in_idle, never incrementing either (R2-R1-6). NMI uses in R1: the watchdog only (R5-R1-6). Watchdog policy (design parameters, R6-R1-6, R6-R3-2, redesigned R7-R1-1, R7-R3-1, R7-R3-5): the watchdog runs on the housekeeping CPU: its kworker arms a OneShot at WATCHDOG_PING_INTERVAL and, on each fire, sends an NMI to every monitored CPU (including itself, via the ICR self-delivery) through the 05 ICR NMI send; the LVT timer stays in TSC-deadline mode serving the scheduler deadlines and the timer heap, so no timer resource is double-booked (R7-R3-5). The stall test reads (in_idle, quiesce_gen) per ping: a CPU with in_idle set is healthy (a halted CPU is healthy by definition; quiesce_gen also advances at every idle hlt-wake, 20), and a CPU is stalled when the quiesce_gen read is unchanged across the STALL_PING_COUNT - 1 = 4 successive ping intervals between the first and last compared ping (a 120 ms comparison span; 5 recorded pings) with in_idle clear. Derivation (THPCS 57.25 item 10, recorded; R8-R1-2, R8-R3-6, R8-R4-1): the maximum healthy quiesce_gen gap with in_idle clear is one MAX_BOUNDED_SECTION (100 ms; the safe-point check between consecutive bounded sections and the interrupt-return increment bound every other busy gap by SAFE_POINT_INTERVAL, and the 20 heartbeat rule covers FIFO RT and any task without a nearer deadline), and the no-false-stall condition MAX_BOUNDED_SECTION (100 ms) < (STALL_PING_COUNT - 1) x WATCHDOG_PING_INTERVAL (4 x 30 ms = 120 ms) holds with 20 ms margin. On a stalled CPU the handler writes the record only (CPU id, in_idle, the quiesce_gen read, a TSC timestamp) to its NMI buffer; it mutates no shared scheduler state. NMI buffer protocol (R7-R1-13, R7-R3-12, R8-R1-10): fixed-size 32-byte records, single writer per CPU (the NMI handler), single consumer (the housekeeping CPU's kworker, the drain owner of every NMI buffer), a writer-owned release-published head and a consumer-owned tail, capacity 64 records, drop-newest-and-count on overflow (the writer never touches the consumer-owned tail; a lost-record counter records the drop), so both indices keep strict single ownership; a stalled CPU's continued writes are safe against the remote drain by construction. The housekeeping kworker drains the buffers in task context, applies the removal of the stalled CPU from the online set under the 30 publication seqlock, publishes cpu_online, and excludes the CPU from wake targeting and balancing; 70 records this as the one sanctioned post-boot change to the online set. Removal consequences (R7-R3-13): before publishing the removal the housekeeping kworker reprograms the NIC RSS table to disable the removed CPU's queues (52); sockets owned by the removed CPU are reset with an audit event by the housekeeping kworker (a one-time relaxation of 52's flow-CPU rule, recorded there); the removed CPU's reassembly entries are expired and their charges released; its armed timer deadlines are dead (the heap is abandoned with the CPU). When the drain path itself is stalled, the record waits for the next successful drain; a stalled housekeeping CPU halts watchdog servicing entirely (recorded limitation). NMI-reentrant facilities: the NMI buffers and read-only quiesce_gen and in_idle access; everything else is prohibited.

Clock: invariant TSC mandatory, calibrated at boot against HPET; cross-CPU synchronization uses a boot-time handshake and a SKEW_CHECK periodic skew check. The monotonic contract: per-CPU non-decreasing at all times; cross-CPU reads monotonic within SKEW_TOLERANCE. Resync is forward-only: rate adjustment or forward steps, never backwards. Rollover and resolution (R7-R1-21): at any R1-calibrated TSC frequency (>= 500 MHz) the 64-bit TSC wraps after no fewer than 2^64/500 MHz >= 1168 years and the u64 ns clock after 2^64 ns >= 584 years, so no R1 deployment reaches either horizon, and the boundary behavior is the resync rule's forward step (never backwards); the resolution is one TSC tick, quantized to 1 ns at publication (the TSC figure corrected, R8-R1-13). The timekeeper runs on the housekeeping CPU set, publishes to the ABI data page seqlocks (30) every TIMEKEEPER_INTERVAL, and accepts bounded step-monotonic realtime adjustments from the time service (65).

Timer programming: on each event completion or enqueue, if the new earliest deadline is earlier than the armed deadline, reprogram by calling timer_reprogram (05) with a release store. timer_arm and timer_cancel are local-only: events are armed on the calling CPU's heap, and no remote reprogram exists in R1; 52 hands socket timer operations to the flow CPU's kworker as deferred work, which also places the send path's TCP state on the flow CPU (R3-R1-4). An idle CPU keeps its own heap and arms its local deadline to the earliest event; there is no migration in R1. OnIdle events fire at the next idle entry. Overflow beyond 4096 pending events returns KErr::Busy to the arming caller and is not retried implicitly; clients declare their own fallback (52 declares the retransmission scan).

Entropy (executed by this component per 80's policy): sources are RDRAND (mandatory, 01; credited 1:1 after startup and continuous health tests) and aperiodic interrupt timing (device completions, keyboard, network; fixed-period timer interrupts excluded; the sampled quantity is the TSC read at interrupt entry; credit 1 bit per 1000 aperiodic interrupts; the per-sample bound of 1 bit and the exclusion of periodic sources are recorded in 80's credit table, the recorded-assumptions artifact, R7-R4-7). Mixing: concatenation and SHA-256 into the DRBG seed. getrandom returns KErr::Again before the first seed (FIRST_SEED); reseed every RESEED_INTERVAL after first seed. Runtime health-test failure (R3-R4-6): on a continuous failure the source is quarantined (no further credit, samples discarded), an audit event is written through the LogRing, the DRBG serves only until its declared reseed bound and then returns KErr::Busy with that documented meaning, and the estimate resets to zero at each successful reseed.

Heap operations: insert and extract O(log n); drain of k events O(k log n). Bucket operations O(1) amortized. Space: O(4096) per CPU for the heap, O(256) for the bucket, fixed for the DRBG state.

**Invariants**
1. The monotonic clock is per-CPU non-decreasing at all times; cross-CPU reads are monotonic within SKEW_TOLERANCE (enforcement: audit; the SKEW_CHECK observes it).
2. An armed LAPIC deadline is never later than the earliest pending event deadline (enforcement: Construct, verified by 92 row VP-40-1).
3. An ISR never allocates, never blocks, and never acquires a lock that a task context can hold; interrupt context performs only lock-free per-CPU publication (enforcement: audit, checked by the Tether source audit, THPCS 49; R2-R1-13).
4. WorkBucket items are visible to the consumer only after the slot's release-published tag equals the consumer's expected index; no reservation is lost, no partially written slot is observed, and every reservation index is published (as an item or an overflow no-op) so head advances past every index, under any number of concurrent producers including overflow (enforcement: Construct, verified by 92 row VP-40-2; R7-R3-2, R8-R3-1, R8-R1-1).
5. Every timer event fires at most once; firing removes it from the heap before the callback runs, and the callback runs in the kworker, never in the ISR, and runs at least once (delayed, never dropped, on bucket exhaustion, per the re-insert rule; R8-R1-8) (enforcement: Construct, verified by 92 row VP-40-1).
6. Deferred work executes in task context only (enforcement: panic).
7. NMI handlers take no locks, allocate nothing, and read quiesce_gen and in_idle without incrementing either (enforcement: panic).
8. Entropy is never served before the DRBG is seeded (enforcement: error KErr::Again).
9. in_idle is set only inside the idle body's pre-hlt section and cleared at every hlt exit before any other kernel code runs; a CPU is excluded from the stall test only while in_idle is set (enforcement: panic; the 91 sustained-idle and bounded-section watchdog cases are the checks; R8-R4-5).
10. The NMI buffer is a single-writer/single-consumer ring: a record is visible to the drain only after the writer's release-published head advance; overflow drops the newest record and increments a lost-record counter; a record is never partially observed (enforcement: Construct, verified by 92 row VP-40-3; R8-R4-5, R8-R1-10).
11. quiesce_gen advances at every interrupt return to a task context with preempt_count zero, in addition to every safe point, schedule, and idle hlt-wake, so every busy CPU with an armed heartbeat or slice deadline advances quiesce at least every SAFE_POINT_INTERVAL (enforcement: Construct; the 91 bounded-section and FIFO-RT watchdog cases check the resulting gap bounds; R8-R1-2).
12. The platform key-event queue is bounded; overflow drops and counts, never blocks the ISR (enforcement: audit; 65's invariant 6 mirrors it; R8-R5-8).

**Integration Points**
Depends on: 05 (per-Cpu areas, IST stacks, vectors, timer_reprogram, ICR NMI send, fences), 01 (mandatory features via handoff data from 70; handoff-data class, 00), 20 (kworkers, safe-point publication). Permitted cycle (00): 40 and 20 (40 owns the WorkBucket and registers its drain entry point; 20 owns the kworker executor).
Depended on by: 20 (preemption timer, tick accounting), 30 (ABI data values, getrandom), 50 (MSI-X, deferred completions), 52 (flow timers, retransmission), 65 (console input platform path, time adjustments), 70 (init: vectors, per-CPU state bring-up). Shootdown vectors are 05's.
Signatures at the boundary:
```text
fn irq_register(dev: PciAddr, vec: IrqVector, isr: fn(&IrqCtx),
                wcet: WcetBound) -> Result<IrqId, KErr>
fn timer_arm(deadline: u64, k: TimerKind, t: TimerTarget) -> Result<TimerId, KErr>
fn timer_cancel(id: TimerId) -> Result<(), KErr>
fn clock_read(kind: ClockKind) -> Result<u64, KErr>
fn getrandom(out: &mut [u8]) -> Result<(), KErr>
fn defer(w: DeferredWork) -> Result<(), KErr>          // local enqueue
fn defer_to(cpu: CpuId, w: DeferredWork) -> Result<(), KErr>
// defer_to (R6-R3-4, R6-R4-4, R7-R3-2, R7-R1-11, R8-R1-5): reserve a slot on
// the target bucket with fetch_add, write the item, release-publish the slot
// tag, set the target's dwork_pending bit, and send ipi_resched
// unconditionally for every remote deferral (one IPI per remote deferral,
// off the submission hot path, closing the strand race); a full target
// bucket publishes the overflow no-op and returns KErr::Busy to the caller,
// which retries in task context; 20's consumption rule applies unchanged to
// remotely set bits; VP-40-2's domain includes one remote producer
```

**Known Limitations**
The SKEW_CHECK is polling, not continuous. Timer heap capacity 4096 per CPU. Legacy PIC is not supported; IOAPIC serves the ACPI SCI, the platform path, and PS/2 only. NMI serves the watchdog only in R1 (R6-R1-7, R6-R3-3, R6-R5-5). A stalled housekeeping CPU halts watchdog servicing; the audit trail holds the last drained records (R7-R1-1). The ISR_WCET figure is a bound verified at qualification (PC-40-1), not a percentile claim (THPCS 42.2). The aperiodic-interrupt credit rate is a recorded assumption (80) with no RDRAND-absent fallback: RDRAND is mandatory (01).
