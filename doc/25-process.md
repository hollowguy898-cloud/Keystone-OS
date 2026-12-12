# Process and Task Management

**Abstract**
This component owns process objects, task objects, handle tables, the executable image loader (KEF), and process lifecycle including teardown. Inputs are spawn requests with a signed image, granted handles, and a quota; exit requests; and handle operations. Outputs are running processes, typed handle values, and final teardown.

**Formal Definitions**
```text
Rights       = struct { read: bool, write: bool, transfer: bool }
// transfer gates every handle pass to another process: spawn-time grants and live
// transfers; there is no separate grant right

ProcessId    = u64                // monotonic, never reused within a boot (owner:
                                  // this document; 00 references it) (R7-R5-9,
                                  // R8-R2-15)

HandleEntry  = struct {
    gen:      u64,               // 48-bit generation, monotonic per slot from 1; a slot
                                 // retires permanently at gen 2^31; the Handle layout is
                                 // declared in 00 (index low 16 bits, gen high 48)
    obj:      KernelObj,
    rights:   Rights,
}
KernelObj    = enum {
    Task(TaskId), Process(ProcessId), IoRing(RingId), Event(EventId),
    Volume(VolId), Socket(SockId), MemGrant(GrantId), File(FileId),
    PlatformDev(HandoffId),       // kernel-owned platform devices (40); rights are
                                  // per device class: the serial console handle carries
                                  // write (console out), the PS/2 key-event queue
                                  // handle carries read (console in) (R4-R2-9,
                                  // R5-R2-9, R5-R5-6)
}
// Per-class rights, Task and Process handles (R8-R4-3): the write right authorizes
// cancel, kill, and param operations (30's sys_task_ops checks it before dispatch);
// the read right authorizes enumeration of the holder's own process tree. Per-class
// rights, File handles (R8-R3-5): the read right authorizes lookup-product reads
// (stat, enumerate) and the data plane rides io_submit with the Sqe handle class
// widened to Volume, File, or Socket (50; 55 owns the semantics).
HandleTable  = struct {
    slots:    Vec<HandleEntry>,    // capacity 4096
    free:     FifoList<usize>,
    epoch:    AtomicU64,
}
KernelReassemblyCharge = AtomicI64  // the global kernel reassembly charge bucket,
                                  // declared here, owned by 52's reassembly design;
                                  // the enforcing limit is 4 MiB system-wide:
                                  // fragment admission checks this bucket and
                                  // drops-and-counts on breach (the enforcement
                                  // point is 52; the per-CPU table caps are
                                  // secondary) (R5-R5-4, R6-R3-5, R8-R3-4)

Process      = struct {
    id:        ProcessId,
    created:   u64,               // monotonic ns at spawn; the OOM lifetime tie-break
                                  // input, recorded and audited (R5-R5-11)
    as:        AddressSpace,
    tasks:     List<TaskId>,
    table:     HandleTable,
    quota:     FrameQuota,         // default 16384 frames (64 MiB), range 256..=1 MiB
                                  // frames; set at spawn: a spawn parameter deducted
                                  // from the spawner's remaining quota; init's from the
                                  // boot config (70)
    charged:   AtomicI64,          // the single owner of the process charge, which is
                                  // per-reference-owner (R8-R2-5): the process is
                                  // charged for every frame reference it holds — its
                                  // mappings, pins, and grant creation references —
                                  // and for kernel buffers held on its behalf (52's
                                  // socket queues); the page cache's own reference is
                                  // charged to no process; 55's per-file map is a
                                  // derived diagnostic (R2-R4-8, R7-R4-17)

    image:     ImageId,
}
ImageSource  = trait {            // breaks the 25-to-55 call edge; 30 supplies fs_read
    fn section_read(id: FileId, off: u64, buf: &mut [u8]) -> Result<u32, KErr>;
}
ImageId      = struct {
    alg:       enum { Ed25519 },
    key:       SigningKeyRef,      // the embedded root, or a delegated key whose usage
                                  // scope covers this image class (80's DelegatedKey
                                  // scoping, R2-R4-1)
    digest:    [u8; 32],
}
SigningKeyRef = [u8; 32]          // an Ed25519 public key from the 80 trust store
                                  // (R7-R5-9)
Path         = struct { ptr: UserPtr, len: u32 }    // spawn-time image path, copied
                                                    // through the 15 accessors (R7-R5-9)
Args         = struct { ptr: UserPtr, len: u32 }    // spawn-time argument block (R7-R5-9)
GrantList    = struct { ptr: UserPtr, count: u32 }  // spawn-time handle grants (R7-R5-9)
FrameQuota   = struct { limit: u64 }                // frames, 256..=1 MiB (R7-R5-9)
```
KEF format (one grammar; KIF is the kernel section-set variant, 00). Sections are stored in table order, each 4 KiB aligned in the file; every permission-class boundary is 4 KiB aligned; sections are position-independent with a loader-applied bias (R2-R3-7):

```text
KEF = struct {
    magic:     u64,
    version:   u32,              // additive
    entry:     u32,              // entry offset within the single section that carries x
    sections:  Vec<Sec>,
    manifest:  Ed25519 signature over the section table and the digests of every
               Bytes section
}
Sec  = struct {
    vbase:    u64,               // 4 KiB aligned; perm-class boundaries aligned
    len:      u64,
    perm:     Perm,              // w and x never both set; at most one section carries x
    file_off: u64,               // 4 KiB aligned in the container; content located here
    content:  enum { Bytes, ZeroFill },   // ZeroFill expresses BSS
    digest:   [u8; 32],          // over Bytes content only
}
```
Ordering claims in this document follow the 05 per-profile rule.

**Algorithm**
`process_spawn(img: &dyn ImageSource, path, args, grants, quota)`:
1. Read and fully validate the KEF image through ImageSource: signature over the manifest, per-Bytes-section digests, permission sanity (at most one x section; entry refers to it), alignment, and the pre-signature validation table (R3-R4-3): section count at most 64; per-section file_off and len bounded by the container length; vbase 4 KiB aligned, vbase plus len free of overflow, sections pairwise disjoint; ZeroFill sections carry no digest; the container is at most 64 MiB and the read buffer is charged to the spawning process's quota, with KErr::NoMem on breach. Any failure aborts before any mapping is created (transactionality; 92 row VP-25-1).
2. Create Process, empty AS, handle table; remap the ABI pages at ABI_DATA_VA and ABI_CODE_VA (00) with their declared perms. For the console service, create the Handoff framebuffer Device region at a kernel-chosen vaddr outside the ASLR bias window, fixed per boot from the Handoff and recorded in the BootRecord (R5-R2-8).
3. Copy every verified Bytes section into private anonymous frames charged to the process quota, map with the declared perms (validated at load: rx or rw, never wx; R3-R3-10); ZeroFill sections are mapped zero-filled; BSS needs no separate step (R2-R3-7). Each task also allocates a 16 KiB per-task kernel stack with a guard page below, quota-charged, recorded in TaskCtx as the kernel RSP and the first-run entry (R3-R3-1). Task-stack depth budget (R8-R3-13, THPCS 5.9): every syscall path carries a declared depth budget — the deepest handler chain (spawn with image verification, page-cache fills, shootdown waits) plus one interrupt entry frame plus the interrupt-return consumption frames — checked against the 16 KiB stack as a 91 entry-audit obligation; a guard-page overflow is an audited panic.
4. Apply a randomized load bias (user ASLR): code, data, stack, and heap placed at randomized bases; the fixed ABI pages are excluded. The bias is drawn from the DRBG (40); if the DRBG is not yet seeded, spawn blocks until it is; a KErr::Busy draw (the DRBG quarantined past its reseed bound, 40) fails the spawn with that error, blocking reserved for the pre-first-seed case only (R4-R4-7).
5. Create the initial task with the manifest entry; stack anonymous with a guard page below (THPCS 11.5).
6. Transfer granted handles from the spawner with rights intersected by the spawner's rights; every grant requires the transfer right on the source handle.
7. Enqueue the initial task (20).

Handle lookup `table_get(handle)`, lock-free: split (index, gen); read the slot; if gen matches and the slot is live, increment the object refcount atomically, recheck the generation; on change undo and retry. Bounded waiting, not wait-free (THPCS 16.10).

Teardown on exit, fixed order, idempotent. Composition rule (R7-R2-2, R7-R5-2): steps 2 and 3 are L2 operations performed by the 30 exit composition before process_exit is entered — the exit syscall handler cancels the process's outstanding I/O through 50 (cancel rings, wait for completions, the device reset path on timeout) and revokes the grants this process created and drains its wait queues through 60 — so this component performs no upward call and the 00 layer rule holds by construction:
1. Stop remaining tasks at safe points (20); cancellation unwinds kernel operations.
2. Outstanding I/O canceled before unmapping (performed by the 30 exit composition through 50: cancel rings, wait for completions, device reset path on timeout).
3. Grants this process created revoked (performed by the 30 exit composition through 60: enumerate recorded grantee mappings, unmap via shootdown, drop references after acks); the composition re-checks the handle table for MemGrant entries after step 1 stops all tasks, so a grant created by a sibling task after the enumeration is still revoked exactly once (60; R8-R2-4).
4. Revoke and free the handle table; drain wait queues (any waiter still enqueued is drained by the 30 composition through 60 before this step runs).
5. Unmap the AS: drops mapping references; whole page-table tree freed; PCID flushed by shootdown (15).
6. Free the image record; release the charged page-cache and kernel-buffer frames to the pool; return the child's unspent quota to the spawner, or to the init quota pool when the spawner is gone (R2-R4-8).

Handle lookup O(1); spawn O(image size) for the copy; teardown O(slots + mappings). Space: O(table capacity + image size + quota).

**Invariants**
1. A handle value with a stale generation never resolves; generation is monotonic per slot and the slot retires at gen 2^31; at 4096 slots the table supports at least 4096 times 2^31 handle issuances before any retirement (R2-R5-13) (enforcement: Construct, verified by 92 row VP-25-2).
2. Rights are never widened: a transferred handle carries at most the source rights; the transfer right is required for every grant (enforcement: error KErr::Perm).
3. A process begins with exactly the handles passed at spawn; init receives the grant set enumerated in 65 (console out, console in, root volume, boot config, log drain) (R2-R4-16). No ambient authority; no setuid mechanism (enforcement: Audit: recorded in the first boot log records; R4-R5-5).
4. Every executable mapping traces to a verified image record held by this process; image sections are private copies, never page-cache aliases (enforcement: audit; 80 restates).
5. An object is freed only after its refcount drains to zero (enforcement: Construct, verified by 92 row VP-25-3).
6. Quota enforcement: allocations on behalf of a process check the frame budget and the charged counter; exceeding them returns KErr::NoMem to the caller, never a kill; the charge is per-reference-owner (R8-R2-5, R8-R2-7): each reference-holding principal is charged for the references it holds (mapping reference, pin, grant creation reference, socket buffer), the page cache's own reference is charged to no process, and each charge releases when that reference drops — the mapping's charge at unmap/COW/teardown, the grant's creation-reference charge at revoke or last-handle close, the socket charge at free — so quota recovers per reference, not per frame, and the 80 reclaim stages release the cache's own reference only (R3-R2-3) (enforcement: error).
7. Teardown completes without waiting on unbounded device behavior: the reset path bounds the wait (enforcement: audit; 50 owns the bound).

**Integration Points**
Depends on: 10 (frames, quotas, references), 15 (AS, mappings, accessors for user copies), 20 (task spawn, stop, safe points). ImageSource is defined here; 30 composes 55's fs_read at the spawn handler (composition point, R1-R5-1). The exit composition (30) performs the step-2 and step-3 teardown operations through 50 and 60 before process_exit runs; ring ownership and volume-handle resolution likewise happen at the 30 composition point, so no 50-to-25 or 55-to-25 call edge exists (R6-R1-3, R7-R5-1).
Depended on by: 30 (spawn family, exit composition), 52 (socket handles and queue charges), 65 (spawn, runtime), 70 (init: init process spawn). Handle transfer and rights checks happen at the 30 composition point (00).
Signatures at the boundary:
```text
fn process_spawn(img: &dyn ImageSource, path: &Path, args: Args,
                  grants: GrantList, quota: FrameQuota) -> Result<Handle, KErr>
fn process_exit(code: i32) -> Result<(), KErr>
fn handle_close(h: Handle) -> Result<(), KErr>
                                  // per-object semantics: closing the last MemGrant
                                  // handle performs the revoke path (60; R8-R2-4);
                                  // closing any other object drops the handle-table
                                  // reference only
fn handle_dup(h: Handle, rights: Rights) -> Result<Handle, KErr>   // rights subset only
```

**Known Limitations**
No debugging interface in R1; the read right on a Process handle authorizes enumeration of the holder's own process tree (the ps path, R8-R4-3), which is the only inspection surface. Args are copied into the new AS once. Handle table capacity is fixed at 4096 with slot retirement; the bound is stated in invariant 1. Key rotation and delegated-key revocation require a rebuild; the compiled-in list is the mechanism (80, 92). The private-copy image load costs one copy per load, charged to the quota; this is the accepted price of removing the page-cache alias for code.
