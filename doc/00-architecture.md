# Keystone System Architecture

**Abstract**
This document defines the component decomposition of the Keystone operating system, the layering rules between components, the shared identifier and boundary types used by all component documents, and the component map. Scope, hardware targets, milestones, and product coverage live in `01-scope.md`. This is the entry point to the component documents in `doc/`.

**Formal Definitions**
The system layering is a strict order over components:

```text
L0 arch        : arch primitives (05): per-CPU areas, atomics and barriers, IPI,
                 TLB operations, address-space switch, context-switch core,
                 entry trampolines
L1 kernel core : frame allocator (10), virtual memory (15), scheduler (20),
                 process (25), interrupt, time, and entropy (40)
L2 io and abi  : syscall ABI (30), io completion (50), network (52),
                 filesystem (55), ipc (60)
L3 user        : init, console, shell, service manager, runtime, structured log (65)
cross-cutting  : scope (01), boot (70), security policy (80), and the registers:
                 performance (90), test (91), verification (92), review (95)
```

The L0 primitives are the signatures 05 actually declares; L1 and L2 documents reference them by name only: `tlb_invalidate_local`, `as_switch`, `fence_release`, `fence_acquire`, `ipi_resched`, `ipi_shootdown`, `context_switch_core`, `percpu`, `timer_reprogram`, `pio`. The syscall and interrupt trampolines are defined normatively in 30 and 40; 05 owns the per-CPU state, the descriptor tables, the MSRs, and the IST assignments. Ordering claims in L1 and L2 documents name their target profile and follow the 05 per-profile rule; the documentation pipeline checks the profile tag on every ordering claim (R2-R3-12).

Edge classes (R2-R5-1):
1. Call edges: a component document may call components in lower layers or laterally in the same layer, never upward and never into cross-cutting documents (policy is referenced, not called). Cross-cutting documents may call components.
2. Permitted-cycle register (THPCS 2.3; each entry names the interface each side owns and a one-line justification):
   - 20 and 40: 40 owns the WorkBucket and registers its drain entry point; 20 owns the kworker executor and calls the drain. Interrupt deferral requires both a producer-owned queue and a scheduler-owned execution entity.
   - 15, 55, 50, and 60 as the file-backed and shared-memory service group: 55 owns the page-cache fill interface called by the 15 File fault path; 50 owns the device I/O the fills ride on; 60 owns the grant objects read by the 15 Shared fault path; 15 owns the mapping interface called by 55 and 60. File-backed memory and shared memory require a cache owner, an I/O owner, an authority owner, and a mapping owner; the four form one service group and one init-order group.
3. Handoff-data class: components consume 70's Handoff structures (memory map, ACPI data, framebuffer record, boot config) during 70's init sequence; this is data consumption, not a component call into 70, so no component lists 70 as a call dependency. Handle resolution and rights checks happen at the 30 composition point: 30 resolves handles through 25 and passes rights-checked parameters into 50 and 60, so no component calls upward.

Shared identifier and boundary types (single owner per type; all other documents reference, never redefine):

```text
CpuId    = u8     // 0..63, R1 maximum 64 CPUs (owner: this document)
Bitmap   = u64    // bit per CPU, 0..63 (owner: 05; AtomicBitmap in 15 is the
                  // atomically updated form; R5-R3-3)
FrameId  = u64    // physical frame number (owner: this document)
TaskId   = u64    // monotonic, never reused within a boot (owner: this document)
ProcessId = u64   // monotonic, never reused within a boot (owner: 25; R7-R5-9)
Handle   = u64    // bits 0..15 index (0..4095), bits 16..63 gen (u48, monotonic
                   // per slot from 1, slot retired at gen 2^31). Index below 4096
                   // and retirement at 2^31 keep bit 63 clear, so a handle is always
                   // a valid RetWord value (R2-R3-13) (owner: 25)
PciAddr  = u16    // (bus:8, device:5, function:3) (owner: this document)
VRange   = struct { base: VAddr, pages: u64 }     // page-aligned (owner: 15)
UserPtr  = usize                                  // validated user-half pointer (owner: 15; R8-R5-4)
PinSet   = struct { frames: [FrameId; 32], pages: u64 }  // pinned-frame set (owner: 15; R8-R5-4)
TimerId  = u64    // monotonic (owner: 40)
BatchDesc // (owner: 05; the structural declaration lives in 05's Formal Definitions; listed here as a reference only, R7-R5-10)
FileId   = u64    // KS-FS inode id (owner: 55)
GrantId  = u64    // monotonic (owner: 60)
EventId  = u64    // monotonic (owner: 60)
RingId   = u64    // monotonic (owner: 50)
SockId   = u64    // monotonic (owner: 52)
VolId    = u64    // monotonic (owner: 55)
HandoffId = u64   // monotonic per boot, indexing Handoff records consumed at
                  // spawn and init (owner: 70; the Handoff struct is defined there)
TaskConfig / TaskParam / WakeFlags  // (owner: 20)
KErr     = enum { Fault, Invalid, Busy, NoMem, NoEnt, Perm, TimeOut, Again } // the complete R1 member set, frozen; additive changes require an ABI-version bump (30; R7-R3-15)
ABI_DATA_VA  = 0x0000_5000_0000_0000   // fixed vaddr, user R, kernel RW alias (owner: here)
ABI_CODE_VA  = 0x0000_5000_0000_1000   // fixed vaddr, user RX (owner: here)
```

KEF is the signed executable container format defined in 25. KIF is the kernel variant of KEF: the same container grammar with the kernel section set; both are defined by the format table in 25. ksboot is the signed UEFI application defined in 70.

Signatures at the boundary: none (policy document).

**Algorithm**
System bring-up order is defined in 70 and derived from the component dependency graph; it is sequential over the component set, O(n) in the number of components, O(1) space beyond the fixed per-component structures. Dispatch flows: synchronous syscall entry (30) validates, calls an L2 handler, and returns; device completion interrupt (40) posts deferred work, the per-CPU worker task (20) processes it and publishes completions (50), then wakes waiters (60).

**Invariants**
1. Call edges point strictly downward or laterally within a layer, never upward and never from a component into a cross-cutting document; the permitted-cycle register is the only sanctioned mutual-service set, and the layer check consults it (enforcement: panic; the build-time layer check rejects an illegal edge). References for policy or handoff data are not call edges; the mirror rule applies to call edges.
2. Every component document follows the seven-section structure of the documentation standard. Enforcement: panic (the documentation pipeline fails the build on a missing or out-of-order section).
3. Every performance-critical component has a row in the register (90) before implementation, or is listed in a measured-components field of the rows that measure it. The criticality criterion: a component is performance-critical when it sits on the path of any registered latency or throughput objective; applied by 90 at contract-add time. Enforcement: error (the release gate refuses to fund implementation of a component without its rows or attribution).
4. Every resource has one owner, a defined lifetime, and a defined reclamation condition (THPCS 4.1). Enforcement: audit (recorded per component in its Invariants with its own class).
5. No mapping is simultaneously writable and executable (THPCS 11.2), checked at every mapping path: mmap, mprotect, image load, grant_map. Enforcement: error (KErr::Perm) at each path.
6. No performance number appears in any document as an achieved result; achieved results exist only as register rows with measurement records (90). Enforcement: audit (the claims check in the documentation pipeline flags violations).

**Integration Points**
Depends on: THPCS-STD-001, CEP-SMT-01, the documentation standard, the product inventory, `01-scope.md` (targets, milestones, coverage).
Depended on by: every component document in `doc/`; the layer check and the init-order derivation in 70; the registers 90, 91, 92.

Component map with layers is the layering table above; the per-document integration lists are mirrored in each document's Integration Points section and must agree pairwise. The mirror rule is checked by the documentation pipeline: every declared edge appears in both documents. Enforcement: panic (build fails on an asymmetric edge).

**Known Limitations**
R1 supports exactly one architecture (x86-64); the AArch64 profile (KS-B) is deferred per 01 and THPCS 21.2 applies when it is started. This document defines types and layering only; all numeric policy (targets, budgets, quotas, thresholds) lives in the owning documents as design parameters or in 90 as contract rows, per the boundary rule in 90.
