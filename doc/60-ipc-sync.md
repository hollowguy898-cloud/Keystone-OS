# IPC and Synchronization

**Abstract**
This component owns user-facing wait and wake operations, event objects, and shared memory grants; the pipe construct is a user-runtime protocol over grants and waits owned by 65 (R8-R4-7). Inputs are wait calls with timeouts, wake calls, and grant operations. Outputs are completed waits, published wakes, and mapped shared regions.

**Formal Definitions**
```text
GrantMap     = struct {           // defined here (R6-R1-8); placement fixed R7-R5-7
    target:   ProcessId,
    range:    VRange,
    // per-page mapping references tracked in the region records
}

Grant       = struct {
    id:       GrantId,            // owned here (00)
    lock:     RawSpin,            // THPCS 16.5 field set (R8-R1-9, R8-R5-5): protects
                                  // the grant object, the mappings list, epoch, and
                                  // dead; permitted contexts: task only; reentrancy:
                                  // none (any hold raises preempt_count); fairness:
                                  // none; never blocks; never held across an
                                  // allocation (R5-R1-5)
    frames:   [FrameId; 32],      // the creation references, held by the grant
                                  // object; mappings hold their own per-page
                                  // references (R5-R4-1); capacity 32,
                                  // exhaustion KErr::NoMem (R5-R1-5)
    mappings: [GrantMap; 32],     // fixed capacity, no allocation under the lock
    perm:     Perm,               // r and w only in R1; x is never granted
    epoch:    u64,                // revocation generation
    dead:     AtomicBool,
}

Event       = struct {
    id:       EventId,            // owned here (00)
    set:      AtomicBool,         // manual or auto reset per flag
}

WaitBucket  = struct {
    lock:     RawSpin,            // THPCS 16.5 field set (R8-R1-9): protects the
                                  // waiter list; permitted contexts: task and
                                  // kworker (the timeout callback); reentrancy:
                                  // none (any hold raises preempt_count);
                                  // fairness: none; never blocks; bounded, no
                                  // allocation under this lock
    waiters:  List<Waiter>,
}
Waiter      = struct {
    task:     TaskId,
    key:      u64,
    deadline: Option<u64>,
    state:    enum { Waiting, Fired, Cancelled },
}
WaitOutcome = enum { Woken, TimedOut, Spurious }   // the wait's return vocabulary:
                                                  // Woken for a wake, TimedOut for the
                                                  // deadline, Spurious for a park abort
                                                  // whose waiter was already resolved
                                                  // (R7-R1-3, R7-R1-20)
```
Ordering claims in this document follow the 05 per-profile rule (R2-R3-12): on KS-A a release store suffices at each publication named below; on KS-B pair it with an acquire load per 05.

256 futex buckets indexed by a bit-mix of the user address. The bucket lock is the only lock in a futex operation, taken after every other lock class in the 20 global order.

**Algorithm**
`wait_compare(addr, expected, timeout)`: timeout is ns; timeout = 0 performs the step-2 value check and returns WaitOutcome::TimedOut without parking when the value still matches (an immediate poll); unbounded waits are not accepted in R1 (R8-R1-14).
1. Hash the address to a bucket; take the bucket lock.
2. Re-read the user word through a bounded fault-safe accessor; a difference from `expected` returns `KErr::Again` without parking.
3. Insert a Waiter, drop the lock, park the task (20) with the timer armed for the timeout; a failed timer arm fails the wait with the arm's error (KErr::Busy propagates to the caller): the wait never proceeds untimed, so the timeout protection is never silently removed (R6-R1-5, R7-R1-5).
4. On wake or timeout, retake the lock, remove the waiter (idempotent when already Fired or Cancelled), and return the matching WaitOutcome: Woken for a fired waiter, TimedOut for the deadline, Spurious for a park abort whose waiter was already resolved (R7-R1-3). The park-timer lifecycle (R6-R1-5): the timer is never cancelled on wake; the timeout callback carries the bucket key and waiter identity, checks the waiter state under the bucket lock, and is a no-op unless the waiter is still Waiting, in which case it releases the bucket lock and only then calls the 20 wake path (which takes the target rq lock) — mirroring the futex-wake discipline verbatim, so the bucket lock is never held while acquiring another class (R8-R1-16); a late fire for an early-completed wait is harmless.

`wake(addr, count)`: under the bucket lock, mark up to count waiters Fired FIFO and collect their task identifiers; drop the lock; then wake each collected task through the 20 wake path (R7-R1-2): a wake that finds the target on_cpu (the park window) sets wake_pending under the target rq lock and sends ipi_resched and performs no enqueue, and a wake that finds the target queued performs the idempotent enqueue and clears any observed bit; the futex wake never directly enqueues an on_cpu task (20 invariant 7). User-side protocol: the mutator performs an atomic RMW with release semantics on the word, then calls wake; the kernel-side acquire on bucket access pairs with it (THPCS 16.3, 16.4). The kernel does not verify the user-side release; misuse degrades to a missed wake covered by the timeout (documented limitation, 60 invariant 5 class). The bucket lock is the only lock in wait_compare; wake acquires the bucket lock alone, collects the woken task identifiers, drops it, and only then calls the 20 wake, which takes rq locks: the bucket lock is never held while acquiring another class (R5-R1-8, R6-R4-6).

Grant lifecycle:
1. `grant_create(as, range, perm)`: the interface takes a range in the granter's address space, not raw frame numbers. Residency contract (R7-R4-1): the range is resolved through the granter's own fault path first (task context, the AS lock dropped per 15's fault discipline), so every covered page is resident before the walk; a page that cannot be resolved fails the call with the fault path's error and nothing is retained. Domain rule (R3-R4-1): the range must lie entirely in the user half below the kernel boundary, must exclude the fixed ABI pages, and the walk reads region records under the AS lock, requiring every covered page to be covered by a user-kind region record (Anon, File, Shared) whose effective perm satisfies the request; any Device, Kernel, or supervisor mapping in the range rejects the call with KErr::Perm. Frame collection (R8-R4-2): inside the single AS-lock section that validates the region records, the kernel reads the present PTEs of the covered range to collect the FrameIds (this is the purpose the residency step serves) and completes every retain before releasing the AS lock; a non-present PTE encountered in the section (a raced unmap/remap) aborts with KErr::Again and the caller re-runs the residency step; the region-record check remains the sole source of kind and perm validation. The kernel retains one reference per frame (10) and records the frames in the grant object. perm is r and w only; a w grant requires a writable user-kind region of kind Anon, Shared, or File shared in the granter's AS (the granter of a File shared region holds the write right, 55); a File private region is grantable read-only only, and a w request covering one returns KErr::Perm (R7-R4-2). grant_create does not release the granter's charge: the charge follows the references the granter holds (25) until they drop (R3-R2-3, R8-R2-5).
2. `grant_map` (R4-R1-2, R5-R1-1, R5-R5-2): take the target AS lock; take the grant lock inside it (AS precedes grant); validate the epoch. If dead, release the grant lock, remove nothing (nothing was inserted), release the AS lock, and return KErr::Perm. If live, insert the region record with perm = max_perm = the grant perm (R7-R4-12: the mprotect ceiling for a grant-mapped Shared region is the grant perm recorded at map time, so a grantee cannot widen above the granted authority through 15's mprotect), record (target, range), release the grant lock, release the AS lock. Nothing is ever published for an unvalidated epoch: a revoke that completes inside the window has already snapshotted or dropped the mapping record, and the 15 fault path's dead-grant check (KErr::Fault on a dead grant) is the defense in depth. A racing map either records before the epoch advance and is torn down by the revoke, or fails.
3. `grant_revoke` (R4-R1-2, R4-R4-1): under the grant lock, if dead is already set, release the lock and return KErr::Perm (idempotent rejection) without advancing the epoch and without any reference drop: the creation-reference drop executes at most once per grant lifetime (R8-R2-2). Otherwise advance the epoch and set dead, then iterate the mappings list in place under the same lock (no allocation; the epoch protects against concurrent modification, R5-R1-5); release the lock; the MemGrant handle is invalidated at revoke (the handle slot's generation advances, so a stale handle resolves to nothing; R8-R2-2). Then for each entry: revalidate against the current region table (kind Shared with this grant's id); a partial unmap has split the recorded entry, and narrow remnant entries match by range (R4-R2-3); unmap each valid entry through the 15 shootdown path (holding no other lock across the wait); after the acknowledgement, take the grant lock to remove the record (idempotent). After the loop completes, drop the grant's creation references once, for every frame in the grant's list, regardless of entry count, and release the frames' charges with no lock held above the domain lock (R3-R2-3, R5-R4-1, R6-R2-1). The quiescence wait is bounded by MAX_BOUNDED_SECTION plus SAFE_POINT_INTERVAL (40; R8-R1-7). The grantee's unmap of a Shared region removes and splits the grant's recorded entries after dropping the AS lock (15; R4-R2-3) and drops the mapping's own per-page references (R5-R4-1).
4. Handle close (R8-R2-4): closing the last MemGrant handle performs grant_revoke's full path (epoch advance, mapping teardown by shootdown, single creation-reference drop, charge release) — handle-close of the last reference is revoke; closing a handle that is not the last reference drops only the handle-table reference and changes nothing. The 30 exit composition therefore re-checks the exiting process's handle table for MemGrant entries after 25's teardown step 1 stops all tasks, so a grant created by a sibling task after the composition's revoke enumeration is still revoked exactly once.

Grant.mappings is a fixed-capacity structure, 32 entries per grant, exhaustion returning KErr::NoMem; the grant lock is never held across an allocation (R5-R1-5).

Pipes (R8-R4-7, R8-R1-15): the pipe is a user-runtime protocol owned by 65 — a ring buffer over pages granted through sys_grant_ops, synchronized by wait_compare on the ring's fill and drain words (per-call timeout in ns, the wait_compare contract above; expiry returns KErr::TimeOut with no data consumed, R1-R4-21), with wake on the counterpart word after every transfer; the blocking rules are symmetric — a reader on an empty ring and a writer on a full ring both wait with the same per-call timeout class, and each transfer wakes the counterpart. This component owns the primitives only (grants, wait, wake); no pipe object or pipe operation exists in the kernel or on the syscall surface.

Cost: bucket operations O(1) amortized (list insert and removal O(1)); grant_create O(pages x (log n + fill cost)) with pages <= 32; grant_map O(log n) region insert; grant revoke O(mappings) plus the shootdown. Space: O(waiters) per bucket, O(mappings) per grant, O(32) frames per grant (R8-R2-14).

**Invariants**
1. A waiter is on exactly one bucket list; state transitions are Waiting to Fired or Waiting to Cancelled, never back (enforcement: Construct, verified by 92 row VP-60-2; R4-R5-5).
2. No process exits with a waiter still enqueued; teardown drains buckets before freeing the task record (enforcement: audit; the 30 exit composition drains the buckets before 25's process_exit runs, R7-R2-2).
3. A grant's perm is r and w only, never wider than the granter's own mapping perm at grant time; a revoke removes every recorded mapping before the references drop, and the creation references drop exactly once per grant lifetime — via revoke or via closing the last handle, never both (enforcement: Construct, verified by 92 row VP-60-1; R4-R5-5, R8-R2-2, R8-R2-4).
4. The bucket lock is held only across bounded, non-blocking operations (enforcement: audit).
5. The wake protocol pairs with a user-side release; an unpaired wake is a documented limitation, not a kernel-enforced invariant (enforcement: audit-only class).

**Integration Points**
Depends on: 10 (grant references via retain), 15 (grant mapping, shootdown unmap, accessors for the user-word read; permitted cycle, 00: this document owns the grant objects read by the 15 Shared fault path; 15 owns the mapping install called here), 20 (park, wake, quiescence_wait). Handle transfer and rights checks happen at the 30 composition point (00).
Depended on by: 30 (wait ops), 50 (completion waits), 52 (socket readable events), 65 (services), 70 (init: bucket table bring-up).
Signatures at the boundary:
```text
fn wait_compare(addr: UserPtr, expected: u64, timeout: u64) -> Result<WaitOutcome, KErr>
                                              // timeout ns; 0 = poll without parking
                                              // (R8-R1-14)
fn wake(addr: UserPtr, count: u32) -> Result<u32, KErr>
fn event_create(auto: bool) -> Result<Handle, KErr>
fn event_set(h: Handle) -> Result<(), KErr>
fn grant_create(as: &AddressSpace, range: VRange, perm: Perm) -> Result<Handle, KErr>
fn grant_map(h: Handle, at: VAddr) -> Result<(), KErr>
fn grant_revoke(h: Handle) -> Result<(), KErr>
```

**Known Limitations**
No named objects in R1; all IPC objects are reached through handles passed at spawn or transferred with the transfer right. Futex hashing is fixed at 256 buckets; contention on one bucket is a measured cost, not tuned in R1. One grant may be mapped by several targets at several vaddrs; all are recorded, so revocation cost grows with the mapping count. A grant covers at most 32 pages (128 KiB); larger shared regions are not supported in R1 (R6-R1-9). A wait whose timer arm fails returns the arm's error to the caller (KErr::Busy); it never proceeds untimed (R6-R1-5, R7-R1-5). The kernel provides no pipe object; pipes exist only as the 65 runtime protocol (R8-R4-7).
