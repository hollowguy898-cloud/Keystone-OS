# Virtual Memory Manager

**Abstract**
The virtual memory manager owns address spaces, page tables, region records, copy-on-write, demand paging, huge pages, the direct map, and the page cache mapping interface. Inputs are mapping and unmapping requests from the syscall layer and page faults from the CPU. Outputs are modified address spaces, resolved faults, and completed unmaps with finished TLB invalidation.

**Formal Definitions**
```text
VAddr       = usize               // canonical 48-bit; kernel higher half at 0xFFFF_8000_0000_0000
Perm        = struct { r: bool, w: bool, x: bool }  // w and x are never both true
RegionKind  = enum {
    Anon,                              // read and write at most
    File(FileId, off: u64, private: bool),  // private: COW on write; shared requires the
                                            // write right on the file handle (55)
    Shared(GrantId),                   // grant perm, r and w only in R1 (60)
    Device(HandoffId),             // driver- or firmware-declared device region, keyed
                                  // by a Handoff id (the framebuffer is the one R1
                                  // instance): RW, NX, write-combining, user-mappable at
                                  // spawn, registered in the unsafe operation register
                                  // (R3-R2-6, R3-R3-4)
    Kernel,
}
Region      = struct {
    vaddr:   VAddr,               // page-aligned start
    pages:   u64,                 // length in 4 KiB pages, > 0
    perm:    Perm,                // effective perm
    max_perm: Perm,               // ceiling recorded at map time; mmap and mprotect
                                  // intersect perm with max_perm and reject wider
                                  // requests with KErr::Perm
    kind:    RegionKind,
    huge:    bool,                // 2 MiB alignment required when true
    head:    Option<FrameId>,     // for a split huge mapping: the owning head frame
                                  // (10's sub-frame rule)
    image:   Option<ImageId>,     // set when the region backs a verified image section;
                                  // only such regions may ever hold x
}
AddressSpace = struct {
    lock:     RawSpin,            // THPCS 16.5 field set (R2-R2-12, R8-R1-9): protects the
                                  // region records, root, cpus, and flush_pending;
                                  // permitted contexts: task, bounded sections;
                                  // reentrancy: none (any hold raises preempt_count);
                                  // fairness: none; never blocks; never held across
                                  // I/O — the fault path holds it for the lookup and
                                  // the install recheck only
    root:    FrameId,             // PML4 frame
    regions: IntervalTree<Region>,  // augmented balanced tree, O(log n) ops
    cpus:    AtomicBitmap,        // superset of CPUs holding this AS in a TLB; updated
                                 // under the AS lock inside the switch (05)
    pcid:    u16,                 // 12-bit architectural width; PCID 0 is reserved for
                                 // the boot/kernel context and never allocated, so
                                 // allocation draws PCIDs 1..=4095 only; freed at
                                 // teardown only after an ipi_shootdown flush
                                 // of this PCID on every AS.cpus CPU; on exhaustion the
                                 // least-recently-used PCID is stolen after performing
                                 // the same flush on every CPU in the victim's AS.cpus;
                                 // the victim is set PCID-less (sentinel) and marked
                                 // flush_pending, and allocates a fresh PCID at its next
                                 // switch; the live-address-space limit is 4095 and
                                 // as_create beyond it returns KErr::Busy (R3-R1-8;
                                 // PCID 0 reserved, R8-R3-8)
    flush_pending: AtomicBool,   // set by initiators under the AS lock; checked under
                                 // the AS lock inside the switch (05)
}
VRange      = struct {           // page-aligned range; the owning declaration for 00's
    base:    VAddr,              // shared-type entry (R7-R2-11, R7-R5-9)
    pages:   u64,
}

UserPtr     = usize              // a validated user-half pointer (below the kernel
                                  // boundary, canonical), owned here; alignment and
                                  // origin constraints are per call site; the lifetime
                                  // rule is 30's: no user pointer is retained past
                                  // syscall return (R8-R5-4)
PinSet      = struct {           // the per-request pinned-frame set, owned here;
    frames:  [FrameId; 32],      // returned by pin, consumed by unpin (R8-R5-4)
    pages:   u64,
}
```
The direct map: `[0xFFFF_9000_0000_0000, +MAX_PHYS)` mapped RW, NX, kernel-only, present in every PML4. ksboot constructs it in the initial PML4 over the firmware-reported RAM (70); this document owns its maintenance; it is present from kmain and never extended. MAX_PHYS comes from the parsed memory map. The KASLR kernel base window is `[0xFFFF_8800_0000_0000, 0xFFFF_9000_0000_0000)`, strictly below the direct map; ksboot draws the bias inside it (70) (R2-R2-9). The direct map is registered in the unsafe operation register (80, row U2): no user PTE ever points into it; fills and copies go through it (R7-R4-16).

Ordering claims in this document follow the 05 per-profile rule (R2-R3-12): on KS-A a release store suffices at each publication named below; on KS-B pair it with an acquire load per 05.

**Algorithm**
Page fault path (task context, per-CPU):
1. Under the AS lock, look up the region in the interval tree. No region, or access above perm: return KErr::Fault; the handler terminates the task (termination only in R1; there is no registered fault-event mechanism, a recorded limitation).
2. Classify and resolve (the AS lock is released after the step-1 lookup and retaken at the step-4 recheck; no lock class is held across the resolution, and any device I/O of a File fill therefore runs lock-free per THPCS 17.2; R8-R2-6):
   - Anon (huge): allocate order 9 from 10, fill the full 2 MiB through the direct map, install the 2 MiB PTE.
   - Anon (4 KiB): allocate order 0, fill the full 4 KiB through the direct map.
   - File private: resolve through the page cache (55), retain one refc for the mapping, map read-only; a write fault takes the COW path.
   - File shared: resolve through the page cache; install the PTE read-only at first fault; a write fault marks the page cache frame dirty (55) and re-installs the PTE writable (one fault per page, no dirty-bit harvest; R2-R2-7).
   - Shared: under the grant lock, validate grant liveness; a dead grant fails the fault with KErr::Fault (R5-R1-1, R5-R4-1). If live, the mapping retains one reference per page (the grant holds the creation references separately); the grant lock is released after the retain and before the step 4 AS-lock section, and a revoke racing the window is caught by the step 4 revalidation (R6-R4-6); map with the grant perm.
   - Device: no fault path exists; the PTEs are installed eagerly at map time with the declared memory type, so a non-present Device PTE is a kernel panic (R7-R2-6).
3. COW on a write fault: route by region kind, never by a numeric refc trigger (R3-R2-5). A write fault on a File private region takes the COW path, which first checks whether the present read-only PTE maps a frame the mapping privately owns (the private bit, set in the PTE at COW install): if so, the path re-installs the PTE writable in place under the step-4 rule, with no copy and no reference change, so repeated mprotect w-to-r-to-w cycles cost nothing after the first copy (R7-R2-7). Otherwise: split the range to 4 KiB first when the region is huge; retain the source, copy the full page through the direct map, and install the private copy with the private bit set; release the AS lock; then drop the mapping's source reference under the no-lock-above-domain rule, the same rule as the abort and loser paths (R6-R2-7, R7-R2-14). A write fault on a File shared region marks the page cache frame dirty and re-installs the PTE writable. A write fault on a Shared region is a permission violation (the grant perm already excludes w where not granted) and returns KErr::Fault.
4. Install and revalidate (R2-R2-2, R4-R2-6): under the AS lock, re-lookup the region covering the faulting vaddr; the region found must be the same region record as at step 1 (identity check; a different region covering the vaddr aborts and the instruction retries). If absent, changed, or no longer permitting the access, abort: release the AS lock, then free the allocated or copied frame and drop the transient retain with no lock held above the domain lock (R6-R2-7); return KErr::Fault. Otherwise install the PTE by a compare-and-swap from the non-present encoding; a concurrent resolver that loses the CAS releases the AS lock, then frees its own frame without dropping the shared reference, and retries the instruction. The winning CAS is the linearization point and the THPCS 16.4 publication point. This path handles ring-3 faults only (R4-R3-1): ring-0 faults inside a registered accessor fixup region returns through the fixup to the accessor's error path (KErr::Fault); ring-0 faults elsewhere are a kernel panic. This component owns the fault-safe accessors (R6-R1-2, R6-R5-1):
```text
fn copy_in<T>(src: UserPtr, len: usize, dst: &mut T) -> Result<(), KErr>
fn copy_out<T>(src: &T, len: usize, dst: UserPtr) -> Result<(), KErr>
```
All user-memory copies in the system (25, 30, 50, 52, 55, 60) route through these accessors (R7-R5-8); only accessor-bracketed copies are covered by the FixupTbl (kernel text ranges with recovery points, consulted by the #PF entry before routing; R5-R3-4), which is installed at init and registered in the 80 unsafe operation register as U4.

`unmap(range)` and `mprotect(range, perm)`:
1. Under the AS lock: remove or modify region records; perm is intersected with max_perm; a wider request returns KErr::Perm; x may be set only on regions carrying an image record; anonymous regions never gain x; grants are r and w only. Unmap of a Shared region collects the originating grant identifiers under the AS lock and removes them from the grant mappings lists after dropping the AS lock (60; R4-R1-2); a partial unmap splits the recorded entry and records the remnant as its own entry so revoke never unmaps stale or over-wide ranges (R3-R2-4, R4-R2-3).
2. Unmap clears the PTEs with release stores and drops the frame references after the last acknowledgement (huge mappings drop via the head frame, 10's sub-frame rule; Shared mappings drop their own per-page references, so frames free when both the creation and the mapping references drain, R5-R4-1). mprotect is kind-aware and symmetric (R5-R2-1, R6-R2-2): narrowing may clear the w bit in place for every kind (the PTE stays present, so no fault window opens); widening may set w in place only for Anon and Shared regions. For File regions widening updates the region record's perm only and leaves the PTE read-only, so the write fault performs the COW copy (private) or the dirty marking and re-install (shared). For Device regions mprotect may clear and set w in place (no COW or dirty semantics exist for MMIO; the shootdown protocol applies as for every kind; R7-R2-6). The write fault's present-read-only to writable transition is an in-place bit update, the same install rule as the non-present CAS. For both operations, build one BatchDesc for the range (full_as when the range exceeds 64 pages); set flush_pending under the AS lock; drop the AS lock.
3. A self-targeted batch is applied synchronously on the initiator (05); send ipi_shootdown to the remaining AS.cpus CPUs; the initiator waits with interrupts enabled, holding no lock other than the target batch locks (05, R8-R3-12), bounded by the target's interrupt-disabled stretch (MAX_IRQOFF, 40) plus IPI delivery latency (R8-R3-11); the full-flush fallback is defined: the initiator sends an all-context flush IPI to every non-acknowledging target and returns only after every target's acknowledgement (R8-R3-11).
4. The initiator re-reads AS.cpus after sending; CPUs that appeared concurrently are covered by flush_pending inside the switch (05).
5. Return only after every acknowledgement.
6. Page-table frames: allocated at map time; freed only with the whole tree at AS teardown; table frames count against the process quota.

Context switch: the switch (05) calls as_switch when the AS differs and updates the cpus bitmap under the AS lock.

Fault cost: O(log n) region lookup and revalidation, O(1) PTE work; 1 GiB unmap arrives as one full_as batch, one PCID flush per CPU. Space: O(regions), O(page tables) bounded by the mapped area, quota-charged.

**Invariants**
1. Regions in one AS are pairwise disjoint at every published point (enforcement: error, insert rejects overlaps with KErr::Invalid).
2. No mapping has w and x both true, at every mapping path: mmap, mprotect, image load, grant_map (enforcement: error KErr::Perm; 80 restates).
3. Every present PTE points to a frame for which the owner holds a reference: the mapping holds it for Anon and File; for Shared the mapping holds one per-page reference and the grant holds the creation references (R5-R4-1); split blocks route through the head (the caller passes the head to retain, drop_ref, and free, 10; R4-R2-2). Device mappings are Handoff MMIO ranges that are never allocatable and carry no frame and no reference (R4-R2-7) (enforcement: Construct, verified by 92 row VP-15-1).
4. Region records are visible only under the AS lock; PTE installs are CAS with release semantics after the revalidation (enforcement: Construct, verified by 92 row VP-15-2, extended to fault-versus-unmap and fault-versus-revoke).
5. unmap and mprotect return only after all target CPUs acknowledged invalidation for the range (enforcement: audit; the ack counter is the check).
6. AS.cpus is a superset of CPUs holding stale translations, never a subset; updates are atomic, under the AS lock, before user return (enforcement: Construct, verified by 92 row VP-15-3).
7. The direct map is never executable and no user PTE points into it (enforcement: panic).

**Integration Points**
Depends on: 10 (alloc, free, retain, drop_ref), 05 (tlb_invalidate_local, ipi_shootdown, as_switch, BatchDesc, fences). Permitted cycles (00): 15 and 55 (55 owns the page-cache fill interface called by the File fault path; this document owns the mapping interface called by 55); 15 and 60 (60 owns the grant objects read by the Shared fault path; this document owns the mapping install called by 60's grant_map and revoke).
Depended on by: 25 (AS creation and teardown), 30 (mmap family), 50 (page pinning), 52 (loopback), 55 (file-backed mapping), 60 (grant mapping), 70 (initial PML4, direct map, KASLR window).
Signatures at the boundary:
```text
fn as_create() -> Result<AddressSpace, KErr>
fn as_destroy(as: &mut AddressSpace) -> Result<(), KErr>
fn map(as: &mut AddressSpace, r: Region) -> Result<(), KErr>
fn unmap(as: &mut AddressSpace, range: VRange) -> Result<(), KErr>
fn mprotect(as: &mut AddressSpace, range: VRange, p: Perm) -> Result<(), KErr>
fn handle_fault(as: &AddressSpace, v: VAddr, acc: Perm) -> Result<(), KErr>
fn copy_in<T>(src: UserPtr, len: usize, dst: &mut T) -> Result<(), KErr>   // owned here (R7-R5-8)
fn copy_out<T>(src: &T, len: usize, dst: UserPtr) -> Result<(), KErr>     // owned here (R7-R5-8)
fn pin(range: VRange) -> Result<PinSet, KErr>       // splits huge mappings to 4 KiB first; resolves
                                                    // non-present pages through the per-kind
                                                    // resolution; Device returns KErr::Invalid
                                                    // (R5-R2-5)
fn unpin(p: PinSet) -> Result<(), KErr>
```

**Known Limitations**
1 GiB pages are not implemented; R1 uses 4 KiB and 2 MiB. No swap; pressure is handled by the reclamation stages in 80. NUMA placement is first-touch; mapped pages are never migrated. A huge mapping is split to 4 KiB before any pin, before any COW resolution, before any grant_create, and before any partial-range unmap or mprotect: any operation whose range partially covers a huge mapping first splits the affected 2 MiB PTEs, so a grant never spans a live 2 MiB PTE (R8-R2-3). The split arithmetic is external-reference-safe: the split adds the granter's sub-mapping references to the head's refc, never lowering it and never touching the grant-held portion — references held by grants and grantee mappings on the head are unaffected (R5-R2-6, R8-R2-3). Huge is valid only for Anon regions: sys_map rejects huge for File, Shared, and Device regions with KErr::Invalid (R4-R2-11). Device mappings bypass the page cache; the memory type is per instance: write-combining for the framebuffer, uncached for any future MMIO instance (R4-R2-8). Huge-page default enablement is gated on the diagnostic row PC-15-3 (THPCS 11.6). There is no registered fault-event mechanism: a failed lookup terminates the task (R2-R2-16).
