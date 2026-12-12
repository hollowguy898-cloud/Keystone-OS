# Security Baseline

**Abstract**
This component owns the threat model, the privilege model, the signing trust chain, the entropy source, the memory-pressure policy, the exception records, and the hardening baseline. Inputs are policy from 01 and the trust store semantics. Outputs are enforced checks at every boundary below and audit records in the structured log (65).

**Formal Definitions**
```text
TrustStore   = struct {
    root:    Ed25519,             // embedded in ksboot at ksboot build time (70)
    keys:    Vec<DelegatedKey>,   // delegated signers; each entry carries expiry
                                 // semantics and a usage scope; the compiled-in
                                 // revocation list is checked at verify time
}
DelegatedKey = struct {
    key:      Ed25519,
    expires:  u64,               // checked at verify time (R2-R4-1)
    usage:    enum { Kernel, Init, Driver, UserImage },
}                             // class mapping (R4-R4-6): the embedded root or
                              // Kernel-scoped keys sign KIF; the root or Init-scoped
                              // keys sign the init image; UserImage-scoped keys sign
                              // user images; Driver is reserved for R2; scoping is
                              // enforced at verify time in ksboot and the 25 loader
                              // (R2-R4-1)
// revoked: compiled-in revocation list, updated on rebuild

EntropyPool  = struct {
    state:   CsprngState,         // ChaCha20-based DRBG
    estimate: AtomicU64,          // bits of entropy mixed, per the credit table below
}
```
There is no Principal or CapSet type: authority flows only through handle rights with the transfer rule (25, 60). The ASLR and getrandom policy below is part of this document.

**Algorithm**
Threat model (THPCS 34.2, with assets, objectives, entry points, and trust boundaries):
- Assets: process isolation, kernel integrity, secrets, availability of the console path.
- Security objectives: unsigned code never executes; one process cannot read or write another process's memory; no process can consume unaccounted kernel memory; the console path stays available (R2-R4-5).
- Attacker capabilities: unprivileged user code, network input, file contents. Out of scope: physical access, firmware compromise above the Secure Boot chain, proximity side channels.
- Entry points (the complete list): syscalls (30), page faults (15), the ABI pages (30), submission ring entries (50), network frames (52), on-disk metadata (55), the KEF image parser (25), ACPI table parsing (70), boot config (70), grant operations (60), and the ring-3 exception vectors handled by 40: #DE, #BP, #OF, #AC, #DB, #GP, #UD, #NM, #XM, #MF, and #SS (R5-R3-1, R7-R4-24).
- Trust boundaries: user to kernel at the entry points above; device to kernel at the DmaDomain edge (50); disk to kernel at the mount validation edge (55).
- R1 is single-operator, multi-process (01): a second local user is not in the R1 threat model; accounts and inter-user protection are deferred to R2 and recorded in 01.

Hardening baseline:
1. SMEP and SMAP mandatory; boot refuses without them (01). SMAP brackets every user access with STAC/CLAC (30).
2. W^X at every mapping path: mmap, mprotect, image load, grant_map. Anonymous regions never gain x; x is possible only on regions carrying a verified image record; grants are r and w only (15, 60).
3. KASLR of the kernel base applied by ksboot; user ASLR by the randomized load bias in 25; the fixed ABI pages are excluded and declared (30).
4. Kernel stacks 16 KiB, interrupt stack 8 KiB, NMI stack 4 KiB, double-fault stack 4 KiB, all with guard pages (05, 40); the task-stack depth budget is declared per syscall path (25; R8-R3-13).
5. No setuid mechanism; authority flows only through transfer-gated handles (25).
6. All executable images are Ed25519-verified before mapping; image sections are private copies owned by the process, never page-cache aliases; unsigned code never executes (25).
7. The IOMMU is mandatory; every device sits in its own DmaDomain attached before the controller is enabled; there is no identity window (50, 01).
8. Secrets: the R1 secret material is the DRBG state (40); it lives in the statically placed EntropyPool, and zeroization on reseed uses volatile stores plus a compiler barrier the toolchain cannot remove (THPCS 34.9; R7-R4-15). Constant-time, per routine (THPCS 34.5, 34.6): Ed25519 verification operates on public keys and public signatures, so constant-time behavior is not required for it; the DRBG must not use secret-dependent table indices or branches, and the evidence plan (target, compiler, input classification, leakage model, analysis method) is due before the R1 milestone closes. Both ship on security boundaries; this is what is claimed about each (R1-R4-9).
9. Entropy (executed by 40 per this policy): the credit table, the aperiodic-only interrupt credit, the sampled quantity, and the mixing construction are declared there; the runtime health-test failure rule (quarantine, audit, serve-until-reseed-bound then KErr::Busy, estimate reset at reseed) is specified in 40 and mirrored here as policy (R3-R4-6). RDRAND is mandatory (01); there is no RDRAND-absent fallback; the ksboot reduced-entropy exception is deleted as dead. Entropy credit table (the recorded-assumptions artifact 40 cites; R7-R4-7): RDRAND — sampled quantity: the generator output word; credit: 1:1 after the 01 startup and continuous health tests; per-sample bound: none beyond the health tests; exclusions: none. Aperiodic interrupt timing — sampled quantity: the TSC read at interrupt entry; credit: 1 bit per 1000 aperiodic interrupts; per-sample bound: 1 bit per sample; exclusions: periodic sources (fixed-period timer interrupts) are never credited.
10. Speculative execution: on CPUs with architectural mitigations, no software thunking; otherwise retpoline-class mitigation at boot and it is recorded. Residual exposure is the exception record below, not a silent omission.

Memory pressure policy, stages in order (R2-R4-11). Executor and context (R6-R2-4, R7-R4-5, redesigned R8-R2-1): the stage-0 trigger is observed at 10's alloc entry, before the domain lock, against a summed free counter; stage 1 (clean-frame reclaim, domain and page-cache classes only, both inside the ring class in the 20 order) may run in the task context of the allocator that observed the shortfall; stage 2 (writeback) never runs in the shortfall-observing allocator's context — the observer posts the writeback as a DeferredWork item to a kworker and arms the 40 OneShot, and the observer's alloc proceeds or returns KErr::NoMem if stage 1 did not free enough; an allocator call made from inside a reclaim path returns KErr::NoMem instead of recursing (the in-reclaim guard), failing a writeback batch transactionally per 55's existing discipline; the 500 ms kill-entry window is armed as a 40 OneShot timer whose callback runs in the arming CPU's kworker and applies stage 3; 55 mirrors this ownership in its eviction paragraph, and 20's lock order records the rule.
0. Entry trigger: reclaim begins when global free memory falls below the 64 MiB reserve.
1. Reclaim clean page-cache frames (55): immediate, no I/O.
2. Write back dirty page-cache frames within the bounded per-device budget (55), executed by the kworker the shortfall observer posted.
3. Kill-entry threshold: kill only when stages 1 and 2 cannot raise free memory above the reserve within 500 ms of sustained stage-1/2 activity. Victim selection (R3-R4-5): rank by absolute charged frames first, with charged over quota only as a secondary preference among near-equal consumers; the OOM-protected set (init, the console service, the log service) is skipped unless it is the only remaining candidate; ties break toward the longer-lived process; when no unprotected process has a nonzero charge, the policy records the condition and refuses to kill. The victim score draws on 25's charged counter, which is per-reference-owner (R8-R2-5: mappings, pins, grant creation references, and kernel buffers including socket queues — every reference-holding principal is charged for the references it holds, so grant-backed retention is always visible to the ranking); the highest-ranked victim is killed; the OOM audit event uses the pre-allocated LogRing write path (65), safe under exhaustion. Kill dampening: a minimum 500 ms interval between kills, a per-process kill counter in the audit record, and escalation to a forced reclaim before any second kill of the same process. The console path and the kernel reserve are protected by 10's KernelReserve pool (the pre-reserved frames, carved at handoff and allocated only to the reclaim paths and the 50 reset path by reserve token; R8-R2-8).

Defense-in-depth decisions (THPCS 34.11, each recorded):
- Stack canaries: adopted.
- Kernel CFI: deferred pending target hardware; review tied to target matrix population.
- Read-only mappings of static data: adopted (W^X table immutable, 30).
- Guard pages: adopted (item 4).
- Hardened allocation (freed-frame scrubbing on release in debug builds): adopted for the debug matrix rows (91).
- Address-space isolation above single AS: deferred with accounts to R2 (01).

Privileged operation register (THPCS 35.1; reviewer is the round record that covered the operation):

| # | Operation | Module | Level | Preconditions | Reviewer |
|---|---|---|---|---|---|
| 1 | syscall MSR trampoline and swapgs | 30 | ring0 | FMASK set; per-CPU state published | R3 round 1 |
| 2 | CR3 and PCID switch | 05, 15, 20 | ring0 | next AS valid; the incoming AS cpus bit is set under the AS lock before the CR3 load; flush_pending checked under the same lock (R7-R3-9, R7-R4-23) | R3 round 1 |
| 3 | invlpg local invalidation | 05 | ring0 | current AS is the target AS | R3 round 1 |
| 4 | ipi_shootdown (INVPCID per PCID; kernel-half remappings use the all-context-including-globals invalidation, INVPCID type 3, R8-R3-9) | 05, 15 | ring0 | BatchDesc alive; written to the target's per-CPU mailbox under the target's batch lock with a release store before the ICR write, and the initiator holds each target's batch lock until that target's acknowledgement (R8-R3-12); no lock held other than the target batch locks | R3 round 1 |
| 5 | ipi_resched | 05, 20 | ring0 | target CPU valid | R3 round 1 |
| 6 | x2APIC init and MSR access | 40, 70 | ring0 | mandatory feature check passed | R3 round 1 |
| 7 | LAPIC timer programming (MSR) | 40 | ring0 | heap lock held (the 40 enqueue path) or rq lock held with the armed-deadline word read (the 20 scheduler path); never both (R8-R4-10) | R3 round 1 |
| 8 | MSI-X vector programming | 40, 50 | ring0 | device owned; domain attached | R3 round 1 |
| 9 | IOAPIC platform path (SCI, PS/2) | 40 | ring0 | platform device declared | R3 round 1 |
| 10 | HPET MMIO access (calibration) | 40, 70 | ring0 | ACPI HPET present | R3 round 1 |
| 11 | IOMMU domain create, attach, unmap, IOTLB invalidate | 50 | ring0 | DMAR present; VT-d check passed | R4 round 1 |
| 12 | io_ring_create double mapping | 50 | ring0 | pages pinned; alias registered | R4 round 1 |
| 13 | ring index private copies | 50 | ring0 | ring owned by caller | R4 round 1 |
| 14 | image verify (Ed25519) | 25, 70 | ring0 | full read before verify | R4 round 1 |
| 15 | grant create, map, revoke | 60 | ring0 | create: granter owns frames; map: epoch validated before any publish, AS then grant, dead releases both; revoke: epoch advanced and mappings iterated under the grant lock, unmap and reference drop lockless (R5-R4-5) | R4 round 1 |
| 16 | mprotect permission change | 15, 30 | ring0 | max_perm check; shootdown after | R4 round 1 |
| 17 | unmap with shootdown | 15, 30 | ring0 | range valid; ack before return | R4 round 1 |
| 18 | KASLR bias application | 70 (ksboot) | loader | position-independent image verified | R3 round 1 |
| 19 | initial PML4 and direct map construction | 70 (ksboot), 15 | loader | memory map parsed | R2 round 1 |
| 20 | SMP trampoline (INIT/SIPI/SIPI, long mode) | 70 | ring0 | MADT parsed; trampoline at 0x8000 | R3 round 1 |
| 21 | vol_mount (mount validation) | 55 | ring0 | write right on the block-device handle; validation table passed | R4 round 2 |
| 22 | frame alloc/free/refc (metadata state machine) | 10 | ring0 | state transitions per the 10 table | R2 round 1 |
| 23 | page fault resolution (PTE CAS) | 15 | ring0 | region lookup; CAS install | R2 round 1 |
| 24 | LogRing write (restricted context) | 65, 80 | ring0 | no alloc, no I/O on the path | R4 round 2 |
| 25 | interrupt-state manipulation (cli, sti) | 30, 05, 40 | ring0 | per the entry and lock contracts | R3 round 2 |
| 26 | descriptor-table loads (lgdt, lidt, ltr) | 05, 70 | ring0 | GDT and TSS declared in 05; two-stage trampoline: the 16-bit stub loads the bootstrap GDT, ap_entry loads the per-CPU GDTR and performs ltr (70; R7-R3-11) | R3 round 2 |
| 27 | XCR0 programming (XSETBV) | 05, 70 | ring0 | XSAVE area sized at bring-up | R3 round 2 |
| 28 | PCIe config-space and BAR access | 50, 70 | ring0 | controller owned; domain attached | R3 round 2 |
| 29 | hlt (idle path) | 20 | ring0 | idle task defined; the waiter-count rule of 20 applies: hlt is permitted with the SAFE_POINT_INTERVAL timer armed when waiters are present (R3-R1-11) | R1 round 3 |
| 30 | port I/O class (PS/2 at 0x60 and 0x64, serial ports) | 40 via 05 | ring0 | platform device owned; byte-wide accesses per the controller contract (R4-R4-4) | R3 round 4 |
| 31 | IA32_TSC_AUX programming | 05, 70 | ring0 | bring-up; RDTSCP mandatory (01) (R4-R4-4) | R3 round 4 |
| 32 | CR4 and CR0 bring-up programming (SMEP, SMAP, MCE, PAE, PCIDE, PGE, OSFXSR, OSXMMEXCPT, OSXSAVE set; AM clear; PG, WP set) and EFER programming (SCE, NXE, LME/LMA set) | 05 via 70, ap_entry; the long-mode entry subset (EFER.LME, CR4.PAE, CR3, CR0.PG) is programmed by the trampoline stub from the real-mode bootstrap environment before ap_entry's first instruction (R8-R3-7) | ring0 | the 01 feature checks passed at the earlier gate; OSXSAVE programmed after the XSAVE check (R6-R3-1, R7-R3-10); the stub's real-mode MSR/CR accesses carry the bootstrap-environment precondition (R8-R3-7) | R3 round 6 |
| 33 | interrupt entry stub (scratch save, depth-test stack switch, ring test) | 40, 05 | ring0 | depth test and ring test from the saved frame; no lock acquired on the interrupt stack (R7-R4-22) | R3 round 7 |
| 34 | NMI entry stub (IST2, GS-free discovery path) | 05, 40 | ring0 | NMI vector; record-only body; no swapgs (R7-R4-22) | R3 round 7 |
| 35 | context-switch save/restore (XSAVEOPT, callee-saved GPRs, KERNEL_GS_BASE exchange) | 05, 20 | ring0 | AS-lock section completed; interrupts disabled for the switch portion (R7-R4-22) | R3 round 7 |
| 36 | STAC/CLAC (SMAP bracket) | 15, 30 | ring0 | only inside a fault-safe accessor bracket, one access per bracket, never spanning a park, a second accessor, or any lock acquisition (R8-R4-13) | round 8 |

Unsafe operation register (THPCS 18.1, Appendix L format; R5-R4-3). Security review status for the 01 release mapping is produced by the 80 register tables, now both of them:

| # | Operation | Module | Category | Reason safe Tether is insufficient | Preconditions | Reviewer |
|---|---|---|---|---|---|---|
| U1 | ABI data alias (one frame set, two mappings) | 30 | aliasing | the kernel must publish time data readable in user mode without a copy per access | user mapping R, kernel RW alias; never X; pages held for the system lifetime; no safe borrow spans both aliases (R6-R3-6) | R3 round 2 |
| U2 | direct map of all physical memory | 15 (ksboot builds, 15 maintains) | aliasing | the kernel must address any frame it owns without per-frame mappings | RW, NX, kernel-only; no user PTE points into it; never executable | R2 round 1 |
| U3 | Handoff framebuffer Device region at spawn | 25 | device mapping | the console service renders without kernel mediation per frame | write-combining, NX, excluded from user ASLR, revocable at AS teardown; the range is never allocatable | R4 round 2 |
| U4 | FixupTbl (accessor fixup table) | 15 | fault recovery | the fault-safe accessors need a #PF recovery path inside kernel text | only accessor-bracketed copies covered; entries are kernel text ranges with recovery points; consulted before #PF routing (R6-R5-7) | R3 round 5 |
| U5 | io_ring double mapping | 50 | aliasing | user and kernel must share ring memory without a copy per operation | pages pinned for the ring lifetime; both mappings RW never X; no safe borrow spans both aliases | R4 round 1 |
| U6 | ABI code page alias (one frame set, two RX mappings) | 30 | aliasing | the user runtime needs fixed-address entry code readable in user mode without a copy | both mappings RX, never W; frames statically placed in the kernel image and covered by the kernel image signature; remapped at every spawn (25); excluded from user ASLR with the fixed vaddr (R8-R3-15, R8-R4-12) | round 8 |

Appendix L remainder, per row (R6-R4-5; rewritten and scoped to the rows it describes, R7-R3-6, R7-R4-6, R7-R5-12):
- Source location: to be recorded per block at implementation; the design-phase omission is recorded here (R7-R4-14).
- U1 (ABI data alias): memory regions: the ABI data page frames, statically placed in the kernel image and remapped at every spawn (25). Ownership and aliasing: the alias pair is created only by 30; both mappings exist for the system lifetime; no safe borrow spans both. Pointer provenance: the frames flow only through the static image. Alignment: page-granular. Contexts: publication in the timekeeper's task context every TIMEKEEPER_INTERVAL (40), the watchdog-removal publication of cpu_online by the housekeeping kworker (40), and remap at spawn (task context) (R8-R3-14). Effects: seqlock publication only. Failure behavior: none at runtime (static placement, no allocation, no runtime creation). Evidence: no SMT row targets the alias; the publication routine's transactionality is a per-mechanism 91 obligation (R7-R4-25, R8-R5-10). Tests: the 91 syscall ABI suite.
- U2 (direct map): memory regions: all physical RAM, mapped once by ksboot before kmain. Ownership: kernel-only for the system lifetime. Alignment: page-granular. Contexts: bring-up (loader) and maintenance in task context. Effects: fills and copies only. Failure behavior: none (constructed before kmain). Evidence: VP-15-1 (the fault paths that use it). Tests: the 91 boot phase suite.
- U3 (framebuffer Device region): memory regions: the Handoff framebuffer MMIO range. Ownership: kernel-mapped at spawn, revocable at AS teardown; the range is never allocatable. Alignment: page-granular. Contexts: spawn (task context); user runtime access. Effects: console rendering; no other device side effects. Failure behavior: spawn failure propagates and no mapping is created. Evidence: VP-25-1. Tests: the 91 spawn conformance suite.
- U4 (FixupTbl): memory regions: kernel text ranges; the table is read-only kernel data. Ownership: installed at init, immutable after. Alignment: none (instruction-boundary entries). Contexts: exception context at consultation (the #PF entry, before routing) and task context at installation. Effects: accessor error-path recovery only. Failure behavior: a miss is a kernel panic (the ring-0 default). Evidence: VP-15-2 (the fault races around the accessors). Tests: the 91 entry-audit obligations carry a FixupTbl case (R7-R4-6).
- U5 (io_ring double mapping): memory regions: the ring frame set, pinned for the ring lifetime. Ownership: created only by io_ring_create (a runtime syscall), removed at ring or device teardown; no safe borrow spans both aliases. Pointer provenance: the frames flow through the 10 state machine and the 50 pin path. Alignment: page-granular. Contexts: task context (creation, submission, teardown). Effects: shared ring memory between user and kernel. Failure behavior: runtime creation failure returns KErr (NoMem, Invalid, Busy) with no partial alias; teardown interruption is handled by the teardown order (acknowledgement, unmap, IOTLB invalidate, unpin). Evidence: VP-50-1 and VP-50-2. Tests: the 91 ring conformance suite.
- U6 (ABI code page alias): memory regions: the ABI code page frames, statically placed in the kernel image. Ownership: the alias pair is created only by 30 at spawn; both mappings exist for the system lifetime. Pointer provenance: the frames flow only through the static image, covered by the kernel image signature. Alignment: page-granular. Contexts: remap at spawn (task context); execution in user context. Effects: fixed-address entry code (clock read, getcpu); no data effects. Failure behavior: none at runtime (static placement, no allocation, no runtime creation). Evidence: the 91 syscall ABI suite (the entry functions' conformance); no SMT row targets the alias. Tests: the 91 syscall ABI suite (R8-R3-15, R8-R4-12).
Last review revision: round 8, revision 9 (R7-R3-6, R7-R4-6, R8-R3-14, R8-R3-15, R8-R4-12, R8-R5-10).

Exception records (THPCS 52.3, all eight fields each). RDRAND is mandatory (01) so the ksboot reduced-entropy case is dead and carries no record (R2-R4-6):

| Field | Speculative execution exception |
|---|---|
| Requirement | THPCS 34.7 |
| Scope | user-to-user cross-address-space transient execution, R1 |
| Reason | mitigation selection depends on the target CPU population, Unknown in 01 |
| Risk | cross-address-space secret disclosure between local processes |
| Compensating controls | process isolation, KASLR, user ASLR, single-operator deployment |
| Expiration | the earlier of R2 start or 2027-06-30 |
| Approving authority | the spec owner per 95 (exception approvals are recorded in the round records) |
| Approval | recorded in round-2 and round-3 of the spec owner's round records (maintained outside the repository per 95) |

Audit: security events (image verification failures, grant revocations, OOM kills with dampening counters, entropy state, IOMMU violations, log chain breaks) go to the structured log (65) with bounded formatting; the write path is safe under failure and exhaustion (pre-allocated LogRing).

Algorithm complexity: not applicable (policy document; the checks above are the algorithm).

**Invariants**
1. No mapping is both writable and executable, checked at every mapping path: mmap, mprotect, image load, grant_map (enforcement: error KErr::Perm; restated by 15 invariant 2).
2. No unsigned image is ever mapped executable; verification precedes mapping; image sections are private copies (enforcement: audit; 25 invariant 4).
3. Entropy is never served before the DRBG is seeded (enforcement: error KErr::Again).
4. A revoked grant cannot be re-mapped; the epoch check rejects stale grants (enforcement: Construct, verified by 92 row VP-60-2; 60; R4-R5-5).
5. Every privileged operation appears in the register above with reviewer and preconditions (enforcement: audit; the table is the artifact).
6. Every unsafe operation appears in the unsafe register with the Appendix L remainder carried per row (R7-R4-22) (enforcement: audit; the table and the remainder block are the artifact).
7. The OOM kill target is computed only from recorded inputs (the charged and quota counters, the declared protected set, and process lifetime), never from unrecorded heuristics (R4-R4-9) (enforcement: audit).
8. No exception is active without a record in the table above (enforcement: panic; the release gate refuses).

**Integration Points**
References (policy is referenced, not called; 00 edge classes; R7-R4-9, R7-R5-4): 01 (policy, mandatory features), 70 (feature checks, trust chain), 25 (grant model, quota), 15 (W^X), 50 (IOMMU). Call edge: 65 (log; 80 calls log_write).
Depended on by: every component that performs a privileged operation; the release process (security review gate).
Signatures at the boundary:
```text
fn verify_image(buf: &[u8]) -> Result<ImageId, KErr>
fn getrandom(out: &mut [u8]) -> Result<(), KErr>
fn audit(ev: SecEvent) -> Result<(), KErr>
// SecEvent = struct { kind: SecEventKind, ts: u64, detail: [u8; 16] }, declared here
// (R8-R5-4); SecEventKind enumerates the 80 audit classes (image verification
// failure, grant revocation, OOM kill, entropy state, IOMMU violation, log
// chain break)
```

**Known Limitations**
Key rotation and delegated-key revocation require a rebuild; the compiled-in list is the mechanism (70, 92). No mandatory access control in R1; the capability grant model is the only policy mechanism. On-disk authenticity is out of scope for the fixed root volume (55) and crc32c is accidental-corruption detection only. Constant-time evidence for the DRBG is pending; until recorded, the DRBG requirement is stated but not claimed as verified.
