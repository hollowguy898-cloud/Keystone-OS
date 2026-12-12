# Scope, Targets, and Coverage

**Abstract**
This document owns the hardware target matrix, the mandatory hardware feature table, the release milestones, the release evidence mapping, and the product inventory coverage table for all milestones. It consumes the product inventory and produces the scope declarations used by every component document and by release qualification.

**Formal Definitions**
```text
Milestone = enum { R1, R2, R3 }

TargetMatrix row (THPCS Appendix K format; Unknown stays Unknown, never guessed):

| Target | CPU | Microarch | ABI | ISA baseline | Extensions | Memory | Status |
|---|---|---|---|---|---|---|---|
| KS-A | Unknown | Unknown | SysV-like, Tether | x86-64-v3 | PCID, INVPCID, XSAVE/XSAVEOPT, TSC-deadline, RDTSCP (mandatory above v3) | DDR, 2 GiB floor | Pending |
| KS-B | Unknown | Unknown | AAPCS64, Tether | AArch64 v8.4 | LSE, SVE (runtime dispatch) | DDR, 2 GiB floor | Deferred |

The floor is x86-64-v3 (which contains the v2 subset, including SSE4.2 for crc32c) plus INVPCID, PCID, x2APIC, invariant TSC, XSAVE and XSAVEOPT, TSC-deadline timer mode, and RDTSCP (R2-R3-8, R4-R5-6).

Mandatory hardware feature table (boot refuses with a declared message on any absent row; the check is an explicit step in 70's Early phase). The tables in this document are annexes to the sections that use them (R2-R5-10):

| Feature | Check | Refusal message |
|---|---|---|
| x86-64-v3 baseline | leaf 7 EBX bits 3 (BMI1), 5 (AVX2), 8 (BMI2); leaf 1 ECX bits 0 (SSE3), 9 (SSSE3), 12 (FMA), 13 (CMPXCHG16B), 19 (SSE4.1), 20 (SSE4.2), 22 (MOVBE), 23 (POPCNT), 29 (F16C); leaf 0x80000001 ECX bits 0 (LAHF/SAHF), 5 (LZCNT) | "cpu: x86-64-v3 required" |
| XSAVE, XSAVEOPT, AVX | leaf 1 ECX bit 26 (XSAVE), bit 28 (AVX; implied by AVX2, FMA, and F16C per the SDM dependency rules, listed explicitly, R4-R3-6); leaf 0xD sub-leaf 1 EAX bit 0 (XSAVEOPT; R4-R5-1) | "cpu: XSAVE/XSAVEOPT required" |
| TSC-deadline timer mode | leaf 1 ECX bit 24; MSR 0x6E0 programmed at bring-up | "timer: TSC-deadline required" |
| RDTSCP | leaf 0x80000001 EDX bit 27; IA32_TSC_AUX programmed to CpuId at bring-up | "cpu: RDTSCP required" |
| SMEP, SMAP | CR4 bits | "cpu: SMEP/SMAP required" |
| invariant, nonstop TSC | CPUID 80000007 EDX | "cpu: invariant TSC required" |
| x2APIC | CPUID 1 ECX bit 21 | "cpu: x2APIC required" |
| PCID | CPUID 1 ECX bit 17 | "cpu: PCID required" |
| INVPCID | CPUID 7 EBX bit 10 | "cpu: INVPCID required" |
| RDRAND | CPUID 1 ECX bit 30, startup and continuous health tests | "rng: RDRAND required" |
| VT-d IOMMU | ACPI DMAR table | "iommu: VT-d required" |
| MSI-X on PCIe devices | device capability | declared per device class |
| checksum offload on supported NICs | device capability | declared per NIC list |

Release evidence mapping (THPCS 48.1). R1 is an engineering milestone, not a shipped release; qualification gates below are exercised against the R1 milestone:

| 48.1 evidence class | Producing artifact |
|---|---|
| Source and dependency revisions | 92 TTH dependency register and the 92 supply-chain register |
| Build configuration manifests | 91 build matrix |
| Test results | 91 conformance suites |
| Static analysis and TAIE | 92 verification plan |
| Proof artifacts | 92 verification plan |
| Security review status | 80 register tables |
| Performance qualification | 90 register |
| Determinism and WCET records | 90 rows PC-40-1, PC-40-2 |
| Known limitations and exceptions | 80 exception records |
| Artifact integrity and rollback | deferred to R2 (recorded below) |

**Algorithm**
Coverage audit procedure: for each of the 41 inventory sections, the table below records one disposition: designed (owning document), deferred to Rn (with a recorded reason), or non-goal (with a recorded reason). The audit is O(n) over the sections, O(1) space. A section may not be silently absent; a missing row fails the documentation pipeline (enforcement: panic).

**Invariants**
1. Every inventory section has a disposition row (enforcement: panic in the documentation pipeline).
2. A milestone claim traces to a designed mechanism or is not made (enforcement: audit).
3. Hardware requirements are declared in exactly one place, this document, and component documents reference them (enforcement: audit).

**Integration Points**
Depends on: `OS requirements.md` (inventory), `doc standards.md`, THPCS 48.1, `00-architecture.md`.
Depended on by: all component documents (hardware references), 70 (mandatory feature checks), 90 (targets), the release qualification gate.
Signatures at the boundary: none (policy document).

Product inventory coverage (all 41 sections):

| Section | Area | Disposition |
|---|---|---|
| 1 | Platform | Designed subset: one architecture, UEFI 2.5+, ACPI 6.x; editions: single configuration; ARM deferred (KS-B) |
| 2 | Firmware, boot, recovery | 2.1 designed (70, 80 shim enrollment); 2.2 designed except fallback selection (deferred to R2 with recovery); 2.3 service startup designed, login screen and profile loading deferred with accounts to R2 (row 19) |
| 3 | Kernel | Designed (05, 10, 15, 20, 25, 30, 40) |
| 4 | Memory | Designed subset: no swap, no compaction; working set by quotas (15) |
| 5 | Security | Designed subset: capability handles, signing, entropy, hardening, IOMMU (80); identity, ACLs, DAC, measured boot, encryption at rest, firewall, certificate store deferred to R2/R3 (recorded); R1 is single-operator, multi-process |
| 6 | I/O subsystem | Designed subset: PCIe NVMe, MSI-X, async rings (50) |
| 7 | Drivers | Designed subset: NVMe, wired Ethernet class, PS/2 keyboard via IOAPIC platform path; USB deferred to R2; DDK deferred (in-tree drivers in R1) |
| 8 | Storage | Designed: NVMe, whole-device KS-FS volumes; the GUID partition table is deferred to R2 with removable media; SMART deferred to R2 |
| 9 | Filesystem | Designed: KS-FS (55) |
| 10 | Networking | Designed subset: wired Ethernet, IPv4/IPv6, TCP/UDP, loopback (52); firewall deferred to R2; WiFi deferred to R3 |
| 11 | Graphics | Deferred to R3 |
| 12 | Input | PS/2 keyboard designed R1 (IOAPIC platform path); pointer, touch deferred to R3 |
| 13 | Audio | Deferred to R3 |
| 14 | Power | Deferred to R2 (no suspend in R1) |
| 15 | IPC | Designed (60 primitives — waits, events, grants; the pipe protocol is 65's runtime library, R8-R4-7) |
| 16 | Executable loading | Designed (25, KEF); the stable-syscall-ABI items of 16.2 are designed in 30 (additive versioning); C runtime non-goal R1, recorded |
| 17 | Core libraries | Tether runtime and syscall wrappers designed in 65; C stdlib non-goal R1 (recorded) |
| 18 | Services | 18.1 designed (65); 18.2 subset designed (log, console, network time); remainder deferred to R2 (recorded) |
| 19 | Accounts | Single-operator R1; accounts deferred to R2 (recorded) |
| 20 | Shell | Text console shell designed (65) |
| 21 | File experience | Shell builtins (65): list, cat, stat; search deferred |
| 22 | Printing | Non-goal R1 |
| 23 | Packaging | Signed image model (25); installation is the documented ksboot install procedure (70); package manager deferred to R2 |
| 24 | Utilities | Terminal, shell, and the listed builtins designed (65); remainder of 24.1 deferred with the desktop to R3 (recorded) |
| 25 | Configuration | Boot config files (70); policy engine deferred to R2 |
| 26 | Virtualization | Non-goal R1 |
| 27 | Remote access | Non-goal R1 |
| 28 | Enterprise | Non-goal R1 |
| 29 | Accessibility | Deferred to R3 |
| 30 | Internationalization | Console renders ASCII in R1; KS-FS names are byte strings; full Unicode deferred to R3 (recorded) |
| 31 | Diagnostics | Structured log and boot record designed (65); crash dumps, kernel tracing, and profiling APIs deferred to R2 (recorded) |
| 32 | Backup | Deferred to R2 (with recovery) |
| 33 | Updates | Deferred to R2; R1 is an engineering milestone; security-fix delivery is a R2 gate before any deployment (recorded) |
| 34 | SDK | Deferred to R2; R1 development is in-tree |
| 35 | Testing | Designed (91) |
| 36 | Build infrastructure | Designed policy (91 build matrix, THPCS 46); CI farm deferred to implementation |
| 37 | Documentation | Maintained in doc/ under the doc standards; user guide deferred to R2 |
| 38 | Legal | Apache 2.0 (LICENSE); notices maintained in README |
| 39 | Essential mapping | Reflected by this table |
| 40 | Build order | Reflected by milestone order |
| 41 | Solo guidance | Reflected: narrow hardware list, text console first, in-tree drivers |

**Known Limitations**
The target matrix CPU and microarchitecture columns are Unknown until reference hardware is procured; every timing figure that depends on them is an objective, not a measurement, and is marked Unknown per THPCS 51. Artifact integrity signing and rollback (48.1 last row) are deferred to R2; this is recorded, so R1 must not be deployed. Vulnerability response (47.5) is deferred with the update channel to R2 and is a gate before any deployment.
