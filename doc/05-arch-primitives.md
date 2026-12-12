# Architecture Primitives

**Abstract**
This component owns the per-CPU areas, atomics and barriers, inter-processor interrupts, TLB operations, the address-space switch, the context-switch core, the entry trampolines with their descriptor tables and MSRs, and the NMI discovery path. Inputs are requests from L1 and L2 components. Outputs are the completed primitive operations and, for shootdowns, acknowledgment state.

**Formal Definitions**
```text
PerCpu = struct {
    self:      *PerCpu,            // GS base; fixed at bring-up (70)
    cpu:       CpuId,
    current:   AtomicU64,          // current TaskId, published before interrupts on entry
    cur_kstack: *u8,              // current task's kernel stack top, published at
                                  // context switch before user return; TSS.rsp0 is set
                                  // to it at every switch, so ring-3-origin exceptions
                                  // and syscalls enter on the current task's stack
                                  // (R3-R3-1). There is no per-CPU trampoline stack and
                                  // no IST for #PF.
    int_stack: *u8,               // per-CPU interrupt stack, 8 KiB, guard page below;
                                  // external IDT gates carry no IST selector: the stub
                                  // performs the software depth-test switch (R4-R3-2)
    nmi_stack: *u8,               // NMI stack, 4 KiB (IST2), guard page
    df_stack:  *u8,               // double-fault stack, 4 KiB (IST3), guard page
    quiesce_gen: AtomicU64,       // incremented at every safe point, every schedule,
                                  // and every idle hlt-wake (20);
                                  // read by 10's accounting and by revocation waiters;
                                  // NMI handlers read it, never increment it
    in_idle:   AtomicBool,        // set by the idle body (20) before every hlt and
                                  // cleared on every wake; the NMI handler reads it:
                                  // a halted CPU is healthy by definition and is
                                  // excluded from the watchdog stall test (40;
                                  // R7-R1-1, R7-R3-1)
    pending:   AtomicU32,         // bit 0: dwork_pending (set by 40's ISR or by a remote
                                  // defer_to, consumed at an
                                  // interrupt return only when the interrupted context is
                                  // task context with preempt_count zero; never consumed
                                  // from a nested ISR; deferred to the next safe point
                                  // while preempt_count is nonzero, 20; R4-R1-1);
                                  // bit 1: need_resched
}

TaskCtx = struct {                // the switch-side context record (R7-R5-9)
    callee_gprs: [u64; 8],        // callee-saved GPRs
    xsave_area: *u8,              // XSAVE image, sized from the boot CPU
    user_gsbase: u64,             // the task's user GS base, preserved across switches
}

Gdt   = [SegmentDesc; 5]          // null, ring-0 code, ring-0 data, ring-3 code
                                  // (loaded by sysret; no other use in R1), ring-3
                                  // data (loaded by sysret; no other use in R1)
                                  // (R7-R3-22)
Tss   = struct {                   // one per CPU; holds IST2 (NMI, vector 2) and
                                  // IST3 (#DF, vector 8); external interrupt gates
                                  // select no IST (R4-R3-2); ist[0] (IST1) is
                                  // unused in R1 and reserved (R5-R5-10)
    ist: [*u8; 3], rsp0: *u8,
}
MsrSet = struct {                  // programmed at bring-up; owner of the values.
                                  // Bring-up programming (R7-R3-10; 80 register rows 26,
                                  // 27, 32): EFER.SCE (the syscall instruction),
                                  // EFER.NXE (every NX claim), EFER.LME/LMA (long mode);
                                  // CR4.MCE set and CR0.AM clear (R6-R3-1); CR4.PAE,
                                  // CR4.PCIDE, CR4.PGE, CR4.OSFXSR, CR4.OSXMMEXCPT,
                                  // CR4.OSXSAVE (programmed after the 01 XSAVE check),
                                  // CR0.PG and CR0.WP (read-only static data). The BSP
                                  // side is programmed by 05 via 70; each AP side is
                                  // programmed by ap_entry (70)
    star:     u64,                 // sysret selector layout: ring-0 and ring-3 selectors
    lstar:    u64,                 // syscall stub address (30)
    sfmask:   u64,                 // FMASK: IF, DF, AC cleared on entry
    kgsbase:  u64,                 // KERNEL_GS_BASE; two-interval rule (invariant 5)
    tsc_aux:  u64,                 // IA32_TSC_AUX = CpuId, the data source of the
                                  // getcpu fast path (30); RDTSCP is mandatory (01)
}

BatchDesc = struct {              // shootdown batch, reference-counted
    range:    VRange,
    full_as:  bool,               // above the 64-page threshold: single PCID flush
    pcid:     u16,
    ack:      AtomicU32,          // remaining acknowledgements
}
AckState  = enum { Done, Pending, Failed }
CpuBitmap = u64                   // bit per CPU, 0..63
Bitmap   = u64                    // bit per CPU, 0..63; CpuBitmap is the
                                  // ipi_shootdown parameter name (R6-R5-6)
PioWidth = enum { Byte, Word, Dword }   // the pio access width (R7-R1-20, R7-R5-9)
```
Per-profile ordering contract: KS-A (x86-64 TSO) release stores are ordered and plain loads are ordered; KS-B requires acquire loads at consumers and a release barrier before device doorbell stores. Every ordering claim in an L1 or L2 document names its profile through these primitive names.

**Algorithm**
`ipi_shootdown(cpus, batch)`: a self-targeted batch is applied synchronously on the initiator before the wait begins, with the initiator's acknowledgement counted before waiting (R2-R1-5). For each remaining target CPU, send the shootdown vector carrying a pointer to the shared BatchDesc; the receiving CPU applies INVPCID by PCID (or a full flush when full_as), decrements ack with a release store, and returns from the IPI. The initiator waits with interrupts enabled, holding no other lock, and returns Done when ack reaches zero. Cost O(k) in targets, O(1) per target, space O(1) per batch.

`as_switch(next)`: KS-A loads CR3 with the target PCID; the NOFLUSH bit is set only when switching to an AS whose PCID has not been stolen or flushed since this CPU last ran it; otherwise the load flushes. KS-B loads TTBR0 with the ASID and the equivalent rule (R2-R3-9). Cost O(1).

`context_switch_core(cur, next)`: infallible, `() -> ()`; the caller validates next (AS valid, ctx mapped) before entry, per the privileged-operation register. Sequence: with interrupts disabled, take the AS lock, set the incoming AS cpus bit, check flush_pending (flush if set), release the AS lock; save the outgoing context (XSAVEOPT for vector state sized from the boot CPU, callee-saved GPRs, the outgoing task's user GS base into its TaskCtx); load the incoming task's user GS base into KERNEL_GS_BASE; perform as_switch when the AS differs; restore the incoming context. The outgoing task is on_cpu and not wakeable until its ctx save completes; the subsequent enqueue or rq lock handoff is the release publication (THPCS 16.4). The switch portion runs with interrupts disabled; interrupts are re-enabled after (20 invariant 6) (R2-R2-5, R2-R1-15).

NMI discovery path: the NMI handler is GS-free end to end (R3-R3-3). The NMI stub runs on IST2, reads the CPU id from the x2APIC ID MSR (MSR 0x802), and reaches a fixed per-CPU pointer table through RIP-relative addressing from the stub; all NMI work goes through that table and NMI-safe buffers, so no swapgs is performed on either side and the interrupted GS state is preserved by construction. There is no entry_depth flag. 30 step 6 and 40's NMI paragraph reference this mechanism.

`timer_reprogram(deadline)`: KS-A writes the TSC-deadline value to MSR 0x6E0 with a release store (the mode is mandatory, 01); KS-B programs the architectural timer. Called by 40's timer programming path; cost O(1).

`icr_nmi(cpu)`: sends an NMI to the target CPU through the local APIC ICR with NMI delivery mode (self-delivery when the target is the local CPU, as the housekeeping watchdog pings itself); the receiving CPU enters the 40 NMI path, which is record-only. The watchdog ping path is the sole user in R1 (40; R7-R3-5). Cost O(1).

`pio(port, width, val)`: typed port-I/O abstraction for kernel-side platform device access (PS/2 at 0x60 and 0x64, serial); the only sanctioned ring-0 access class for port space (R3-R3-4). Cost O(1).

Entry trampolines: the syscall trampoline is defined normatively in 30; the interrupt trampoline in 40; this component owns the per-CPU state, the descriptor tables, the MSRs, and the IST assignments they use (R3-R3-6). The interrupt trampoline includes the return path: after the ISR, the stub performs the depth-test switch back to the interrupted stack, and the interrupt-return consumption (20) executes on the interrupted task's kernel stack in task context, so no ISR-time lock acquisition occurs on the interrupt stack (R7-R1-17).

Complexity: all primitives O(1) except ipi_shootdown O(k) in targets. Space: fixed per-CPU structures, O(64).

**Invariants**
1. PerCpu.current is published before interrupts are enabled on any entry path (enforcement: panic, checked by the 91 entry-audit obligations, the checklist record kept by 91; R7-R4-10).
2. A BatchDesc is alive until ack reaches zero; never reused while pending (enforcement: Construct, verified by 92 row VP-05-2).
3. The ctx-save publication establishes happens-before for every later reader of TaskCtx (enforcement: Construct, verified by 92 row VP-05-3).
4. IST stacks have guard pages below them and are never used by task context (enforcement: panic).
5. KERNEL_GS_BASE two-interval rule: while the CPU is in ring 0, KGSB holds the user GS base of the context that will next run in ring 3 (the interrupted task, or the incoming task after a switch); while the CPU is in ring 3, and from the exit swapgs to the sysret, KGSB holds the per-CPU base; the entry and exit swapgs exchange the two (R3-R3-2). The NMI path performs no swapgs in either interval (enforcement: Construct, verified by 92 row VP-05-4).
6. The flush_pending handshake happens under the AS lock inside the switch; the initiator sets the flag under the AS lock before its first bitmap read (enforcement: Construct, verified by 92 row VP-15-3).

**Integration Points**
Depends on: none (consumes Handoff data from 70 at bring-up; handoff-data class, 00).
Depended on by: 10 (per-CPU areas, quiesce_gen accounting), 15 (tlb_invalidate_local, ipi_shootdown, as_switch, fences), 20 (context_switch_core, ipi_resched, per-Cpu, quiesce_gen, in_idle), 30 (trampoline state, MsrSet), 40 (vectors, per-Cpu, timer_reprogram, icr_nmi), 50 (fences, per-profile doorbell ordering), 52 (doorbell ordering), 70 (per-CPU and IST setup, bring-up programming).
Signatures at the boundary:
```text
fn ipi_resched(cpu: CpuId) -> Result<(), KErr>
fn ipi_shootdown(cpus: CpuBitmap, batch: &BatchDesc) -> Result<AckState, KErr>
fn tlb_invalidate_local(r: VRange) -> Result<(), KErr>
fn as_switch(next: &AddressSpace) -> Result<(), KErr>
fn fence_release() -> (); fn fence_acquire() -> ()
fn context_switch_core(cur: &mut TaskCtx, next: &TaskCtx) -> ()
fn timer_reprogram(deadline: u64) -> Result<(), KErr>
fn icr_nmi(cpu: CpuId) -> Result<(), KErr>       // watchdog ping (40; R7-R3-5)
fn pio(port: u16, width: PioWidth, val: u32) -> Result<u32, KErr>
fn percpu(cpu: CpuId) -> Result<&PerCpu, KErr>
```

**Known Limitations**
One shootdown vector and one reschedule vector; vector allocation is fixed at boot. BatchDesc payload is a pointer; at most one outstanding batch per initiator, concurrent initiators queue by the per-CPU batch lock, a leaf class in the 20 order acquired with no other class held (R7-R1-9). The XSAVE area is sized from the boot CPU; heterogeneous XSAVE component sets are out of scope for the declared target (single-CPU-model requirement recorded in 01). User-mode GS is unspecified in R1: there is no user GS API in the syscall set (30); the kernel preserves whatever user value the task had in TaskCtx (R2-R3-1).
