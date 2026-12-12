# Performance Contract Register

**Abstract**
This register owns the performance contracts for every performance-critical component, the qualification method, the baseline and port method, the regression thresholds, and the candidate matrix. Inputs are component objectives and measured results. Outputs are contract rows with evidence classes and the acceptance decisions used by qualification.

**Formal Definitions**
```text
PerfContract = struct {           // Appendix F field set (R1-R5-2)
    id:            ContractId,    // PC-<component>-<n>
    component:     DocId,
    objective:     Objective,     // falsifiable: metric, tail percentile, target
    baseline:      BaselineId,    // BR-1, or "none (device-relative)" with a recorded
                                  // reason (R1-R5-4)
    context:       String,        // Tether execution context
    workload:      String,        // workload family
    input_dist:    String,        // input distribution
    limits:        String,        // stack, heap, code size; or "not applicable" with a
                                  // reason
    numerical:     String,        // or "not applicable" with a reason
    determinism:   String,        // or "not applicable" with a reason
    evidence:      EvidenceClass, // E0..E4 per CEP-SMT-01 section 9
    status:        enum { Draft, Measuring, Qualified, Failed },
}

Baseline     = struct {
    id:           BaselineId,     // BR-1
    system:       String,         // "Linux 6.12 LTS, config record BR-1"
    hw:           TargetId,       // KS-A from 01
    config:       String,         // pointer to the full tuning record
}

Claim        = struct { contract: ContractId, measured: Dist, env: EnvRecord }

EnvRecord    = struct {           // THPCS 40.9 fields (R1-R5-21)
    cpu:          String,         // model and stepping
    microcode:    String,
    memory:       String,
    environment:  String,
    compiler:     String,         // Tether and LLVM revisions
    linker:       String,
    flags:        String,
    target_feats: String,
    input:        String,
    harness_rev:  String,
}

Dist         = struct { p50: u64, p99: u64, p999: u64, n: u32 }  // n >= 30 is register
                                                           // policy; THPCS 40.4 requires
                                                           // repeated trials (R1-R5-21)
```
Boundary rule (R1-R5-10): a performance claim is a measured or objective value of a register metric (latency, throughput, boot time, budget compliance). Capacity, policy, and threshold constants (slice floors, throttle windows, drain budgets, publication intervals, reserves, quotas) are design parameters recorded in the owning documents' Formal Definitions. Any timing constant that functions as an acceptance bound must have a row (ISR WCET: rows below).

**Algorithm**
Qualification flow for a contract:
1. Declare the objective with all Appendix F fields; not-applicable fields carry a reason.
2. Produce the candidate set from the candidate matrix below (the hot-path class is defined with the matrix; SMT-CANDIDATE is not applicable for R1 with a recorded reason and an R2 review trigger, R2-R5-4).
3. Measure per THPCS 40: at least 30 trials after warm-up (register policy), affinity pinned, frequency governor fixed and recorded; distribution reported as p50, p99, p99.9; outliers are kept with a note, never silently dropped (40.8); measurement integrity per 40.7: an anti-elimination harness pattern (results folded into a checksum consumed after the run) and a reviewed harness overhead calibration.
4. Accept if the objective holds for the metric and tail under the recorded environment; mark the evidence class; requalify per 41.6.

Algorithm complexity: not applicable (register document; the qualification flow is the algorithm, O(1) per row above the measurement work; R2-R5-11).

Port method (R1-R5-4): a named benchmark corpus maintained as dual-target source (Tether and C), compiled per side with recorded toolchains and flags; a null-benchmark harness overhead calibration measured on both systems and subtracted from latency figures; comparability classes: kernel-path latency rows are comparable across systems; user-code-dominated throughput rows are not comparable and carry device-relative baselines.

Baseline set: BR-1 is Linux 6.12 LTS on the same target hardware with a recorded configuration (governor performance, identical NIC and NVMe firmware, the dual-target corpus). Rows whose objective is not baseline-relative carry "none (device-relative)": PC-50-2 (device ceiling) and PC-70-1 (own objective).

Register rows (all Draft, all E0, all hardware Unknown until 01 is populated):

| ID | Component | Objective (metric, tail, target; workload; input distribution) | Baseline | Context | Limits | Determinism | Numerical |
|---|---|---|---|---|---|---|---|
| PC-05-1 | Arch primitives | ipi_shootdown send to last acknowledgement, 8 targets: p99 < 20 us (R2-R5-5) | BR-1 | kernel, task context | not applicable (fixed structures) | not applicable (no determinism requirement on this row; R3-R5-3) | not applicable (no floating-point or approximate arithmetic on the path; R3-R5-3) |
| PC-05-2 | Arch primitives | context_switch_core save-restore portion: p50 < 400 ns (R2-R5-5) | BR-1 | kernel, switch section | not applicable (fixed kernel structures; no per-row resource limits; R3-R5-3) | not applicable (no determinism requirement on this row; R3-R5-3) | not applicable (no floating-point or approximate arithmetic on the path; R3-R5-3) |
| PC-10-1 | Frame allocator | order-0 alloc via magazine: p50 < 50 ns, p99 < 150 ns; single-threaded hot loop | BR-1 | kernel, task context | not applicable (fixed kernel structures; no per-row resource limits; R3-R5-3) | not applicable (no determinism requirement on this row; R3-R5-3) | not applicable (no floating-point or approximate arithmetic on the path; R3-R5-3) |
| PC-10-2 | Frame allocator | order-0 free via magazine: p50 < 50 ns, p99 < 150 ns; paired with PC-10-1 | BR-1 | kernel, task context | not applicable (fixed kernel structures; no per-row resource limits; R3-R5-3) | not applicable (no determinism requirement on this row; R3-R5-3) | not applicable (no floating-point or approximate arithmetic on the path; R3-R5-3) |
| PC-15-1 | Virtual memory | anonymous 4 KiB first-touch fault incl. fill; huge faults excluded, they are PC-15-3 (R2-R2-14): p50 < 2 us, p99 < 8 us | BR-1 | kernel, fault context | not applicable (fixed kernel structures; no per-row resource limits; R3-R5-3) | not applicable (no determinism requirement on this row; R3-R5-3) | not applicable (no floating-point or approximate arithmetic on the path; R3-R5-3) |
| PC-15-2 | Virtual memory | unmap 1 GiB, full invalidation acked: p99 < 3 ms | BR-1 | kernel, task context | not applicable (fixed kernel structures; no per-row resource limits; R3-R5-3) | not applicable (no determinism requirement on this row; R3-R5-3) | not applicable (no floating-point or approximate arithmetic on the path; R3-R5-3) |
| PC-15-3 | Virtual memory | diagnostic: TLB miss rate with and without 2 MiB on the declared workload; decision rule: 2 MiB default enablement only if the miss rate improves by at least 10 percent (R2-R5-2); the row also carries the huge first-touch fill cost | BR-1 | kernel, fault context | not applicable (fixed kernel structures; no per-row resource limits; R3-R5-3) | not applicable (no determinism requirement on this row; R3-R5-3) | not applicable (no floating-point or approximate arithmetic on the path; R3-R5-3) |
| PC-20-1 | Scheduler | context switch incl. XSAVE: p50 < 800 ns, p99 < 2 us; measured-components: 05 | BR-1 | kernel, switch section | not applicable (fixed kernel structures; no per-row resource limits; R3-R5-3) | not applicable (no determinism requirement on this row; R3-R5-3) | not applicable (no floating-point or approximate arithmetic on the path; R3-R5-3) |
| PC-20-2 | Scheduler | wake-to-run cross-CPU (idle target, same LLC): p99 < 5 us; measured-components: 05 | BR-1 | kernel, task context | not applicable (fixed kernel structures; no per-row resource limits; R3-R5-3) | not applicable (no determinism requirement on this row; R3-R5-3) | not applicable (no floating-point or approximate arithmetic on the path; R3-R5-3) |
| PC-20-3 | Scheduler | schedule() pick path, 16 runnable: p50 < 150 ns | BR-1 | kernel, task context | not applicable (fixed kernel structures; no per-row resource limits; R3-R5-3) | not applicable (no determinism requirement on this row; R3-R5-3) | not applicable (no floating-point or approximate arithmetic on the path; R3-R5-3) |
| PC-25-1 | Process | handle-table lookup: p50 < 40 ns (on the PC-30-1 path) | BR-1 | kernel, task context | not applicable (fixed kernel structures; no per-row resource limits; R3-R5-3) | not applicable (no determinism requirement on this row; R3-R5-3) | not applicable (no floating-point or approximate arithmetic on the path; R3-R5-3) |
| PC-30-1 | Syscall | trivial non-blocking call round trip: p50 < 60 ns; measured-components: 05 | BR-1 | kernel, task context | not applicable (fixed kernel structures; no per-row resource limits; R3-R5-3) | not applicable (no determinism requirement on this row; R3-R5-3) | not applicable (no floating-point or approximate arithmetic on the path; R3-R5-3) |
| PC-30-2 | Syscall | ABI page clock_gettime: p50 < 20 ns | BR-1 | user context | not applicable (fixed kernel structures; no per-row resource limits; R3-R5-3) | not applicable (no determinism requirement on this row; R3-R5-3) | not applicable (no floating-point or approximate arithmetic on the path; R3-R5-3) |
| PC-40-1 | Interrupt | ISR WCET bound at or under 2 us per registered ISR, justified and verified per THPCS 43.6; acceptance by bound (R1-R5-3) | BR-1 | kernel, ISR context | bounded loops declared at registration | not applicable (no determinism requirement on this row; R3-R5-3) | not applicable (no floating-point or approximate arithmetic on the path; R3-R5-3) |
| PC-40-2 | Interrupt | ISR distribution: p99.9 < 2 us per registered ISR; supporting evidence only | BR-1 | kernel, ISR context | not applicable (fixed kernel structures; no per-row resource limits; R3-R5-3) | not applicable (no determinism requirement on this row; R3-R5-3) | not applicable (no floating-point or approximate arithmetic on the path; R3-R5-3) |
| PC-50-1 | I/O | 4 KiB random read, QD 1, warm cache miss: p99 < 15 us; uniformly random 4 KiB offsets over a 256 MiB working set, cache-resident fraction 0 (R3-R5-3) | BR-1 | kernel, kworker context | not applicable (fixed kernel structures; no per-row resource limits; R3-R5-3) | not applicable (no determinism requirement on this row; R3-R5-3) | not applicable (no floating-point or approximate arithmetic on the path; R3-R5-3) |
| PC-50-2 | I/O | 4 KiB random read, QD 32: throughput within 95% of the device ceiling; same 256 MiB working set, offsets uniformly random (R3-R5-3) | none (device-relative) | kernel, kworker context | not applicable (fixed kernel structures; no per-row resource limits; R3-R5-3) | not applicable (no determinism requirement on this row; R3-R5-3) | not applicable (no floating-point or approximate arithmetic on the path; R3-R5-3) |
| PC-52-1 | Network | TCP RTT loopback half-trip: p50 < 15 us | BR-1 | kernel, flow CPU | not applicable (fixed kernel structures; no per-row resource limits; R3-R5-3) | not applicable (no determinism requirement on this row; R3-R5-3) | not applicable (no floating-point or approximate arithmetic on the path; R3-R5-3) |
| PC-52-2 | Network | 1500 B TCP send syscall-to-doorbell including the flow-CPU deferral hop (R5-R5-5): p50 < 5 us | BR-1 | kernel, task context (submitting CPU) through kworker (flow CPU) | not applicable (fixed kernel structures; no per-row resource limits; R3-R5-3) | not applicable (no determinism requirement on this row; R3-R5-3) | not applicable (no floating-point or approximate arithmetic on the path; R3-R5-3) |
| PC-55-1 | Filesystem | 4 KiB page cache read hit: p50 < 1 us | BR-1 | kernel, task context | not applicable (fixed kernel structures; no per-row resource limits; R3-R5-3) | not applicable (no determinism requirement on this row; R3-R5-3) | not applicable (no floating-point or approximate arithmetic on the path; R3-R5-3) |
| PC-55-2 | Filesystem | fsync 64 KiB file, FUA path: p99 < 400 us | BR-1 | kernel, kworker context | not applicable (fixed kernel structures; no per-row resource limits; R3-R5-3) | not applicable (no determinism requirement on this row; R3-R5-3) | not applicable (no floating-point or approximate arithmetic on the path; R3-R5-3) |
| PC-60-1 | IPC | futex wake: waker syscall entry to the woken task's first user instruction: p99 < 8 us (renamed, R2-R5-13) | BR-1 | kernel, task context | not applicable (fixed kernel structures; no per-row resource limits; R3-R5-3) | not applicable (no determinism requirement on this row; R3-R5-3) | not applicable (no floating-point or approximate arithmetic on the path; R3-R5-3) |
| PC-70-1 | Boot | kmain to init spawn: < 400 ms | none (own objective) | kernel, boot context | not applicable (fixed kernel structures; no per-row resource limits; R3-R5-3) | not applicable (no determinism requirement on this row; R3-R5-3) | not applicable (no floating-point or approximate arithmetic on the path; R3-R5-3) |
| PC-80-1 | Security | Ed25519 verify: p99 of per-MiB verify time < 3 ms on the declared target; workloads: the 70 boot image (KIF) and spawn-path images uniformly sampled over 4 KiB to 64 MiB containers, 25's cap (gates PC-70-1 and every spawn; R8-R5-6) | BR-1 | kernel, task context | not applicable (fixed kernel structures; no per-row resource limits; R3-R5-3) | not applicable (no determinism requirement on this row; R3-R5-3) | not applicable (no floating-point or approximate arithmetic on the path; R3-R5-3) |
| PC-C-1 | Composite | build-like mixed CPU and filesystem load, 8 processes; file sizes 4 KiB to 4 MiB; operation mix 60 percent read, 30 percent write, 10 percent create/delete, size mix 50 percent 4 to 64 KiB, 35 percent 64 to 512 KiB, 15 percent 0.5 to 4 MiB (R3-R5-3): per-task wall-time p99 within 1.5x of the BR-1 dual-target corpus result on the same hardware | BR-1 | mixed | 2 GiB floor per 01 | not applicable (no determinism requirement on this row; R3-R5-3) | not applicable (no floating-point or approximate arithmetic on the path; R3-R5-3) |
| PC-C-2 | Composite | network request-response stream (64 B request, 4 KiB response, exponential think time 5 ms mean) with concurrent QD-32 storage I/O: p99 < 50 us | BR-1 | mixed | 2 GiB floor per 01 | not applicable (no determinism requirement on this row; R3-R5-3) | not applicable (no floating-point or approximate arithmetic on the path; R3-R5-3) |
| PC-C-3 | Composite | console session replay: keystroke-to-echo p99 < 50 ms, an absolute user-perceivable target; measured-components: 65 (R2-R5-5) | BR-1 | mixed | 2 GiB floor per 01 | not applicable (no determinism requirement on this row; R3-R5-3) | not applicable (no floating-point or approximate arithmetic on the path; R3-R5-3) |

Every row carries the PerfContract field set declared above (R1-R5-2). The remaining Appendix F fields (component owner, declared effects, platform and ABI, ISA baseline, optional ISA extensions, memory-bandwidth assumptions, functional-correctness contract, concurrency contract, security contract, WCET requirement, TAIE analysis status, formal-verification status, known limitations) are carried at implementation by 92's rows and 91's suites rather than duplicated per row: a recorded design-phase decision (R7-R4-13). Micro rows are diagnostic; composite rows gate qualification (THPCS 40.2, R1-R5-5). Composite targets are revisable only through the register's revision mechanism and only before the first measurement of that row, never after (R2-R5-2).

Regression thresholds (THPCS 41.4, R1-R5-8):
- Composite rows: a regression above 5 percent on p50 or above 10 percent on p99 blocks acceptance of the change.
- Micro rows: tolerance 15 percent with a recorded-justification path.
- No aggregate score may trade a gain on one row against a regression on another; each row decides independently.

Candidate matrix (R2-R5-11). Hot-path rows, the class that requires the full candidate set: PC-10-1, PC-10-2, PC-15-1, PC-20-1, PC-20-2, PC-20-3, PC-25-1, PC-30-1, PC-30-2, PC-50-1, PC-52-2, PC-55-1, PC-60-1, PC-05-2, PC-80-1 (R3-R5-2). Other rows carry a per-row technical reason (R3-R5-2): PC-05-1 and PC-15-2, dominated by IPI delivery and invalidation hardware latency rather than instruction selection; PC-50-2, the device ceiling bounds the result; PC-52-1, the receive path is dominated by NIC DMA latency while PC-52-2 covers the same path's instruction cost; PC-70-1, PC-55-2, PC-40-1, PC-40-2, PC-C-1 to PC-C-3, and PC-15-3, single-implementation components and diagnostics. Cell values for the eleven THPCS Appendix B candidates:

| Candidate | Hot-path rows | Other rows |
|---|---|---|
| TETHER-REFERENCE | required | required |
| TETHER-SAFE-O2 | required | required |
| TETHER-SAFE-O3 | required | required |
| TETHER-LTO | required | not applicable (whole-program tests exist; single kernel image; reason recorded) |
| TETHER-PGO | required at first qualification | not applicable (reason recorded) |
| TETHER-UNSAFE | required | not applicable with reason |
| TETHER-INTRINSIC | required | not applicable with reason |
| ASM-X86 | required | not applicable with reason |
| ASM-A64 | not applicable (x86-64 only, 01) | not applicable (x86-64 only, 01) |
| JOINT | required | not applicable with reason |
| SMT-CANDIDATE | not applicable for R1: no solver-generated candidates are produced in R1; review trigger at R2 start (R2-R5-4) | not applicable for R1, same reason |

**Invariants**
1. A performance claim is a measured or objective value of a register metric; parameter constants live in component Formal Definitions; acceptance bounds always have rows (enforcement: audit; the claims check flags violations).
2. No row advances to Qualified without the full distribution record and the environment record (enforcement: error at the qualification gate).
3. Objective targets never appear in prose as achieved results (enforcement: audit).
4. A Failed row blocks the gate for that component (enforcement: error; THPCS 48.2).
5. Baseline records are frozen at capture; retuning requires a new BaselineId with a note (enforcement: audit).

**Integration Points**
Depends on: none (call edges). References (00 edge classes; R7-R4-8): 01 (targets), all component documents (objectives), 91 (test matrix), 92 (verification evidence classes).
Depended on by: the qualification gate (01 release mapping), the review protocol (95).
Signatures at the boundary:
```text
fn contract_add(c: PerfContract) -> Result<(), KErr>
fn claim_record(cl: Claim) -> Result<(), KErr>
fn contract_status(id: ContractId) -> Result<Status, KErr>
```

**Known Limitations**
No row has a measurement; the entire register is Draft at E0. BR-1 requires reference hardware not yet procured (01 CPU column Unknown). The dual-target corpus exists as a method, not yet as code; until the corpus exists, no row can enter Measuring.
