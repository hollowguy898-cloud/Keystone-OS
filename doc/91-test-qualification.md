# Test and Qualification Infrastructure

**Abstract**
This document owns the test layers, the fuzz targets with their budgets, the conformance suites, the failure-path obligations, the build configuration matrix, the invariant enforcement classes, and the open measurement investigations. Inputs are the component designs. Outputs are the executed suites and the records used by the qualification gate.

**Formal Definitions**
```text
FuzzTarget  = struct {
    name:     String,
    input:    String,             // declared input domain
    budget:   String,             // CI budget per run
    seeds:    String,             // seed and corpus policy (retained per THPCS 38.4)
}

BuildMode    = enum { Development, Correctness, Instrumented, Analysis, Measurement, Release }
// THPCS 27.1: six distinct configurations; flags version-controlled, never
// machine-local

EnfClass     = enum {             // annotation per invariant in every document (R1-R5-20)
    Panic,                        // runtime-checked panic
    Error,                        // runtime-checked typed error
    Construct,                    // construction-enforced; the verifying analysis is
                                 // named per row in 92
    Audit,                        // audit-only, checked by review or the pipeline
}

Investigation = struct {          // open measurements, recorded with a trigger
    name:     String,
    owner:    DocId,
    trigger:  String,
}
```

**Algorithm**
Fuzzing runs per target with the declared budget; every failure retains the seed or minimized input, build configuration, tool version, and environment (THPCS 38.4); invariant checks run per generated input (memory safety, state consistency, error handling). Failure-path tests cover allocation failure, malformed inputs, and resource exhaustion on the paths below. Cost: O(inputs) per target within budget; space bounded by the corpus.

**Invariants**
1. Every parser and memory-management component in the table below has a fuzz target with a budget (enforcement: panic; the CI gate refuses without it, THPCS 38.5).
2. Test ordering never hides failures; tests depend on no unrecorded machine-local state (enforcement: error; THPCS 37.6).
3. Every confirmed defect adds a regression test or a recorded reason why not (enforcement: audit).
4. Instrumented results are never substituted for production measurements (enforcement: audit; THPCS 39.2).

Fuzz target table (R1-R4-13, R1-R5-9):

| Target | Component | Input domain | CI budget | Seeds |
|---|---|---|---|---|
| kef-parser | 25 | mutated KEF containers: section table, digests, entry, alignment | 8 h per run | 200 corpus seeds, minimized inputs retained |
| net-headers | 52 | raw frames and fragmented datagram sequences: in-order, out-of-order, overlapping with conflicting data, duplicate, and length-conflicting fragments, checked against the reassembly invariants (R5-R5-7); valid, truncated, oversized, adversarial per the validation table; boundary cases: IPv6 payload length == received, == received - 39, and == received - 40, and UDP length == segment length + 1 (R7-R3-3) | 8 h | 200 seeds |
| ksfs-meta | 55 | mutated superblocks, inode blocks, extent trees | 8 h | 150 seeds |
| acpi-config | 70 | mutated MADT, SRAT, FADT, DMAR, HPET tables and boot config fields | 4 h | 100 seeds |
| frame-alloc | 10 | random alloc/free/retain/drop sequences on 2 CPUs, including retain-versus-free and duplicate-free interleavings, against the invariants (R7-R2-5) | 4 h | property-driven, seeds per op sequence |
| vm-fault | 15 | random fault, COW, unmap, mprotect interleavings on 2 CPUs, including fault-versus-unmap, fault-versus-revoke, and fault-versus-remap races (VP-15-2 extension; R4-R2-6) plus the concurrent same-page page-cache fill (55; R4-R2-4) plus the mprotect narrowing and widening cycles on File private, File shared, Anon, Shared, and Device regions, checking that no writable PTE survives a read-only transition and that the post-widening write fault resolves per kind, including the File-private w-to-r-to-w cycle whose second fault must not copy (R6-R2-2, R7-R2-5, R7-R2-7) | 4 h | property-driven |
| sched-race | 20, 60 | wake, park, timeout-fire, migration, and cancel interleavings over two runqueues and one futex bucket, checking single-enqueue, no-lost-wake, no-enqueue-of-on-cpu, the park-abort branch, and the waiter-state invariants, with the never-slept cross-runqueue pull included (R7-R1-14) | 4 h | property-driven |
| sqe-batch | 50 | mutated SQE batches and ring-index sequences against the validation rules (R2-R5-8) | 8 h | 200 seeds |
| grant-ops | 60 | randomized grant create, map, revoke sequences with racing map and revoke on two CPUs (R2-R5-8); the w-grant-over-File-private rejection and the widening-above-grant-perm rejection through mprotect (R7-R4-2, R7-R4-12); the double-revoke and dup'd-handle-revoke sequences asserting the KErr::Perm guard and the exactly-once creation-reference drop, the close-while-mapped last-handle sequence, and the sibling unmap-and-remap race asserting the retained frames are exactly the frames present under the final AS-lock section (R8-R2-2, R8-R2-4, R8-R4-2); the huge-Anon-grant-then-split interleaving asserting the split leaves grant-held references untouched (R8-R2-3) | 4 h | property-driven |

Failure-path obligations (THPCS 37.3): allocation failure on 10 and 15 paths; ring and bucket exhaustion on 50 and 40 paths, including the defer_to full-bucket KErr::Busy return and the task-context retry (R7-R1-11) and a WorkBucket overflow-then-recovery case asserting the overflow no-op is published and later items are consumed after the drain (R8-R1-1, R8-R3-1); a fired-timer case asserting the callback runs at least once when the kworker's bucket enqueue returns KErr::Busy (the re-insert rule; R8-R1-8); an NMI-buffer overflow case asserting drop-newest with the lost-record counter and no partial observation (R8-R4-5); quota exhaustion on 25; mount rejection on 55; timer heap overflow (KErr::Busy fallback) on 52 and, for a timed wait, the arm-failure return through 60's wait contract, asserting the wait never proceeds untimed (R7-R1-5); a sustained-idle watchdog case asserting that a CPU halted across the stall-comparison span is not removed, a bounded-section watchdog case asserting that a CPU inside the MAX_BOUNDED_SECTION device-reset path across the 120 ms comparison span is not removed (R8-R1-2, R8-R4-1), a FIFO-RT tickless watchdog case asserting a CPU running a single FIFO RT task with the heartbeat deadline is not removed (R8-R1-2), and a stalled-CPU case asserting the removal with its network consequences (R7-R1-1, R7-R3-13); cancellation of a parked syscall and of a task mid-teardown (20, 25, 30; R3-R5-5); device-failure injection driving the 50 reset path; a memory-pressure harness driving the 80 stages with the kill-entry threshold, victim selection, and dampening counters checked, including the in-reclaim KErr::NoMem guard and the kworker-executed stage-2 writeback (R8-R2-1); torn-root and stale-generation images for 55 mount recovery plus a crash-consistency test interrupting between the data-durability point and the root flip; the RDRAND health-test failure path (40; R3-R4-6); LogRing wrap behavior on a read-only volume (65); IPv4 reassembly per-entry and table-cap overflow with the expiry timer, the cross-queue fragment case, and the global KernelReassemblyCharge admission bound (R8-R3-4) (52; R4-R4-2, R5-R4-2); the overlapping-fragment reject-and-count case (52; R5-R5-7); concurrent same-page page-cache fill with the checked insert (55; R4-R2-4).

Conformance suites: syscall ABI suite (every entry of the fifteen-syscall table and the KErr table, including sys_process_exit's composition and sys_file_ops's lookup/stat/enumerate, and the trap-flag case: TF set across a syscall round trip terminates the task, never panics, R8-R3-2; and the non-canonical return-RIP case routing to task termination, R8-R3-3), KS-FS operation suite, TCP/UDP loopback suite, boot phase suite (70 timestamps and refusal paths), log chain suite (65), scheduler suite (EEVDF eligibility, the RT throttle window under a phase-swept RT saturation case verifying Fair delivery of at least RT_FAIR_GUARANTEE per the RT_LIMIT derivation, not merely the prorated denial threshold (R4-R1-3, R8-R1-4, R8-R3-10), the slice guarantee, the nice-to-weight direction case: nice -20 receives the larger share (R7-R1-8), the long-sleep same-runqueue wake asserting the credit clamp bounds the woken task's catch-up to one slice and the heavy task's share survives the post-sleep window (R8-R1-3), quiescence within the 10 ms bound; R2-R5-8), ipc suite (futex wake semantics, grant lifecycle including revoke-while-mapped; the pipe blocking-and-timeout case is re-scoped to the 65 runtime pipe protocol over grants and waits, qualified as a runtime suite (R8-R4-7); R2-R5-8), plus the 25-declared task-stack depth budget audit as an entry-audit obligation (R8-R3-13).

Named audit reviews (defined here; R7-R4-10): four invariants are discharged by named review artifacts that this document owns. Each names its scope, executing role, record artifact, and gate stage: (a) the storage-ordering review (55 inv 2): reviews every store ordering around the root flip; executed by the reviewing engineers of the release; the record is a checklist artifact in the release evidence; gate stage: release. (b) The loop inventory (52 inv 3): enumerates every loop in the 52 receive and reassembly paths with its bound; executed at code review; the record is the inventory table in the release evidence; gate stage: release. (c) The restricted-context review (65 inv 1): verifies the log write path performs no allocation and no I/O in restricted contexts; executed at code review; the record is the review memo in the release evidence; gate stage: release. (d) The entry-audit obligations (05 inv 1, 30's entry paths): verify the per-CPU publication precedes interrupt enablement on every entry path, with a FixupTbl case (R7-R4-6); executed at code review; the record is the obligations checklist in the release evidence; gate stage: release. Translation-record home (THPCS 57.25; R7-R4-25): the design's mathematical mechanisms carry their translation records in their owning documents (the EEVDF policy in 20, the frame-allocator arithmetic in 10); implementation-time records are a per-mechanism obligation of this document's suites.

Build configuration matrix (27.1): the six modes above; each pins the Tether compiler and LLVM revisions (92 register), emits the build manifest, and differs only in recorded flags.

Invariant enforcement classes: every document's Invariants section carries its class annotation; Construct rows name the verifying analysis row in 92 (the mapping table is maintained in 92, R2-R4-7, R2-R5-6).

Open investigations:
| Name | Owner | Trigger |
|---|---|---|
| INV-FS-1 FrameMeta false sharing (THPCS 12.2) | 10 | first hardware qualification on KS-A |
| INV-FS-2 huge-page TLB justification (row PC-15-3) | 15 | same |
| INV-FS-3 DRBG constant-time evidence (80 item 8) | 80 | before the R1 milestone closes |

**Integration Points**
Depends on: all component documents (invariants and paths; references, 00 edge classes), 90 (qualification gate; reference), 92 (verification rows for Construct classes; reference), 01 (release mapping; reference). No call edges: this document owns records and obligations, not runtime code (R7-R4-8).
Depended on by: the qualification gate, the release evidence (01 table).
Signatures at the boundary: none (infrastructure document; the suites are the boundary).

**Known Limitations**
The CI farm is deferred to implementation (01); budgets above are the design values the farm will enforce. The conformance suites exist as obligations; their code is part of R1 implementation. Instrumented builds depend on toolchain support in the Tether compiler (92 register); absence is recorded there.
