# System Call Interface

**Abstract**
This component owns the syscall entry and exit paths, the syscall table, argument validation, the user-mode ABI pages, and the error model. Inputs are user-mode `syscall` instructions and reads of the ABI pages. Outputs are `Result` values in registers and side effects in kernel components.

**Formal Definitions**
```text
SyscallId   = u32                // stable per ABI version; versions are additive only
SeqLock<T>  = struct {           // the publication seqlock, owned here (R8-R5-4):
    seq:     AtomicU32,          // the writer stores odd, writes the fields, stores
    val:     T,                  // even with release; readers retry on change or odd
}
RetWord     = u64                // bit 63 clear: value; all successful values are below
                                 // 2^63, a declared part of the ABI. bit 63 set: KErr in
                                 // bits 0..=15; bits 16..62 are zero
ReadySet    = u64                // at most a 63-bit mask over the wait set; wait sets
                                 // larger than 63 rings are rejected with KErr::Invalid

AbiData     = struct {           // at ABI_DATA_VA (00), user mapping R; kernel RW alias
                                 // of the same frames, registered in the unsafe
                                 // operation register; never executable
    clock_mono:  SeqLock<u64>,   // ns
    clock_real:  SeqLock<u64>,   // ns, step-monotonic
    tsc_hz:      SeqLock<u64>,   // calibrated at boot; invariant TSC is mandatory (01)
    cpu_online:  SeqLock<Bitmap>,
}
AbiCode     = struct {           // at ABI_CODE_VA (00), user mapping RX; covered by the
                                 // kernel image signature; never writable through any
                                 // mapping after boot
    entry_clock_read:  fn(kind: ClockKind) -> u64,
                                 // the Monotonic and Realtime selectors are served
                                 // here; ResolutionNs is served by sys_clock_ops
                                 // (R8-R3-18)
    entry_getcpu:      fn() -> CpuId,
}
```
The x86-64 kernel ABI: System V argument registers (rdi, rsi, rdx, r10, r8, r9), return in rax. Preserved across the boundary: all GPRs except rax, rcx, r11; vector state follows the declared convention's volatile rules. The kernel is compiled without a red zone. The syscall table is a static array built at compile time, mapped read-only, immutable after boot (W^X). The MsrSet values (STAR, LSTAR, SFMASK, KERNEL_GS_BASE) are declared in 05 and programmed at bring-up (R2-R3-5). Ordering claims in this document follow the 05 per-profile rule (R2-R3-12).

**Algorithm**
Entry contract (normative):
1. The `syscall` instruction transfers to the LSTAR stub. The stub performs swapgs first, loads PerCpu.cur_kstack, the current task's kernel stack top (R4-R3-7), from the GS base (the instruction itself does not switch stacks), aligns RSP to 16 bytes, publishes per-CPU current-task state, and enables interrupts at a declared instruction boundary (the sti point is after the per-CPU publication; FMASK clears IF, DF, AC, and TF on entry, so a user-set trap flag cannot raise a ring-0 #DB on the stub's first instruction — the exit contract restores R11, the user RFLAGS, so the user's TF re-arms in ring 3 and the trap is delivered there per 40's ring-3 #DB policy; R8-R3-2).
2. Bounds-check the syscall number; unknown returns KErr::Invalid with no other effect. More than six arguments: read from the saved user RSP through the fault-safe accessor, or reject with KErr::Invalid for handlers that do not declare the extension.
3. Validate user memory with the fault-safe accessors owned by 15 (copy_in and copy_out): SMAP is active, so the kernel brackets every accessor with STAC and CLAC within the bounds of the single access; no user pointer is retained past syscall return (THPCS 7.5); no validation result survives a park or an accessor call. A park can be long; the address space can change under the task through grant revocation and sibling unmap while it is parked, so all user pointers are revalidated after any park (R6-R1-2, R6-R5-1).
4. Invoke the handler. Handlers declare effects and context per THPCS 6; blocking handlers park at a cancellation safe point (20) and revalidate on wake. The sys_grant_ops handler contract: grant_create takes an address-space range in the caller's AS; the kernel (60) validates the range against the caller's region records under the AS lock, with frame collection from the present PTEs and every retain completed inside the same AS-lock section (R2-R2-3, R4-R4-3, R8-R4-2). The exit composition (R7-R2-2, R7-R5-2): the sys_process_exit handler first cancels the process's outstanding I/O through 50, revokes the grants the process created and drains its wait queues through 60, and only then calls 25's process_exit for the L1 teardown portion, so no L1 component performs an upward call. The sys_task_ops handler contract (R8-R4-3): task and process operations require a resolved Handle; cancel, kill, and param operations require the write right on the Task or Process handle, and enumeration operates with the read right on a Process handle or on the caller's own process tree; the resolution and right check happen here at the composition point before 20's cancel and set_param are invoked with the resolved task. The sys_file_ops handler contract (R8-R3-5): lookup resolves a path under a Volume handle and returns a File handle (KErr::NoEnt on a miss); stat and enumerate operate on Volume or File handles with the read right; the data-plane read, write, and fsync operations ride io_submit with the Sqe handle class widened to Volume, File, or Socket (50); file handles are KernelObj::File entries (25) and the boundary signatures are 55's. The sys_wait_ops entry mirrors 60's contract: the timeout is ns and 0 polls without parking (R8-R1-14).
5. Exit contract (R2-R3-1, R7-R3-4): the exit sequence runs with interrupts disabled from its first instruction through sysret (the exit cli point, symmetric to the entry sti point); the saved user RSP, RCX, and R11 are loaded into scratch registers before the swapgs and written to their architectural registers only after it, so no interrupt (NMI excepted, per the GS-free 05 path) is taken between the exit swapgs and sysret with GS.base holding the user value or RSP holding the user stack. Then: perform the last per-CPU access; before the exit swapgs, check the scratch copy of the user RIP for canonicality and route a failure to the task-termination path while GS.base still holds the kernel base, so the hazardous ring-0-with-user-GS state is never entered with a doomed path (R8-R3-3); swapgs, restore RCX and R11 from the scratch registers, execute sysret, re-enable interrupts in user context per the architecture. A defensive re-check after the swapgs, if kept, declares a failure branch that re-exchanges GS (swapgs) before any per-CPU access (R8-R3-3). Unwinding across the boundary is prohibited: a panic in a handler is a kernel panic (no-unwind policy).
6. The NMI window needs no tolerance mechanism: the 05 NMI path is GS-free end to end, so the interrupted GS state is preserved by construction (R3-R3-3). User-mode GS is unspecified in R1: there is no user GS API; the kernel preserves the task's user GS base in TaskCtx (05).

Entry-phase transactionality: a fault during validation returns KErr::Fault with no kernel state mutated; handlers without a non-transactional annotation must be verified transactional at entry phase before they are declared conformant (obligation form; 92 row VP-30-1).

Batch submission for I/O is a single call into 50; there is no generic multi-syscall batch.

ABI page publication: the timekeeper (40) supplies values; this component's publication routine writes each field under its seqlock: store odd, write fields, store even with release. The entry functions on the code page acquire-load the data page's sequence, read fields, re-check, retry on change or odd (R7-R3-21).

Cost: trivial non-blocking call O(1); validation O(1) per pointer with copy cost O(len). Algorithm complexity otherwise not applicable beyond these statements.

**Invariants**
1. Every user pointer is validated by a fault-safe accessor at the point of use; no user pointer is retained past syscall return (enforcement: audit, checked by the Tether source audit, THPCS 49).
2. A syscall that returns an error has mutated no state or carries a documented non-transactional annotation verified before conformance (enforcement: error; 92 row VP-30-1).
3. The syscall table and the ABI code page are never writable after boot (enforcement: panic; W^X).
4. The ABI data page is never writable from user mode and never executable in any mapping (enforcement: panic).
5. Handlers execute in task context only; none allocates in interrupt context (enforcement: audit).
6. Every syscall exits through the exit swapgs before sysret; GS.base in ring 3 never holds the kernel per-CPU base (enforcement: panic; R2-R3-1).

**Integration Points**
Depends on: 15 (accessors, copy fixups, mmap family), 20 (parks, safe points), 40 (ABI data values, getrandom), 25 (spawn family composition, exit composition, ABI page remap data from 00), 50 (io_submit, io_wait), 52 (socket ops), 55 (file ops; supplies 25's ImageSource implementation at the composition point), 60 (wait and grant ops), 05 (entry trampoline, MsrSet, fences).
Depended on by: 65 (the runtime's syscall wrappers), 70 (init: ABI page remap, entry bring-up).
Signatures at the boundary (stable, additive versioned; fifteen entries — sys_process_exit and sys_file_ops added in revision 9, R8-R4-6/R8-R5-1 and R8-R3-5):
```text
sys_process_spawn, sys_process_exit, sys_handle_ops, sys_file_ops, sys_map,
sys_unmap, sys_mprotect, sys_io_submit, sys_io_wait, sys_socket_ops,
sys_wait_ops, sys_clock_ops, sys_getrandom, sys_task_ops, sys_grant_ops
```

**Known Limitations**
The ABI pages provide the clock fast paths (the selector serves both published clocks) and getcpu only. The error encoding reserves bits 16..62 as zero; a future subcode space requires an ABI version bump. Blocking handlers revalidate after every park; this cost is accepted for revocation safety. The over-six-argument extension is opt-in per handler and rejects by default.
