# KS-FS Filesystem

**Abstract**
KS-FS is the native filesystem. It owns the on-disk format, the extent map, the page cache with its eviction policy, and crash-consistent updates. Inputs are file operations from the ring path and mount requests. Outputs are file contents through the page cache and durable metadata after sync points.

**Formal Definitions**
```text
Block       = u32                 // block index; 4096 bytes per block, one block per frame
Checksum    = u32                 // crc32c, hardware-accelerated (SSE4.2 is inside the
                                 // x86-64-v3 floor, 01; R3-R3-12)

Inode       = struct {
    id:       FileId,             // u64, owned here (00)
    kind:     enum { File, Dir, Symlink },
    size:     u64,
    extents:  ExtentTree,          // B+ tree of Extent { logical, block, len }
    inline:   Option<[u8; 1024]>, // file data up to 1024 bytes stored in the inode
    ctime:    u64,                 // separate fields, both defined (R1-R5-23)
    mtime:    u64,
}

SuperBlock  = struct {
    magic:    u64,
    root:     Block,               // root inode block, flipped atomically
    gen:      u64,                 // tree generation, increments per root flip
    uuid:     [u8; 16],
}

Txn         = struct {
    new_blocks: Vec<Block>,
    new_root:  Block,
}

PageCache   = struct {
    lock:     RawSpin,             // per-volume page-cache lock; inside domain in the 20
                                  // order; the fill never holds it across allocation
                                  // or device I/O (R4-R2-4)
    frames:   LruList,             // eviction policy below; clean frames first,
                                  // dirty after writeback
    charged:  BTreeMap<ProcessId, i64>,  // derived diagnostic only: the authoritative
                                         // charge lives in 25's per-process counter;
                                         // this map is recomputed for reporting and is
                                         // never an input to the OOM policy (R2-R4-8)
}
```
FileId is owned here (00). crc32c is accidental-corruption detection only; on-disk authenticity is out of scope for the fixed root volume in R1 and is recorded as a limitation (R1-R4-17).

**Algorithm**
Copy-on-write update path:
1. Stage all modified blocks as new allocations; live blocks are never modified in place. Data blocks of a file are durable before the metadata root flip that references them: the storage path issues writes with the force-unit-access flag when the device reports FUA, otherwise a write-then-flush sequence whose completion is the durability point.
2. Atomically publish: write the new root block, then flip `SuperBlock.root` and increment `gen` with a single aligned 8-byte release store. A reader sees either the old root with the old gen or the new root with the new gen; blocks of the other generation are ignored during recovery.
3. Free the old blocks only after the flip is durable; the free list is itself COW.

Page cache integration and ownership: the page cache holds its own reference for every cached frame; a mapping holds one additional reference at fault. Split-block heads are carried by 15's Region.head only; page-cache frames are never part of a split huge block (R4-R2-2, R5-R2-7). Charge rules (R2-R2-8, R2-R4-8; per-reference-owner, R8-R2-5, R8-R2-7): 25's charged counter charges each reference-holding principal for the references it holds — a mapping's reference is charged to the faulting process, an fs_read fill's frame to the reading process — and the page cache's own reference is charged to no process; reclaim (stage 1 or writeback) releases the cache's own reference, and a still-mapped frame's mapping-held charge releases at the mapping's reference drop (unmap, COW, teardown), so quota recovers per reference, not per frame; there is no pool-owned state — an evicted, still-mapped frame simply carries only its mapping holders' charges. Fill (R4-R2-4): look up under the cache lock, release, allocate and read, re-take, checked insert; if another filler inserted the page meanwhile, release the newly filled frame and use the cached one. Write path: syscall writes copy into the page cache and mark dirty; a write fault on a shared mapping marks the frame dirty and re-installs the PTE writable (15; R2-R2-7). Writeback is a transaction (R4-R2-5): a batch stages the covered data blocks as new allocations, writes them with FUA (or write-then-flush), and commits the root flip referencing them; at commit the frames' block mapping moves to the new blocks and the old blocks are freed after the flip (the free list is itself COW). All root-flipping transactions (fsync, the pressure-driven writeback, and metadata transactions such as rename) are serialized per volume by a transaction sleeping lock (a 55 lock class, task context, legal across I/O per THPCS 16.5), held across staging, the FUA writes, and the flip with no other lock class acquired before it on any root-flipping path (R6-R2-3, R6-R4-3): it sits outermost in the 20 order, before the domain and page-cache classes. The commit-time mapping move and the LRU and charge updates take the cache spinlock inside the transaction lock; no path holds the cache spinlock or a 50 ring lock across the transaction-lock acquisition (R5-R2-2). fsync forces the file's pending writeback batch (data durable) and then the root flip, and returns only after both; writeback batches 1 MiB per device queue. The fill returns the frame with the caller's reference already retained: the checked insert and the retain happen in one cache-lock section, with one retry on failure (R5-R2-4).

Eviction policy (R1-R2-15): under memory pressure (80 stages), reclaim clean page-cache frames first (no I/O, immediate); then write back dirty frames within a bounded per-device budget; frames pinned for in-flight DMA are excluded until the device completes; only then does 80 proceed toward the kill stage. Executor and timer ownership (R6-R2-4, R7-R4-5, R8-R2-1): stage-1 reclaim runs in the task context of the allocator that observed the shortfall at 10's alloc entry; stage-2 writeback never runs in the shortfall-observing allocator's context — 80 posts it to a kworker as DeferredWork, and an allocator call made from inside a reclaim path returns KErr::NoMem, failing a writeback batch transactionally — and the 500 ms kill-entry window is armed as a 40 OneShot timer whose callback runs in the arming CPU's kworker and applies stage 3; this component's writeback path is invoked from that kworker context and holds only its declared classes (the transaction lock outermost, per the rule above).

Recovery on mount: read the superblock, take the root with the highest valid generation whose blocks all checksum correctly; replay nothing (COW needs no journal).

Mount-time validation invariants: per-block type and generation checks; extent bounds against device geometry; tree depth cap 4 and fan-in bounds per node; inode size bounds; any failure rejects the block as absent. Rights derivation (R2-R4-9): fs_lookup assigns the volume handle's read and write rights to the created file handle; fs_write and writable shared mappings (15) require the write right on the file handle; handle passing requires the transfer right (25) and gates delegation only. vol_mount authority is an operation right: write on the block-device handle, granted by init (65).

Renames are one COW transaction covering both parents; no intermediate state is observable after recovery. Inline data up to 1024 bytes avoids block allocation; growth beyond it migrates to extents on the next write transaction.

Cost: extent lookup and insert O(log n); read hit O(1) copy; writeback O(batch). Space: O(blocks) for the tree, O(cache size) for the page cache.

**Invariants**
1. Every reachable block verifies its crc32c; a failing block is treated as absent, never as data (enforcement: error at recovery).
2. The published root is always the root of a fully written, fully durable tree; the flip is a single aligned atomic store (enforcement: Audit: verified by the storage-ordering review at implementation; THPCS 11.3 applied to storage; R4-R5-5).
3. Data blocks are durable before the metadata root flip that references them (enforcement: audit; the FUA or flush completion is the check). fsync forces data then flip and returns only after both (R4-R2-5).
4. No live block is modified in place; the only in-place store is the superblock root field under rule 2 (enforcement: audit).
5. Two overlapping extents for the same logical range of one inode never coexist (enforcement: error; verified in 92 row VP-55-1, CEP-SMT-01 OWNERSHIP).
6. Mount validation rejects any structurally invalid block as absent (enforcement: error; the table in the Algorithm section is the check list).

**Integration Points**
Depends on: 10 (page cache frames), 15 (accessors for fs_read and fs_write user copies; file-backed mapping; permitted cycle, 00: this document owns the page-cache fill interface called by the 15 File fault path; 15 owns the mapping interface called here), 50 (device I/O, FUA ordering). Volume-handle resolution happens at the 30 composition point (00), so no 25 edge exists (R6-R1-3, R7-R5-1).
Depended on by: 30 (file ops at the composition point), 65 (config and log files), 70 (init: root volume mount). Image reads reach 25 only via 30's ImageSource composition, so 25 is not a dependent.
Signatures at the boundary:
```text
fn vol_mount(dev: Handle) -> Result<Handle, KErr>          // write right on the
                                                           // block-device handle (55)
fn fs_lookup(v: Handle, path: &Path) -> Result<Handle, KErr>
fn fs_stat(v: Handle, fh: Handle) -> Result<FileStat, KErr>          // metadata by
                                                                  // handle; FileStat
                                                                  // declared here
                                                                  // (R8-R3-5)
fn fs_enumerate(v: Handle, fh: Handle, cursor: u64,
                out: UserPtr, len: u32) -> Result<u32, KErr>       // directory
                                                                  // enumeration by
                                                                  // handle; returns
                                                                  // the next cursor;
                                                                  // end is 0 (R8-R3-5)
fn fs_read(v: Handle, fh: Handle, off: u64, buf: UserPtr, len: u32) -> Result<u32, KErr>
fn fs_write(v: Handle, fh: Handle, off: u64, buf: UserPtr, len: u32) -> Result<u32, KErr>
fn fs_fsync(v: Handle, fh: Handle) -> Result<(), KErr>
```

**Known Limitations**
No hard links in R1 (symlinks only). No quotas, no snapshots, no compression, no sparse files, no deduplication. One volume per mount; the mount manager is deferred to R2 with removable media. Whole-device volumes only; the GUID partition table is deferred to R2. The crc32c routine requires SSE4.2, inside the declared baseline (01); the AArch64 port uses the ARM crc32 instruction and that profile is unimplemented.
