# Boot Chain

**Abstract**
This component owns the transition from platform firmware to a running kernel with all CPUs online and the first user process spawned, and the installation procedure. Inputs are the UEFI environment, the ACPI tables, and the kernel image. Outputs are an initialized kernel, a populated frame allocator, the init process, and a boot record.

**Formal Definitions**
```text
BootPhase   = enum { Firmware, Ksboot, Early, KernelInit, Spawn }  // monotonic

BootRecord  = struct {
    t_firmware: u64, t_kmain: u64, t_smp: u64, t_init: u64,   // ms timestamps
    hw:         BootHw,           // memory map digest, CPUID summary, ACPI table digests
}

KsbootConfig = struct {           // discovery breaks the circle (R8-R4-9): the UEFI
                                  // boot entry created at install identifies the device
                                  // ksboot was loaded from (the loaded-image handle);
                                  // ksboot reads the config from the KS-FS volume on
                                  // that device at the fixed path /ks/boot.cfg (recorded
                                  // in the install procedure), and root_volume below is
                                  // a cross-check — boot refuses with a declared
                                  // message on mismatch, never the discovery mechanism;
                                  // every field validated:
    kernel_path:  Path,           // non-empty, at most 256 bytes, no traversal
    root_volume:  PciAddr,        // declared NVMe controller
    housekeeping: Bitmap,        // non-empty, default CPU 0
    init_quota:   u64,            // range 256..=1 MiB frames (25)
}
```
KIF is the kernel variant of KEF (00, 25): the same container grammar, the kernel section set, position-independent with a loader-applied bias, no relocation table.

Handoff = struct {                  // ksboot is the writer; the kernel is the
    mem_map:  MemMap,              // validating consumer (R4-R2-10, R4-R4-8);
    acpi:     AcpiTables,          // digests recorded in BootRecord.hw
    fb:       Option<Framebuffer>, // address, geometry, format of the GOP mode
    cfg:      BootCfg,             // kernel path, root controller, housekeeping,
                                  // init quota
}

Trust chain (one root of truth): ksboot embeds the Keystone root public key at ksboot build time. Enrollment strategy: the shim model; ksboot is signed by a standard UEFI certificate authority, the Keystone root is embedded in ksboot, and the UEFI CA dependency is recorded in the 92 supply-chain register (R2-R4-4). The chain is: UEFI Secure Boot verifies ksboot; ksboot verifies the kernel (KIF) and init (KEF) against the embedded root and delegated keys scoped by usage (80 holds the trust store semantics). Delegated key entries carry expiry semantics and a compiled-in revocation list updated on rebuild (80).

**Algorithm**
Installation procedure (R1-R5-17):
1. Boot the ksboot install media (the same signed ksboot image).
2. Select the target NVMe controller; create a whole-device KS-FS volume (no GUID partition table in R1; it is deferred to R2 with removable media, recorded in 01).
3. Write the kernel image (KIF) and init (KEF); write the boot config.
4. Enroll keys per the shim model: the platform db keeps the UEFI CA that signs ksboot; the Keystone root never enters the platform store.
5. The initial volume creation tool is the ksboot install command; a volume with no KS-FS magic is treated as uninitialized and the install refuses to continue destructively without confirmation on the console.

Boot:
1. Firmware hands control to ksboot (UEFI boot entry). ksboot verifies the KIF kernel signature chain against the embedded root, reads and validates the boot config from the declared root volume, and locates the controller.
2. ksboot performs its own CPUID RDRAND check (leaf 1 ECX bit 30) before the first RDRAND and halts with the declared refusal message if absent (R3-R3-9); it draws its randomness from RDRAND (mixed with boot-clock jitter), randomizes the kernel base inside the KASLR window declared in 15 (below the direct map), builds the initial PML4 with the higher-half kernel mapping at the randomized base, the direct map over the firmware-reported RAM, and a low identity window covering the trampoline page at 0x8000 and the ksboot handoff stub, then exits boot services with the firmware memory map. ksboot records the graphics output protocol mode (address, geometry, format) in the Handoff before ExitBootServices (R2-R5-9).
3. Firmware-era DMA quiescence (R2-R4-3): before or immediately after ExitBootServices, ksboot stops firmware storage access (controller disable or the firmware driver stop protocol); only then are the affected regions admitted at the handoff. Boot-region retention: boot services code, boot services data, and loader data are marked Boot until the owning device is reset and its DmaDomain attached (10's retention table), then released. The Handoff framebuffer range is marked Boot and never released: it is not RAM-managed and there is no owning device to reset (R4-R2-7).
   At the end of this step ksboot jumps to kmain at the higher-half entry with the Handoff; the CR3 handoff is this jump (R3-R3-11).
4. Early phase, with the mandatory hardware check as an explicit first step (the full 01 mandatory feature table; R4-R5-6; each failure halts with the declared refusal message):
   a. Parse the UEFI memory map; build the boot allocator over free conventional regions; parse ACPI (MADT, SRAT, FADT, DMAR, HPET); detect topology and NUMA domains; bring up the LAPIC in x2APIC mode (MSR access).
   b. SMP bring-up: broadcast INIT, wait 10 ms, SIPI to the declared trampoline vector, wait 200 us, second SIPI. The trampoline is two-stage (R7-R3-11): the 16-bit stub at physical 0x8000 (SIPI vector 0x08) loads a bootstrap GDT carried on the trampoline page (physical, below 1 MiB), sets CR3 to the kernel PML4 built by ksboot, programs the long-mode entry set (EFER.LME, CR4.PAE, CR0.PG) from the real-mode bootstrap environment (the ownership split of R8-R3-7: the stub owns this subset; 05's remaining AP-side set is ap_entry's), enables long mode, and jumps to the higher-half ap_entry; ap_entry then reads its CPU id from the x2APIC ID MSR, loads the per-CPU GDTR, and performs ltr on the per-CPU TSS (both descriptor loads recorded under 80 register row 26; the stub cannot address the higher-half per-CPU structures, and ltr is not a real-mode operation). The low identity window installed by ksboot covers the trampoline page and the handoff stub during this step. An AP that does not signal online within 1 s is declared failed per the MADT lapic list; invariant 4 allows the boot to continue with the declared-failure path (the online set at boot is final; no hotplug).
   c. At the end of the Early phase, after SMP bring-up completes, the low identity window is removed with an ipi_shootdown before Spawn (R2-R3-2). The window is mapped global (PTE.G = 1, the natural kernel-half choice), so its removal uses the all-context-including-globals invalidation (INVPCID type 3) recorded in 05's ipi_shootdown and 80 register row 4 — per-PCID or single-context invalidation would leave stale global translations on every CPU (R8-R3-9). The kernel runs on the ksboot-built PML4 from the first instruction; the direct map is present from kmain and never extended (15).
5. KernelInit: hand the memory map to 10 (spans split into 4 MiB-aligned cores plus edge pools; FrameMeta initialized per the 10 retention table; the KernelReserve pool of 512 frames is carved here and recorded at the handoff step, 10; R8-R2-8), retire the boot allocator (terminal state; later use panics), initialize components in the dependency order derived from the component graph (00), collapsing the permitted-cycle groups: 05, 10, the {20, 40} group, the {15, 55, 50, 60} service group, 25, 52, 30, then 65 (R3-R1-3, R2-R5-1, R5-R5-1, R6-R1-3, R7-R5-1). With the 50-to-25 and 55-to-25 edges removed by composition (both resolve at the 30 composition point, 00), the stated order is a topological order of the declared call-edge graph: every Depends-on edge of every component points at a component initialized earlier or inside the same permitted-cycle group. The derivation is a documentation-pipeline rule: the pipeline derives the order from the Integration Points lists and fails on any back edge, as it does for the mirror and layer checks (00; R7-R3-7, R7-R4-11). Attach every device DmaDomain before enabling its controller (50; no identity window), and record the layout applied by ksboot.
6. Spawn: mount the root volume, verify the init image, spawn PID 1 with the declared grant set and the boot-config init quota.

Boot measurement: the objective is 400 ms from kmain to init spawn on the declared target (row PC-70-1, own objective, device-relative baseline, 90). Bring-up is O(n) over components, O(1) space beyond fixed structures.

**Invariants**
1. Boot phases are monotonic; no phase code runs after its successor begins (enforcement: panic).
2. No component is called before its entry in the init order table; violations panic (enforcement: panic).
3. The boot allocator is unreachable after KernelInit completes (enforcement: panic).
4. Every CPU is online or declared failed before Spawn; the online set is quiescent (enforcement: audit; the 1 s timeout is the bound).
5. ksboot, the kernel, and init are all signature-verified before transfer of control; a failure at any step halts with a declared message (enforcement: panic).
6. Every boot config field is validated against its declared domain before use (enforcement: error; the field rules above are the check).
7. Firmware storage access is stopped before the affected regions are admitted at the handoff (enforcement: audit; the quiescence step is the check, R2-R4-3).

**Integration Points**
Depends on: 01 (mandatory features, policy references), 05 (per-CPU and IST setup), 10 (handoff), 15 (initial PML4, direct map, KASLR window), 20, 25, 40, 50, 52, 55, 60, 30 (init order), 65 (log publication), 80 (trust store semantics, references only).
Depended on by: none (entry; every component consumes its Handoff data, handoff-data class, 00).
Signatures at the boundary:
```text
fn kmain(handoff: &Handoff) -> Result<(), KErr>
fn ap_entry(cpu: CpuId) -> Result<(), KErr>
```

**Known Limitations**
No CPU or memory hotplug. The online set at boot is final, with one sanctioned exception: the watchdog stall path in 40 may remove a failed CPU post-boot (R6-R3-2). No suspend, resume, or hibernate in R1. The boot order table is fixed at compile time. If the declared root controller is absent, boot fails with a declared message; the install procedure (above) is the only supported path onto a machine. Recovery boot entries and fallback selection are deferred to R2 (01).
