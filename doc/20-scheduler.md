# Scheduler

**Abstract**
The scheduler owns runnable tasks, per-CPU runqueues, class policy (EEVDF fair and real-time), load balancing, the context switch, kernel worker tasks, and the safe-point, cancellation, and quiescence mechanism. Inputs are task spawn, wake, yield, cancel, and timer events. Outputs are the next task to run on each CPU and completed context switches.

**Formal Definitions**
```text
SchedClass  = enum { Fair, Rt { prio: u8 } }   // prio 0..=31, 0 highest

Task         = struct {
    id:        TaskId,
    class:     SchedClass,
    weight:    u32,               // Fair only; nice -20 (most urgent) maps to weight
                                  // 1024 (largest share), nice +19 maps to weight 88
                                  // (smallest share); the direction is pinned by a
                                  // 91 scheduler-suite case (R7-R1-8)
    rr:        bool,              // RT within-priority round robin flag (R2-R1-8);
                                  // RR quantum equals the slice floor
    ve:        i64,               // signed virtual eligibility time, virtual ns (the
                                  // scaled unit: weight-scaled by 1024/weight per
                                  // item 3); negative while
                                  // the task holds credit; carried unchanged across
                                  // sleeps; initialized to the target runqueue's vtime
                                  // at first enqueue (zero initial lag); rebased in
                                  // signed arithmetic at every enqueue onto a
                                  // different runqueue (R4-R1-7, R5-R1-2);
                                  // SetWeight does not change it (R2-R1-10)
    ve_base:   u64,               // the vtime of the runqueue the task was last
                                  // accounted on, virtual ns; initialized to the target
                                  // runqueue's
                                  // vtime at the task's first enqueue (with ve, zero
                                  // initial lag); recorded at every sleep dequeue and
                                  // every migration; every rebase updates it to
                                  // vtime_dst atomically with the enqueue
                                  // (R5-R1-2, R6-R1-4)
    wake_pending: AtomicBool,    // set by wake only when the task is observed on_cpu
                                  // (the park window: self-dequeued, not yet blocked;
                                  // R7-R1-3); a queued observation performs the
                                  // idempotent enqueue itself and clears any observed
                                  // bit under the same lock; the park sequence rechecks
                                  // it after self-dequeue (R5-R1-3)
    slice:     u64,               // ns granted for the current turn, minimum SLICE_FLOOR
    vd:        i64,               // recomputed at each enqueue: ve + slice * 1024 / weight,
                                  // signed like ve so a credited task never wraps
                                  // (R2-R1-4, R5-R1-4); the tree and all comparisons
                                  // use signed ordering
    cpu:       CpuId,
    as:        AddressSpace,
    ctx:       TaskCtx,           // callee-saved regs, XSAVE area, user GS base (05)
    on_cpu:    AtomicBool,        // true while running or being switched out; set false
                                  // only after the ctx save completes; wake on an on_cpu
                                  // task defers the enqueue to the switching CPU
}

RunQueue     = struct {
    lock:      RawSpin,           // task-context only: ISRs never acquire it; the tick
                                  // handler publishes accounting into per-Cpu fields and
                                  // the interrupt-return safe point performs all runqueue
                                  // mutations (R2-R1-1); reentrancy: none (any hold
                                  // raises preempt_count); fairness: none; never blocks
                                  // (THPCS 16.5 field set, R7-R1-19)
    fair:      AugRbTree,         // keyed by vd; per-subtree minimum vd among eligible
                                  // nodes (ve <= rq.vtime)
    rt:        [RtList; 32],      // FIFO or RR per task flag (R2-R1-8)
    nr_running: u64,
    load:      AtomicU64,         // weighted runnable sum: the balancing metric
    vtime:     u64,               // per-rq virtual clock, virtual ns (scaled unit);
                                  // advanced at the safe point by
                                  // delta_ns * 1024 / total_weight, min 1 when
                                  // total_weight > 0; not advanced while only the idle
                                  // task runs (R2-R1-11); range analysis below (R7-R1-7)
}

IdleTask     = struct {           // one per CPU; not on any runqueue; not counted in
    ctx:       TaskCtx,           // nr_running, load, or total_weight; picked only when
}                                 // the local queue is empty after the pull attempt

KWorker      = struct {           // one per CPU; the deferred-work execution entity
    task:      TaskId,            // Fair class, weight 1024
    bucket:    *WorkBucket,       // owned by 40 (permitted cycle, 00)
    budget:    u64,               // KWORKER_BUDGET per activation, per-item check
}

RtWindow     = struct {           // trailing 1000 ms RT accounting, 8 slots of 125 ms
    slots:    [AtomicI64; 8],     // RT ns consumed per slot
    cur:      AtomicU32,          // current slot index, rotating
}
```
Design parameters (recorded here, per the 90 boundary rule; R2-R1-14):

| Parameter | Value |
|---|---|
| SLICE_FLOOR | 750_000 ns |
| RT_WINDOW | 1000 ms, 8 x 125 ms slots |
| RT_LIMIT | 937 ms of RT per trailing 1000 ms, prorated by covered length: deny dispatch when the sum is at or above RT_LIMIT x L/1000, L the covered length (875 to 1000 ms). Derivation (recorded per THPCS 57.25 items 9-10; R4-R1-3, R8-R1-4, R8-R3-10, R8-R4-4, R8-R5-3): the worst true 1000 ms window holds RT <= (1000 - L) + RT_LIMIT x L/1000 + OVERSHOOT, maximized at L = 875 (the expired slot all-RT): 125 + 937 x 0.875 + 10 = 954.875 ms, delivering Fair at least 45.125 ms >= RT_FAIR_GUARANTEE (45 ms), where OVERSHOOT <= SAFE_POINT_INTERVAL (10 ms) is the eviction overshoot from the pre-arming minus SAFE_POINT_INTERVAL and the phase-locked 125 ms recheck; the reserve (1000 - 954.875 = 45.125 ms) is published rounded up to the 0.5 ms recording quantum as 45.5 ms (slot accounting itself is ns-accurate; the 0.5 ms quantum is the publication granularity of this figure only) |
| RT_FAIR_GUARANTEE | 45 ms Fair per 1000 ms window (target 50; 5 ms allowance for projection and delivery) |
| SLICE_MAX | 4_000_000 ns |
| SLICE_RULE | slice = clamp(SLICE_FLOOR * 1024 / weight, SLICE_FLOOR, SLICE_MAX): 750 us at weight 1024, SLICE_MAX at weight 192 and below; lower-weight tasks get longer turns, heavier tasks keep the floor (R3-R1-10, R4-R1-9, R4-R5-3) |
| KWORKER_BUDGET | 2_000_000 ns |
| SAFE_POINT_INTERVAL | 10 ms maximum between safe points |
| BALANCE_THRESHOLDS | Smt 12.5 percent, Llc 25, Package 25, Numa 50 (load delta ratio to authorize a pull) |
| BALANCE_PERIOD | 64 ms at full imbalance decaying to 512 ms at equilibrium |

TaskConfig, TaskParam, WakeFlags owned here:
```text
TaskConfig = struct { as: AddressSpace, entry: VAddr, stack: VRange, affinity: Option<CpuId>,
                      class: SchedClass, weight: u32, rr: bool }
TaskParam  = enum { SetWeight(u32), SetClass(SchedClass) }
WakeFlags  = struct { preempt_if_outranks: bool }   // evaluated on the wake path (below)
```

**Algorithm**
Fair class policy (complete EEVDF):
1. vtime advances at every interrupt return from the per-CPU accounting delta; eligibility: a task is eligible when ve <= rq.vtime under signed comparison; ve carried unchanged across sleeps (lag carry), and the carried credit is clamped at every wake: on every wake enqueue (same-runqueue and cross-runqueue, after any rebase) ve = max(ve, vtime_rq - slice x 1024 / weight), so a sleeper's catch-up credit is bounded by one slice's virtual advance, uniformly and independently of which runqueue it wakes on (R8-R1-3). ve is rebased in signed arithmetic at every enqueue onto a different runqueue, whether by pull migration or by wake placement: ve_new = ve_old - ve_base + vtime_dst (R3-R1-1, R4-R1-7, R5-R1-2); ve may go negative under credit. The rebase preserves the eligibility offset E = ve - ve_base exactly: E_new = ve_new - ve_base_new = ve_old - ve_base_old; the relative lag between two tasks is the signed difference of their offsets (E_a - E_b), which every rebase preserves (R7-R1-6).
2. At each enqueue after service: vd = ve + slice * 1024 / weight. The pick selects the eligible task with minimum vd; when the local queue is non-empty and no node is eligible, pick the node with minimum ve and run it; while it is the only runnable task its ve and vtime advance at equal rates, so eligibility may not restore until another task arrives: the fallback rule, not eligibility restoration, is what guarantees progress (R3-R1-1, R4-R1-8).
3. After service of s ns: ve += s * 1024 / weight.
4. Maintenance cost: O(k log n) per vtime advance for k eligibility flips; O(log n) amortized per pick. The tree stores per-subtree minimum vd among eligible nodes and per-subtree minimum ve among ineligible nodes, so the maintenance pass descends to the flipping nodes without scanning (R3-R1-12).

Range analysis (THPCS 57.8; R7-R1-7): the signed comparison ve <= rq.vtime is defined only while vtime < 2^63. The worst advance rate is delta_ns x 1024/88 (a single minimum-weight task), about 11.6x wall time, so the i64/u64 wrap horizon is 2^63 virtual ns / 11.6 >= 25 years of continuous operation; the clocks originate at zero at boot, no R1 deployment reaches the horizon, and all scheduler arithmetic is checked arithmetic that halts with a declared message on overflow (THPCS 3.3). Rebase intermediates (R8-R5-2): E = ve - ve_base grows by slice x 1024/weight per consecutive slice and is re-recorded at every sleep dequeue and migration, so E <= 11.6 x (service since the last record) and the rebase sum E + vtime_dst is bounded by ~23.2 x T_boot, halting (checked arithmetic) near 2^63/23.2 ~= 12.6 years of worst-case continuous operation — still unreachable in R1, with the checked-arithmetic halt as the backstop. The wake-time credit clamp (item 1) additionally bounds the credit vtime - ve at one slice's virtual advance at every wake. The RT throttle arithmetic operates on bounded window sums (at most 1000 ms of ns), i64-safe by construction.

Translation record (THPCS 57.25, concise; R7-R1-6, R7-R2-8 class): (1) requirement: proportion-fair sharing with latency-optimal virtual deadlines (EEVDF). (2) interpretation: each task accrues virtual time at rate 1024/weight of wall service; eligibility gates the pick; the earliest virtual deadline wins. (3) domains: weight 88..=1024, slice 750 us..4 ms, vtime/ve virtual ns per the range analysis. (4) preconditions: total_weight > 0 whenever vtime advances; every runnable task has ve, ve_base, and a deadline. (5) algorithm: augmented red-black tree (AugRbTree), keyed by vd, with per-subtree minimum vd among eligible nodes and per-subtree minimum ve among ineligible nodes; rebase at every cross-runqueue enqueue; wake-time credit clamp (R8-R1-12). (6) selection: O(log n) pick and amortized maintenance against heap alternatives rejected for the k-flip scan cost. (7) rejected alternatives: CFS-style position-insertion rbtree (no eligibility, no offset carry), stair-step (no weight proportionality), unbounded sleeper credit carry (rejected: same-runqueue wake monopolizes after a long sleep; the wake-time clamp of one slice's virtual advance is the selected bound, R8-R1-3). (8) representation: i64 ve, u64 vtime, the offset E preserved exactly by the rebase. (9) intermediate ranges: per the range analysis above. (10) correctness argument: weight-scaled accrual plus offset-preserving rebase, with the wake-time credit clamp, keeps relative lag invariant and sleeper credit bounded (one slice's virtual advance, runqueue-independent), so no task's share depends on its runqueue history and no sleeper can monopolize after a long sleep (R7-R1-6, R8-R1-3). (11) termination: each pick removes exactly one eligible node; the fallback rule (minimum ve) guarantees progress when none is eligible. (12) invariants: items 1, 4, 7 below; E preserved by every rebase. (13) implementation decisions: the switch-side accounting delta publishes per-CPU (05) and commits at the interrupt-return safe point. (14) optimization: subtree minimum-ve/vd caching; no scan on flips. (15) verification evidence: VP-20-1, VP-20-2 (92); the scheduler fuzz target (91). (16) limitations: no cgroups, no core scheduling, spawn-time affinity only. Mathematical guarantees (offset preservation, proportionality) are distinguished from implementation guarantees (the measured composite rows, 90).

RT class: 32 priority lists, FIFO or RR per task flag; the RR quantum equals SLICE_FLOOR, after which the task is requeued at the tail of its list (R2-R1-8).

RT throttle (trailing window): each CPU tracks RT consumption in an RtWindow. Dispatch of an RT task is denied while the prorated threshold is reached (sum at or above RT_LIMIT x L/1000 with L the covered length; R4-R1-3); while an RT task runs and any Fair task is runnable on the CPU, the preemption deadline is armed to the projected exhaustion instant minus SAFE_POINT_INTERVAL (clamped at now), so eviction is requested one safe-point interval before true exhaustion and RT_FAIR_GUARANTEE holds (R3-R1-2); the deadline is rechecked every 125 ms, phase-locked to the slot rotation (the recheck executes at each rotation and re-arms against the post-rotation threshold, so the residual overshoot is bounded by SAFE_POINT_INTERVAL; R8-R1-4); at exhaustion the running RT task is evicted at that preemption point and requeued. Invariant 5 below holds with the RT_FAIR_GUARANTEE allowance per the derivation at the RT_LIMIT parameter.

`schedule()` on CPU c, with explicit lock states:
1. Preemption disabled. Take the local rq lock.
2. Pick local: highest non-empty RT list first, else the eligible Fair minimum-vd node; if the local queue is empty after a pull attempt, run the idle task. Runqueue membership model (R8-R1-17): a runnable task remains on its runqueue while running — the pick excludes the current task via the per-rq current marker (a normally preempted outgoing task never left the runqueue; the conditional switch-out enqueue in the wake path applies only to a parking task); nr_running and load include the running task; the RR requeue rotates within the list; the only dequeue paths are park (self-dequeue) and migration.
3. Pull attempt when local is empty: for each candidate remote rq in topology order, trylock the remote rq; on trylock failure skip to the next candidate (no blocking on a second rq lock: deadlock-free by construction). Under both locks, check candidacy: remote load exceeds local load by the level threshold, busiest excluding the local queue. Dequeue remotely, enqueue locally (atomic under both locks), release the remote lock, stop after one migrated task.
4. Release the local rq lock before the register-switch portion; the switch itself runs with interrupts disabled (invariant 6); re-enable after.

Wake path:
1. Target selection: task.cpu if idle within the same LLC domain, then the least-recently-used idle CPU in the LLC domain, else local enqueue.
2. Preemption delivery on the target: outranking is the strict order over (class, priority) (R3-R1-7): RT over Fair unconditionally; RT over RT when the woken task's priority number is lower; Fair over Fair only when preempt_if_outranks is set and the vd is strictly earlier. When preemption applies, set need_resched under the target's rq lock and send ipi_resched; the IPI is mandatory for tickless targets, since no tick will deliver it.
3. An idle target receives the enqueue plus a reschedule IPI. Wake observation is unified on one bit (R6-R1-1, R7-R1-3): a wake that finds the task on_cpu (the park window: self-dequeued, not yet blocked) sets wake_pending under the target rq lock and sends ipi_resched and performs no enqueue (invariant 7); a wake that finds the task queued performs the idempotent enqueue itself and clears any observed wake_pending bit under the same lock, so no bit set on a queued task can outlive the enqueue. The switching CPU clears on_cpu and, if wake_pending is set, enqueues the outgoing task (a parking task with wake_pending set aborts the park and is enqueued) in a single rq-lock critical section, so no double enqueue and no lost wake can occur (R3-R1-5, R5-R1-3, R6-R1-1). Consumers of this path (60's futex wake among them) call it per task and never enqueue an on_cpu task directly (R7-R1-2).

Deadline arming: the scheduler arms the LAPIC deadline to the earliest of the running task's slice end, the RT throttle exhaustion instant, and the currently armed deadline value published as a per-CPU word — the scheduler arming path never reads the 40 heap, whose side 40 maintains per its own reprogram-on-enqueue rule (R8-R4-10). Heartbeat rule (R8-R1-2): when no slice end, throttle deadline, or armed heap event lies within SAFE_POINT_INTERVAL on a busy CPU, the scheduler arms a heartbeat deadline at SAFE_POINT_INTERVAL, so every busy CPU (including a FIFO RT task with no Fair runnable, which has no quantum and no throttle deadline) receives a timer interrupt at least every SAFE_POINT_INTERVAL and quiesce_gen advances at the interrupt return (40). Evaluation points (R4-R1-6): every local runqueue state change performed under the rq lock re-evaluates both the armed deadline and the tickless condition; a tickless CPU whose runnable count exceeds one exits tickless and arms the earliest deadline immediately; a CPU whose runnable count drops from one to zero (its last task parks) exits tickless and arms a heartbeat OneShot at SAFE_POINT_INTERVAL, and because defer_to sends ipi_resched unconditionally for every remote deferral (40, R8-R1-5), the maximum strand time behind hlt is one interrupt delivery, not one interval (R7-R1-4); the wake path's local-enqueue branch performs this re-evaluation before returning.

Balancing: pull attempts at schedule() when local is empty, and periodically: the periodic attempt is a per-CPU heap timer at the decayed BALANCE_PERIOD whose callback runs in the local kworker (R7-R1-12); the balance timer is armed only while the CPU has runnable tasks — it is cancelled when the local queue is empty at its fire time (schedule()'s pull-at-empty covers that case) and at idle entry, and re-armed at the next enqueue and at idle exit — so the tickless condition (no pending timers) is reachable in steady state (R8-R1-5); the timer's fire re-evaluates the pull condition; intra-LLC migration preserves cache affinity; cross-LLC migration accepts the cost; at most one task per attempt.

Deferred work handoff (permitted cycle 20/40): the producer's bucket enqueue reserves a slot and publishes the item per 40's multi-producer discipline (R7-R3-2) and sets the per-Cpu pending dwork bit; a remote producer (defer_to, 40) sets the target's bit the same way, and the consumption rule applies unchanged to remotely set bits (R6-R3-4). The publication is consumed at an interrupt return only when the interrupted context is task context with preempt_count zero: the consumption executes on the interrupted task's kernel stack after the depth-test switch back (the return trampoline, 05), so the rq-lock acquisition and the runqueue mutation occur in task context and no invariant-2 exception exists (R7-R1-17); the accounting delta is committed, the eligibility maintenance runs, and the kworker is activated under the rq lock in the interrupted task's context. A nested ISR return never consumes, leaving the bits for the outer return; while preempt_count is nonzero the consumption defers to the next safe point, bounded by the declared bounded critical sections rather than SAFE_POINT_INTERVAL (R3-R1-6, R4-R1-1). The preemption decision (need_resched) still waits for a safe point, so the preemption model is unchanged. The kworker drains its bucket with KWORKER_BUDGET per activation and a per-item time check; timer callbacks run as DeferredWork items carrying the TimerEvent, in the kworker (never in the ISR).

Global lock order (THPCS 16.6), outermost first: transaction (55, per-volume sleeping lock; acquired with no other lock held; no path holds the cache spinlock or a 50 ring lock across its acquisition; R6-R2-3, R7-R2-3), ring (50, per-ring; held across the pin path, so it sits outside the domain class; no path holds it across a transaction-lock acquisition), IOMMU arena (50, per-device; acquired under the ring class on the submission path and with no other class held on the completion path; never held across a transaction-lock or rq acquisition; R8-R4-8), domain (10), page cache (55, per-volume; inside domain; R4-R2-4), timer heap (40, interrupt-disabling local), rq (20, task-context only), AS (15), grant (60), futex bucket (60). The per-CPU batch lock (05) is a leaf class acquired with no other class held (R7-R1-9). The rq-rq trylock rule and the heap's local-disable rule are per-class additions. The order forbids acquiring an AS lock while holding a grant lock; 60's grant paths are structured accordingly (R4-R1-2). `wake` collects the woken task list under the bucket lock and performs the wakes after dropping it (R4-R1-5). The pressure executor obeys the order by construction (R8-R2-1): the stage-2 writeback runs as a kworker DeferredWork item, never in the shortfall-observing allocator's context, and an allocator call made from inside a reclaim path returns KErr::NoMem instead of recursing, so no path acquires the transaction class under the ring class or reentrantly.

Safe points, cancellation, quiescence (R2-R1-6):
1. Safe points: syscall entry, syscall exit, interrupt return to user, park entry and exit, and explicit checks in long kernel loops; maximum interval SAFE_POINT_INTERVAL.
2. Cancellation: cancel sets a flag; at the next safe point in kernel mode the operation unwinds with its documented rollback and the task terminates with a Cancelled outcome; in user mode the flag is delivered at interrupt return as a task-kill event. Park sequence (R4-R1-10): arm the timeout timer under the heap lock first (a failed arm fails the park with the arm's error, which 60's wait contract returns to the caller; the wait never proceeds untimed, R7-R1-5), then take the rq lock and dequeue; a timer firing before the park completes observes an on_cpu or queued task, handled by the on_cpu deferral and the idempotent enqueue; the timer is never cancelled on wake (R6-R1-5): the timeout callback checks the waiter state under the bucket lock and is a no-op unless the waiter is still Waiting, so a late fire for a woken task is harmless. Post-dequeue recheck (R5-R1-3): the park's self-dequeue and the wake_pending recheck are one rq-lock critical section (R6-R1-1); if wake_pending is set, the park aborts, the task re-enqueues itself, and the waiter protocol proceeds through its wake branch: if the waiter is still Waiting under the bucket lock, the task re-parks without arming a second timer (the original timer is still live), and if the waiter is Fired or Cancelled the wait returns through that outcome (R7-R1-3). The wake_pending bit is cleared atomically by the consuming recheck (R6-R1-5). The idle body rechecks the runqueue, need_resched, and dwork_pending before every hlt; a set dwork_pending skips hlt and activates the kworker (R6-R1-1, R7-R1-4).
3. Quiescence: quiesce_gen (05) increments at every safe point, every schedule, every idle hlt-wake, and at every interrupt return to a task context with preempt_count zero (40, R8-R1-2); NMI handlers read it, never increment it. An idle CPU is excluded from the stall test by the in_idle byte (05, read by the NMI handler): a halted CPU is healthy by definition, and the stall test applies only when in_idle is clear (40; R7-R1-1, R7-R3-1). quiescence_wait and cancel send ipi_resched to each target CPU; the delivery and return path is itself a safe point. The tickless entry condition checks a global waiter count that these paths raise before recording generations; a CPU entering tickless with waiters above zero declines tickless and arms a SAFE_POINT_INTERVAL timer. Safe-point-bound waits on a target inside a bounded section are bounded by MAX_BOUNDED_SECTION plus SAFE_POINT_INTERVAL (40; R8-R1-7).
4. Preemption: the kernel is preemptible at safe points; preempt_count is nonzero while any spinlock is held.

RT latency contract (R2-R1-9): worst-case RT wake-to-run for a user-mode target equals SAFE_POINT_INTERVAL plus the context switch; for a kernel-mode target inside a bounded section it is bounded by MAX_BOUNDED_SECTION plus SAFE_POINT_INTERVAL plus the context switch (40; R8-R1-7); no hard real-time claim is made in R1, so THPCS 43.1 does not yet apply; the contract is measured if a row is added at qualification.

Tickless: a CPU with exactly one runnable task, no pending timers, no balancing work, and a zero waiter count stops programming periodic ticks (the balance timer is disarmed at idle entry per the balancing rule above, so it is not pending at the tickless check; R8-R1-5); the timekeeper runs on the housekeeping CPU set (boot config). Housekeeping is the timekeeper only; buckets are per-CPU and drained by each CPU's kworker. Switching to the idle task performs no as_switch and no AS.cpus update: the outgoing translation stays loaded and its cpus bit remains set for the idle duration (the idle loop executes only kernel text); switching from idle to a task performs the normal as_switch and cpus-bit update (05; R7-R1-18).

Complexity: enqueue, dequeue, pick O(log n); pull attempt O(k) in candidates; switch O(1) plus XSAVE. Space O(runnable) per rq plus one kworker and one idle task per CPU.

**Invariants**
1. Every runnable task is on exactly one runqueue; migration is atomic under both rq locks; the idle task is on no runqueue (enforcement: Construct, verified by 92 row VP-20-1).
2. All runqueue mutations happen under that runqueue's lock, in task context; interrupt context only publishes into per-Cpu fields; the interrupt-return consumption runs in task context via the return trampoline (05; R7-R1-17) (enforcement: audit, checked by the Tether source audit, THPCS 49; R2-R1-13).
3. No path blocks while holding one rq lock waiting for a second; every secondary rq acquisition is a trylock that aborts on failure (enforcement: audit).
4. A Fair task holds the CPU for at least slice unless it blocks, yields, is preempted by an RT task, or by a Fair task with a strictly earlier vd (enforcement: Construct, verified by 92 row VP-20-2).
5. The RT throttle guarantees RT_FAIR_GUARANTEE of CPU time to Fair tasks per CPU in any 1000 ms window when Fair tasks are runnable (enforcement: audit; the trailing window is the mechanism).
6. A context switch never occurs with a spinlock held; the switch itself runs with interrupts disabled only (enforcement: panic).
7. An on_cpu task is not wakeable and not on any runqueue until its ctx save completes (enforcement: Construct, verified by 92 row VP-05-3).
8. Timer callbacks and kworker activations execute in task context only (enforcement: panic).

**Integration Points**
Depends on: 05 (context_switch_core, ipi_resched, per-Cpu, quiesce_gen), 10 (kernel, worker, and idle stacks). Permitted cycle (00): 20 and 40 (40 owns the WorkBucket and registers its drain entry point; this component owns the kworker executor and calls the drain).
Depended on by: 25 (spawn, cancel, teardown stop), 30 (parks at safe points), 40 (kworkers execute buckets), 60 (futex wakes), 70 (init: runqueue and per-CPU bring-up). Completions wake through 60's event handles, so 50 is not a dependent (R7-R1-10, R7-R5-3).
Signatures at the boundary:
```text
fn spawn(t: TaskConfig) -> Result<TaskId, KErr>
fn wake(id: TaskId, flags: WakeFlags) -> Result<(), KErr>
fn yield_now() -> Result<(), KErr>
fn cancel(h: Handle) -> Result<(), KErr>      // authority: the write right on the Task
                                              // handle, checked by 30's sys_task_ops
                                              // handler before dispatch; resolution at
                                              // the 30 composition point (R8-R4-3)
fn set_param(h: Handle, p: TaskParam) -> Result<(), KErr>
                                              // same authority rule as cancel (R8-R4-3)
fn quiescence_wait(cpus: CpuBitmap) -> Result<(), KErr>
```

**Known Limitations**
Spawn-time affinity only; no runtime affinity API. No cgroups or hierarchical policy. No core scheduling. Balancing is pull-only. slice and the nice table are fixed at boot. The RT latency contract is a design parameter, not a WCET claim (THPCS 43.1 not yet applicable). The kworker is Fair class weight 1024; under sustained saturation, completion latency is governed by the Fair pick and measured by the composite rows (90).
