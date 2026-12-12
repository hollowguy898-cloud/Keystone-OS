# Physical Frame Allocator

**Abstract**
The frame allocator owns all physical memory after boot. It provides frame allocation and release per NUMA domain, a per-CPU fast path, and accounting. Inputs are allocation requests with order and domain; outputs are `FrameId` values or typed errors. It consumes the boot memory map and hands frames to every kernel subsystem.

**Formal Definitions**
```text
FrameId     = u64                 // reference: owned by 00; frame i covers
                                  // [i*4096, i*4096+4096)
Order       = u8                  // 0..=10; block size 4096 << order bytes,
                                  // max 4 MiB; max_order = 10 (R7-R2-1)
DomainId    = u8                  // NUMA domain index, 0..=7
NCPUS       = 64                  // the declared CPU maximum (00; R7-R2-11)

FrameState  = enum { Free, Owned, Magazine(u8 /*cpu*/), Reclaim, Boot }

FrameWord   = u64                 // the single atomic word per frame (R2-R2-1):
                                  // bits 56..63 state tag, bits 0..31 refc, bits 32..55
                                  // spare — for Magazine frames bits 32..37 hold the
                                  // owning CpuId and bits 38..55 are zero; spare bits
                                  // are zero in every other state (R8-R2-11). Every
                                  // transition is a CAS on this word; there is no
                                  // separate state or refc field.

FrameMeta   = struct {
    word:     AtomicU64,           // FrameWord
    order:    u8,                  // order of the block this frame heads, or 0
    domain:   DomainId,
}                                   // there is no head_of field: the caller routes
                                    // split-block operations through the head FrameId
                                    // carried by 15's Region.head only (R4-R2-2,
                                    // R5-R2-7, R6-R4-8)

BuddySpan  = struct {             // buddy-managed span: 4 MiB aligned, 2^k frames
    base:     FrameId,             // base % 1024 == 0
    count:    FrameId,             // power of two frames, at most 1024 (one 4 MiB
                                  // core, matching 70's span construction;
                                  // R7-R2-1)
}
EdgePool    = struct {            // non-coalescing order-0 pool for span remainders
    frames:   FreeList,
}
KernelReserve = struct {          // carved at handoff (70 records the construction),
    frames:  [FrameId; 512],      // owned by this component, never handed to the
    len:     u16,                 // magazine or buddy paths; allocated only to callers
                                  // carrying a reserve token granted to the 80 reclaim
                                  // paths and the 50 reset path (R8-R2-8); the console
                                  // path's frames are inside this pool, which 80 cites
}
Domain      = struct {
    lock:    RawSpin,            // THPCS 16.5 field set (R8-R5-5): protects spans,
                                  // edges, buddy, free_count, and DomainStats;
                                  // permitted contexts: task only; reentrancy: none
                                  // (any hold raises preempt_count); fairness: none;
                                  // never blocks
    spans:    Vec<BuddySpan>,
    edges:    Vec<EdgePool>,       // remainders, never coalesced
    buddy:    Buddy,
    live:     AtomicI64,           // owned frames, atomic updates outside the domain lock
    mags:     [PerCpuMag; NCPUS],  // per-CPU frame cache, capacity 32
}
Buddy       = struct {
    free:     [FreeList; 11],
    free_count: [AtomicI64; 11],
}
PerCpuMag   = struct {
    frames:   [FrameId; 32],       // LIFO, local to one CPU
    len:      u8,
}
DomainStats = struct {            // updated under the domain lock
    largest_free_bytes: u64,       // the largest free block in bytes (R7-R2-10)
    total_free_bytes:   u64,       // all free frames in bytes
    free_count:   [i64; 11],
    mags_held:    i64,
    peak_live_bytes: u64,          // updated under the domain lock at each live
                                  // increment (R8-R2-9, THPCS 9.8)
    alloc_failures: [AtomicI64; 11],  // per order, incremented on each Err return
                                  // (R8-R2-9, THPCS 9.8)
    frag_ratio:   u64,             // 65536 - ((largest_free_bytes << 16) /
                                  // total_free_bytes), Q16; multiply before divide;
                                  // 0 when total_free_bytes is 0 (R7-R2-10)
}
```
Transition table (all transitions are single CAS operations on FrameWord; R2-R2-1):

| From | To | Guard | Ordering |
|---|---|---|---|
| (Free, 0) | (Magazine, 0) | domain lock held at refill | release on unlock |
| (Magazine, 0) | (Owned, 0) | pop with preemption disabled | Acquire on the CAS |
| (Owned, n) | (Owned, n+1) | retain: single CAS | Acquire on the CAS |
| (Owned, n) | (Owned, n-1) | drop_ref: single CAS; at zero the releasing CPU completes the free under the domain lock; a checked subtraction at refc 0 returns KErr::Invalid | release at domain unlock |
| (Owned, 0) | (Reclaim, 0) | free: single CAS; a concurrent duplicate free fails the CAS and returns KErr::Invalid | Acquire on the CAS |
| (Reclaim, 0) | (Free or Magazine, 0) | CAS winner completes free | release on list insert |
| (Boot, any) | any | never; boot frames are not allocatable | none |

**Algorithm**
`alloc(order, domain) -> Result<FrameId, KErr>`:
0. Pressure check at entry, before any lock and before the domain lock is ever taken (R8-R2-1): read the summed free counter; a return that would cross the 80 reserve observes the shortfall — stage 1 (clean reclaim: domain and page-cache classes only, both inside the ring class in the 20 order) may run in this context, the stage-2 writeback is never run here (the shortfall observer posts it to a kworker as DeferredWork and arms the 40 OneShot per 80), and an allocator call made from inside a reclaim path returns KErr::NoMem instead of recursing (the in-reclaim guard, a per-task flag). A caller carrying a reserve token (80's reclaim paths, 50's reset path) allocates from the KernelReserve pool and never observes the shortfall (R8-R2-8).
1. If order is 0 and the magazine for the domain is non-empty, pop with preemption disabled; CAS the word from (Magazine, 0) to (Owned, 0); update live with an atomic increment. Cost O(1), no locks.
2. If the magazine is empty, refill up to 32 frames under the domain lock from the buddy, folding edge-pool frames into the magazine when the buddy is empty at order 0 (R2-R2-10); release the lock before returning.
3. Buddy allocation: find the smallest order `o >= order` with a non-empty list, remove the head, split down; then transition every covered frame of the returned block to (Owned, 0), all inside the same alloc critical section (domain lock on the buddy path, preemption disabled on the magazine path) (R3-R2-1, R4-R2-2). Buddy arithmetic in frame units: buddy = head ^ (1 << order); the computed buddy is checked in-span (inside the same BuddySpan as the head) and in-domain before any coalesce or split (R7-R2-1). `live` is updated by 2^k for an order-k allocation.
4. Any failure returns Err with no state mutation (transactionality; verified in 92 row VP-10-1).

`free(frame, order)`:
1. Look up FrameMeta; CAS the word from (Owned, 0) to (Reclaim, 0). A mismatched state or order returns `Err(KErr::Invalid)`; this is the double-free and wrong-order guard, and the CAS makes it atomic against concurrent duplicate frees.
2. The CAS winner inserts into the magazine if order is 0 and space exists (with preemption disabled on the owning CPU); an edge-classified frame whose magazine is full inserts into the edge pool under the domain lock (R6-R2-6); otherwise the winner coalesces upward under the domain lock while order is below max_order (10), the computed buddy lies inside the same BuddySpan as the head, and that buddy is Free at the same order: coalescing is intra-span by precondition, because the XOR buddy relation is valid only inside one aligned power-of-two span, never across spans (R7-R2-1). The terminal free (and drop_ref's zero transition, step 3) decrements live by 2^order under the same atomic discipline as the increment (R7-R2-9). Edge classification is decidable by geometry: a frame is edge-classified when it lies inside none of the domain's BuddySpans, a binary search against Domain.spans, which is sorted by base (R3-R2-8, R7-R2-9).
3. `drop_ref(frame)`: CAS from (Owned, n) to (Owned, n-1); at zero the releasing CPU completes the free path.

All magazine accesses (pop, insert, refill write) run with preemption disabled on the owning CPU (R2-R2-13).

Quiescence for the accounting identity (invariant 6): observed under the domain lock, or when all CPUs of the domain have advanced quiesce_gen (05) since observation began. The identity: `total = free lists + edge pools + magazines + owned` (R2-R2-10).

Worst case is O(max_order) through the buddy path; the magazine path is O(1); the free-path edge classification is O(log s) in the span count (binary search over the sorted span table; R7-R2-9). Space is O(max_phys/4 KiB) for FrameMeta plus O(64 * 32) frames in magazines.

Translation record (THPCS 57.25, concise; R7-R2-8): (1) requirement: allocate and free physical frames in power-of-two orders with bounded fragmentation and O(1) amortized hot paths. (2) interpretation: a buddy system over 4 MiB-aligned spans with per-CPU magazines for the order-0 hot path and a non-coalescing edge pool for span remainders. (3) domains: order 0..=10, frame counts per span at most 1024, refc 0..=2^31-1. (4) preconditions: the XOR buddy relation holds only inside one aligned power-of-two span (intra-span, R7-R2-1); every free carries the correct order; the boot allocator is retired before first use. (5) algorithm: single-CAS FrameWord transitions plus magazine and buddy paths as specified. (6) selection: one atomic word per frame beats separate state and refc fields (one cache line, no torn pairs); magazines beat pure buddy for the order-0 rate. (7) rejected alternatives: per-frame mutexes (space and contention), lazy coalescing (fragmentation unbounded without a pass). (8) representation: FrameWord bit layout as declared; DomainStats in Q16. (9) intermediate ranges: refc cannot reach 2^31 — page tables are quota-charged (15), handles are bounded 4096 per process with at most one grant reference each, grants are 32 entries, and rings are capacity-bounded, so the worst retain count is bounded orders of magnitude below the field width, and the checked subtraction at refc 0 is the overflow backstop (R8-R2-12); counts by span size; frag_ratio by 65536. (10) correctness argument: the transition table's guards make every illegal transition fail the CAS; the accounting identity closes at quiescent points. (11) termination: the coalesce loop runs at most max_order times (the order bound and the intra-span guard terminate it, R7-R2-1); the split loop likewise. (12) invariants: items 1 through 6 below. (13) implementation decisions: preemption-disabled magazine access; domain lock for the buddy path. (14) optimization: magazine refill batch 32; edge pool avoids cross-span unrepresentable blocks. (15) verification evidence: VP-10-1 through VP-10-5 (92); the frame-alloc fuzz target (91, two CPUs). (16) limitations: no compaction or migration; contiguous allocations above 4 MiB unsupported. Mathematical guarantees (transition-table totality, the accounting identity at quiescence, the intra-span buddy relation) are distinct from implementation guarantees (the CAS discipline) and empirical observations (VP rows are bounded searches; the fuzz target is testing) (R8-R2-12).

**Invariants**
1. A frame is in exactly one of: a free list, an edge pool, a magazine, the Owned state, Reclaim (transient, between the free CAS and the list insert), the KernelReserve pool, or Boot (enforcement: panic; 92 row VP-10-2; R8-R2-10, R8-R2-8).
2. No frame appears in two free lists; in-span free blocks at the same order are merged before insertion completes, and no coalesce crosses a span boundary (enforcement: Construct, verified by 92 row VP-10-2; R7-R2-1).
3. A failed alloc leaves all counters, lists, pools, magazines, and metadata unchanged (enforcement: error; 92 row VP-10-1).
4. Frames marked Boot are never returned by alloc; the boot allocator is retired before the first task-context allocation and later use panics. Boot-region retention: boot services code, boot services data, and loader data are marked Boot at handoff until the owning device is reset and its DmaDomain attached (70's quiescence step), then released (R2-R4-3) (enforcement: panic).
5. The accounting identity `total = free + edges + magazines + owned` holds at every quiescent point (enforcement: audit; 92 row VP-10-3).
6. For a split huge block the caller routes through the head FrameId carried by 15's Region.head only: every retain, drop, and free passes the head, the head is freed only when the last sub-mapping drops, the split operation elevates the head's refc to the live sub-mapping count in one stated step, and the last-drop free winner resets every covered frame's word (the word only; there is no head_of field) before list insertion (R3-R2-1, R4-R2-2) (enforcement: Audit: a caller obligation, checked by the Tether source audit; 92 row VP-10-5).

**Integration Points**
Depends on: 05 (per-CPU areas, quiesce_gen). Consumes Handoff data from 70 (memory map, region retention table; handoff-data class, 00).
Depended on by: 15 (alloc, free, retain, drop_ref), 20 (kernel, worker, and idle stacks), 25 (frame quotas, charged counter), 50 (pin frames), 52 (receive frames), 55 (page cache frames), 60 (grant references via retain), 70 (init: handoff, boot-region retention release).
Signatures at the boundary:
```text
fn alloc(order: u8, dom: DomainId) -> Result<FrameId, KErr>
fn free(frame: FrameId, order: u8) -> Result<(), KErr>
fn retain(frame: FrameId) -> Result<(), KErr>
fn drop_ref(frame: FrameId) -> Result<(), KErr>
fn stats(dom: DomainId) -> DomainStats
```

**Known Limitations**
No compaction or migration; fragmentation control is: none in R1, bounded by the 4 MiB maximum order and the absence of compaction; frag_ratio makes the degradation observable (THPCS 10.5). Contiguous allocations above 4 MiB are not supported. Magazine refill batch 32 is fixed. FrameMeta false sharing is an open measurement: recorded in 91 (INV-FS-1), trigger at first hardware qualification. There are no dma or below4g flags: with a mandatory IOMMU (01) no consumer needs below-4-GiB physical placement (R2-R2-15).
