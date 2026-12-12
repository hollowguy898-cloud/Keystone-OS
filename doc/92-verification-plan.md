# Verification Plan

**Abstract**
This plan owns the CEP-SMT-01 obligation rows with their predicates, domains, and bounds, the THPCS Part VIII layer assignments, and the TTH dependency register. Inputs are the verification obligations cited by component documents. Outputs are executed searches with recorded classifications and evidence classes for the qualification gate.

**Formal Definitions**
```text
VRow        = struct {            // one row per obligation, CEP-SMT-01 steps 1 to 4
    id:        String,            // VP-<component>-<n>
    target:    String,            // function and revision
    profile:   String,            // CEP-SMT-01 profile
    predicate: String,            // the property as a predicate over inputs and state
    domain:    String,            // explicit input constraints, justified by invariants
    bounds:    String,            // steps, path conditions, loop iterations, time, memory
    encoding:  String,            // solver and translation
    evidence:  EvidenceClass,     // target class; bounded UNSAT never promoted to E4
}
```

**Algorithm**
Execution per row follows CEP-SMT-01 section 3: select the target, define the property, constrain the domain, set the budget, prune without removing violating paths, encode, solve, minimize counterexamples, produce the report with the exact query, solver version, and result classification. Solver roles: cvc5 is primary; Z3 is the independent secondary for differential checking; agreement is evidence, never an independent proof. Carcara checks Alethe certificates from the supported workflow; unchecked certificates are not accepted as checked proofs. Cost: bounded per row by the stated budget.

Obligation rows (R1-R4-15, R1-R2-19):

| ID | Target | Profile | Predicate | Domain | Bounds |
|---|---|---|---|---|---|
| VP-10-1 | 10 alloc | TRANSACTIONALITY | result Err => state_after == state_before (counters, lists, magazines, edges) | one domain, spans 4 MiB aligned, orders 0..=10, magazine capacity 32, FrameWord transitions per the 10 table, preemption points declared (R7-R2-12) | 50 steps, 50 paths, 10 loops, 30 s, 512 MiB |
| VP-10-2 | 10 alloc/free/retain | OWNERSHIP | no duplicate allocation; no double free; no free of unallocated; no overlap of contiguous reservations | states per the 10 transition table; preemption points declared | 80 steps, 80 paths, 10 loops, 30 s |
| VP-10-3 | 10 accounting | ACCOUNTING | total == free lists + edge pools + magazines + owned at quiescence (R3-R2-7) | quiescence per 10 (domain lock held or all domain CPUs advanced quiesce_gen) | 60 steps, 60 paths, 10 loops, 30 s |
| VP-10-4 | 10 buddy | BOUNDS, ARITHMETIC | every computed buddy is in-span (inside the same BuddySpan as the head) and in-domain before coalesce or split; the order bound terminates the coalesce loop; XOR and shift arithmetic exact (R7-R2-1) | spans 4 MiB aligned; edge ranges excluded from coalescing; two adjacent free full-span blocks present (the cross-span temptation case, R7-R2-1) | 60 steps, 60 paths, 10 loops, 30 s, 512 MiB |
| VP-10-5 | 10 split-block lifecycle | OWNERSHIP | at alloc every covered frame is Owned; the split elevates the head's refc by the granter's sub-mapping references without ever lowering it and without touching grant-held references (external-reference-safe, R8-R2-3); the last drop resets every covered word before insertion; the caller routes through the head FrameId, never through a sub-frame word (R3-R2-1, R4-R2-2) | one order-9 block, up to 512 sub-mappings, one split, interleaved drops, one split racing a grant-held head carrying creation references plus grantee mapping references (R8-R2-3) | 80 steps, 80 paths, 10 loops, 30 s |
| VP-15-1 | 15 ownership | OWNERSHIP | every present PTE has a held reference: mapping for Anon and File; for Shared the mapping holds one per-page reference and the grant holds the creation references (R6-R5-4); split blocks route through the head (caller passes the head); Device mappings hold no frame and no reference (R4-R2-2, R4-R5-4) | region kinds per 15; refc transitions per 10; mapping-reference drop at grantee unmap in the domain | 80 steps, 80 paths, 10 loops, 30 s |
| VP-15-2 | 15 fault CAS | CONTROL_FLOW | the winning CAS is the linearization point; the loser frees its copy and skips the reference drop; no double install; the install revalidation aborts on fault-versus-unmap, fault-versus-revoke, and fault-versus-remap (the identity check); a dead grant fails the fault before any retain (R2-R2-2, R4-R2-6, R5-R1-1) | two CPUs, one AS, one vaddr, one concurrent unmap, one concurrent revoke, one concurrent remap, one dead grant | 60 steps, 60 paths, 10 loops, 30 s |
| VP-15-3 | 15 flush_pending handshake | OWNERSHIP | the handshake under the AS lock establishes that no CPU returns to user mode holding a stale translation for a range whose initiator has returned (R3-R2-7) | two CPUs, one initiator, one installer | 50 steps, 50 paths, 10 loops, 30 s |
| VP-20-1 | 20 migration and pick | OWNERSHIP | migration is atomic under both rq locks; the idle task is on no runqueue; the signed ve rebase at every enqueue onto a different runqueue preserves the eligibility offset E = ve - ve_base (relative lag; ve may go negative under credit; R4-R1-7, R5-R1-2, R7-R1-6); the wake-time credit clamp bounds the carried credit at one slice's virtual advance on every wake enqueue, same-runqueue and cross-runqueue alike (R8-R1-3); ve_base is initialized at first enqueue and updated to vtime_dst atomically with every rebase; the min-ve fallback pick terminates the none-eligible state (R3-R1-1) | two runqueues, one task waking cross-runqueue holding credit, one never-slept task pulled cross-runqueue (R6-R1-4, R7-R1-14), one idle task, one long-sleep same-runqueue wake racing a running heavy task (R8-R1-3) | 60 steps, 60 paths, 10 loops, 30 s, 512 MiB |
| VP-20-2 | 20 slice guarantee | CONTROL_FLOW | the running task holds the CPU for at least slice unless it blocks, yields, or is preempted per the outranking order | weights 88 to 1024; slices per SLICE_RULE | 60 steps, 60 paths, 10 loops, 30 s |
| VP-25-1 | 25 spawn | TRANSACTIONALITY | validation failure before the first mapping => no state mutated (rollback-free path) | KEF fields in range; signature fail or digest fail injected | 50 steps, 50 paths, 10 loops, 30 s |
| VP-25-2 | 25 handle generation | OWNERSHIP | a stale generation never resolves; the slot retires at gen 2^31; the bound is 4096 times 2^31 issuances | table capacity 4096; monotonic churn | 60 steps, 60 paths, 10 loops, 30 s |
| VP-25-3 | 25 refcount drain | OWNERSHIP | an object is freed only after its refcount drains to zero | one object, four holders, interleaved drops | 50 steps, 50 paths, 10 loops, 30 s |
| VP-30-1 | 30 entry phase | TRANSACTIONALITY | validation fault => no kernel state mutated; annotated handlers verified before conformant; the exit-side canonicality check routes a non-canonical return RIP to task termination before the exit swapgs (R8-R3-3) | six args in registers; over-six rejected; one non-canonical return RIP (R8-R3-3) | 50 steps, 50 paths, 10 loops, 30 s |
| VP-40-1 | 40 timer | CONTROL_FLOW | an armed deadline is never later than the earliest event; every event fires at most once; the callback runs in the kworker, never in the ISR (R3-R1-4), and runs at least once — delayed, never dropped, on bucket exhaustion per the re-insert rule (R8-R1-8) | one heap per CPU, local-only arms, one bucket-exhaustion retry (R8-R1-8) | 60 steps, 60 paths, 10 loops, 30 s |
| VP-40-2 | 40 bucket ordering | OWNERSHIP | an item is visible to the consumer only after its slot's release-published tag equals the consumer's expected index; no reservation is lost, no partially written slot is observed, and every reservation index is published — as an item or an overflow no-op — so head advances past every index and one overflow event never blocks later items, under concurrent producers including overflow (R7-R3-2, R8-R1-1, R8-R3-1) | one local producer, one remote producer (defer_to), one consumer (R6-R3-4, R7-R1-14), one full-bucket overflow followed by successful drain (R8-R3-1) | 50 steps, 50 paths, 10 loops, 30 s, 512 MiB |
| VP-40-3 | 40 NMI buffer | OWNERSHIP | a record is visible to the drain only after the writer's release-published head advance; overflow drops the newest record and increments a lost-record counter; a record is never partially observed (R8-R4-5, R8-R1-10) | one NMI-context writer, one drain consumer, one overflow case | 40 steps, 40 paths, 10 loops, 30 s |
| VP-50-1 | 50 ring validation | BOUNDS | a user-published index violating monotonicity or capacity returns KErr::Invalid; masked at use; no stale slot processed as an SQE | indices in u32; capacity 256..4096 | 60 steps, 60 paths, 10 loops, 30 s |
| VP-50-2 | 50 ring lifecycle | OWNERSHIP | a slot is reused only after the consumer published its head; a descriptor is never reused while the device may own it | one ring, ring-capacity in-flight requests | 60 steps, 60 paths, 10 loops, 30 s |
| VP-55-1 | 55 extent insert | OWNERSHIP | no overlapping extents for the same logical range | extents within device geometry; depth cap 4 | 60 steps, 60 paths, 10 loops, 30 s |
| VP-05-2 | 05 BatchDesc | OWNERSHIP | a batch is alive until ack reaches zero; never reused while pending | one initiator, k targets, k <= 64 | 50 steps, 50 paths, 10 loops, 30 s |
| VP-05-3 | 05 ctx publication | OWNERSHIP | the ctx-save publication happens-before every later reader; the on_cpu clear and enqueue are one rq-lock section and a remote waker cannot double-enqueue (R3-R1-5) | one outgoing, one incoming, one remote waker racing a parking task between its self-dequeue and its block, and the park-abort branch of the wake/park handshake (R6-R1-1, R7-R1-14) | 50 steps, 50 paths, 10 loops, 30 s, 512 MiB |
| VP-05-4 | 05 KGSB two-interval | OWNERSHIP | while in ring 0, KGSB holds the next ring-3 context's user base; while in ring 3, KGSB holds the per-CPU base; the NMI interval performs no swapgs (R3-R3-2) | one task, one syscall round trip, one NMI in each interval | 50 steps, 50 paths, 10 loops, 30 s |
| VP-60-1 | 60 grant revoke order | OWNERSHIP | for every grant, all recorded mappings are removed by shootdown before the grant's creation references drop; the creation references drop exactly once per grant, once for every frame in the grant's list, independent of the recorded entry count and of entries removed by concurrent grantee unmappings — and exactly once per grant lifetime across revoke, double revoke, dup'd-handle revoke, and closing the last handle (R6-R2-1, R7-R2-4, R8-R2-2, R8-R2-4); stale entries are revalidated and skipped; no path holds a grant lock across an AS-lock acquisition; no publish ever occurs for an unvalidated epoch; a concurrent grantee unmap racing the revoke never deadlocks; a fault during a failed map never resolves a dead grant (R3-R2-4, R4-R1-2, R4-R2-3, R5-R1-1) | one granter, up to 4 targets, up to 8 recorded mappings each, one revoke racing one grant_map and one grantee unmap, partial unmaps splitting entries, one fault during a failed map, one double revoke, one dup'd-handle revoke, one last-handle close while mapped (R8-R2-2, R8-R2-4) | 60 steps, 60 paths, 10 loops, 30 s, 512 MiB |
| VP-60-4 | 60 fault on a dead grant region | OWNERSHIP | a Shared-region fault never installs a PTE for a frame whose references are already dropped: the dead-grant check fails the fault before any retain (R5-R4-1) | one dead grant, one faulting task, frames freed and reallocated to another owner | 50 steps, 50 paths, 10 loops, 30 s |
| VP-60-2 | 60 waiter state and stale grants | OWNERSHIP | waiter transitions are Waiting to Fired or Cancelled, never back; a revoked grant cannot be re-mapped; the epoch check rejects stale grants | one bucket, one grant, one revoke | 50 steps, 50 paths, 10 loops, 30 s |
| VP-60-3 | 60 grant domain rule | BOUNDS | no grant can cover a non-user region: any Device, Kernel, or supervisor mapping in the range rejects with KErr::Perm; the range lies in the user half, ABI pages excluded; a non-resident range fails at the residency contract's resolution step with nothing retained (R3-R4-1, R7-R4-1); a w request covering a File private region rejects with KErr::Perm (R7-R4-2) | ranges spanning the user-half boundary, ABI pages, direct map, kernel image, one non-resident Anon range, one File private range under a w request, one grant_create racing a sibling unmap-and-remap of the granted range on two CPUs, asserting the retained frames are exactly the frames present under the final AS-lock section (R8-R4-2) | 60 steps, 60 paths, 10 loops, 30 s, 512 MiB |
| VP-65-1 | 65 log handle | OWNERSHIP | the log destination handle is never granted to any process other than the log service | one init, one log service, one attempted transfer | 50 steps, 50 paths, 10 loops, 30 s |

THPCS Part VIII layer assignments:
- Parsing, type checking, TOBA, TMA: at compile time by the Tether toolchain (rows carry the translation revision).
- TAIE abstract interpretation: applied to the unsafe blocks in 05 (the entry stubs and the context-switch save/restore, rows 33 through 35 of the 80 register), 15 (CAS path), 50 (ring validation), with conservative approximations recorded per 31.5 (R7-R4-22).
- SMT (cvc5 primary, Z3 differential, Carcara on Alethe certificates): the rows above.
Row defaults (R7-R4-18): every row's solver-memory bound is 512 MiB (rows omitting the figure cite this default per CEP-SMT-01 section 2.2); the encoding column defaults to the 92 default translation (cvc5 SMT-LIB, the direct-state encoding of the VRow fields); the evidence class defaults to E2 for every row unless a row states otherwise.
- Lean 4: planned for the augmented-rbtree eligibility invariant in 20; not started; recorded as Unknown.
- TTP packaging: per THPCS 33.1 for every row that reaches E1 or above.

TTH dependency register (begun, R1-R4-15): TTH-001 through TTH-021 are referenced by THPCS but not separately versioned; the binding in force is: the Tether language rules as implemented by the pinned toolchain, tether-compiler commit 38641c00825f3eca484f920729c60fb377e63cc9d61602114cc2398c723137c6 (2026-12-07), with `tether standard.md` v2.0.0 as the governing engineering standard. The absence of separately versioned TTH specifications is recorded as an unresolved compliance item per the THPCS specification-dependency clause; it is not replaced by an undocumented assumption.

Instrumented toolchain support (R2-R5-7): the pinned revision's support for the Instrumented mode of the 91 build matrix is recorded here as Unknown; if absent, the Instrumented mode falls back to the Correctness mode with the sanitizer set empty, the fallback is recorded in the build manifest, and the 91 invariant 4 rule applies.

Supply-chain register (R2-R4-4), the dependency inventory for THPCS 47.1 and the 01 release mapping:

| Dependency | Role | Pin |
|---|---|---|
| Tether compiler | builds kernel, ksboot, user images | 38641c00825f3eca484f920729c60fb377e63cc9d61602114cc2398c723137c6 (2026-12-07) |
| LLVM (via the Tether compiler) | code generation | the revision shipped in the pinned compiler; recorded in the build manifest |
| cvc5 | primary SMT solver | pinned at first execution; recorded per VRow report |
| Z3 | secondary solver | pinned at first execution; recorded per VRow report |
| Lean 4 | planned proofs (20 eligibility) | pinned when started; Unknown now |
| Carcara | Alethe certificate checking | pinned at first execution |
| UEFI certificate authority | signs ksboot (shim model) | the CA recorded in the platform db at install; its fingerprint is written to the boot record |
| UEFI 2.5+ firmware interfaces | boot services, GOP, memory map | the interfaces of the platform, consumed via the 70 Handoff |
| Dual-target benchmark corpus | BR-1 comparability | the corpus repository and revision recorded at first capture |

Construct-class mapping table (R2-R4-7, R2-R5-6): every Construct-annotated invariant names its verifying row here; invariants without a row are reclassified Audit with a reason in their own document:

| Construct invariant | Verifying row |
|---|---|
| 05 inv 2 (BatchDesc lifetime) | VP-05-2 |
| 05 inv 3 (ctx-save publication) | VP-05-3 |
| 05 inv 5 (KERNEL_GS_BASE invariant) | VP-05-4 |
| 95 inv 4 (freeze rule, Construct per 95) | the round record itself, maintained by the spec owner outside the repository (R7-R4-21) |
| 05 inv 6 (flush_pending handshake) | VP-15-3 |
| 10 inv 2 (free-list disjointness, intra-span coalescing) | VP-10-2 |
| 10 free step 1 (transition-table double-free guard) | VP-10-2 |
| 10 inv 6 sub-frame rule | reclassified Audit: caller obligation, checked by the Tether source audit; VP-10-5 covers the state-machine portion as supporting evidence (R5-R5-9) |
| 15 inv 3 (ownership per kind) | VP-15-1 |
| 15 inv 4 (CAS install and revalidation) | VP-15-2 |
| 15 inv 6 (AS.cpus superset) | VP-15-3 |
| 20 inv 1 (single runqueue, idle excluded) | VP-20-1 |
| 20 inv 4 (slice guarantee) | VP-20-2 |
| 20 inv 7 (on_cpu publication) | VP-05-3 |
| 25 inv 1 (generation monotonic, retirement) | VP-25-2 |
| 25 inv 3 (boot authority inventory) | reclassified Audit: recorded in the first log records at boot |
| 25 inv 5 (refcount drain) | VP-25-3 |
| 40 inv 2 (deadline never later) | VP-40-1 |
| 40 inv 4 (bucket release store) | VP-40-2 |
| 40 inv 10 (NMI buffer ownership) | VP-40-3 |
| 40 inv 5 (single fire, deferred callback) | VP-40-1 |
| 50 inv 2 (slot reuse after head publication) | VP-50-2 |
| 50 inv 3 (descriptor ownership at completion) | VP-50-2 |
| 52 inv 3 (pins until acknowledgement) | reclassified Audit: checked by the loop inventory at implementation |
| 52 inv 5 (flow-CPU serialization) | reclassified Audit: checked by the Tether source audit |
| 55 inv 2 (root flip atomicity) | reclassified Audit: verified by the 91 storage-ordering review at implementation (91's named audit reviews; R7-R4-10, R8-R4-15, R8-R5-7) |
| 60 inv 1 (waiter state machine) | VP-60-2 |
| 60 inv 3 (grant revoke order) | VP-60-1 |
| 65 inv 3 (log destination handle) | VP-65-1 |
| 80 inv 4 (stale-grant rejection) | VP-60-2 |

The mapping table below resolves every Construct citation to an obligation row above; VP-15-2 is extended to fault-versus-unmap and fault-versus-revoke (R2-R2-2) and VP-10-2 to the retain-versus-free interleaving (R2-R2-1).

Evidence classes: every row targets E1 at design close; E2 before the R1 milestone gate; promotion to E3 or E4 requires the recorded assumptions; bounded UNSAT is never promoted to E4 (CEP-SMT-01 section 9).

**Invariants**
1. Every obligation cited by a component document has a row here (enforcement: panic; the documentation pipeline checks the citation set).
2. Result classifications stay distinct; UNKNOWN, TIMEOUT, BOUND_EXCEEDED, and TRANSLATION_FAILURE are never reported as successful verification (enforcement: error at the gate).
3. A bounded UNSAT result is never promoted to E4 (enforcement: error).
4. The dependency register maps every referenced TTH identifier to an exact revision or records the item unresolved (enforcement: audit).

**Integration Points**
Depends on: none (call edges). References (00 edge classes; R7-R4-8): CEP-SMT-01, THPCS Part VIII, the component documents holding the obligations, 91 (fuzz targets complement the rows).
Depended on by: the qualification gate (evidence classes), 01 (release evidence), 90 (candidate matrix SMT-CANDIDATE support; reference).
Signatures at the boundary: none (plan document; the rows are the boundary).

**Known Limitations**
No row has been executed; every row targets E1. Lean work has not started; the 20 eligibility invariant remains Tested, not Proved, until it does. Carcara runs on certificates from the cvc5 and Z3 workflow only; other provers are out of scope. The TTH specification set is unresolved as recorded above and revisited when the tether-compiler pins a language version.
