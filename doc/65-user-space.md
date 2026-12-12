# User Space

**Abstract**
This component owns the init process, the service manager, the console driver (keyboard input and framebuffer output), the shell, the structured log, and the user-space runtime (syscall wrappers, heap, startup convention). Inputs are the boot grants from 70, the framebuffer record from the Handoff, and service definitions from the boot config. Outputs are a running service set, an interactive text console, a durable structured log, and the runtime every user program runs on.

**Formal Definitions**
```text
Service     = struct {
    name:     String,
    image:    Path,               // KEF image, verified by 25 at load
    grants:   GrantList,          // handles it receives, transfer-gated
    wants:    Vec<String>,        // dependency declarations; started in parallel where
                                  // safe (topological order over the declared graph)
    restart:  RestartPolicy,
}
RestartPolicy = struct {          // dampening: backoff doubles from 1 s to 60 s max;
    max_tries: u8,                // after 5 failures the service is marked failed and an
    backoff:  u64,                // audit event is recorded; the forced-reclaim
}                                 // escalation applies only when the exit cause was an
                                  // OOM kill (R2-R4-12)

LogRing      = struct {           // pre-allocated at boot, 256 KiB
    ring:     [LogRec; N],        // fixed-size records, at most 128 B; bounded
    head:     AtomicU32,          // formatting; no allocation and no I/O on the write
    chain:    [u8; 32],           // path; hash-chained: each record carries sha256(prev)
}

Console      = struct {
    fb:       VRange,             // the mapped VRange of the Handoff framebuffer Device
                                  // region in this service's AS (15): RW, NX,
                                  // write-combining, excluded from user ASLR, listed
                                  // in the init grant set; revocation is the AS
                                  // teardown path (R3-R2-6, R3-R3-4, R4-R2-9)
    font:     [u8; 4096],         // 8x16 font, 256 glyph slots; the ASCII 96 mapped,
                                  // the remainder reserved (R3-R5-7)
    text:     [u16; 80*25],       // software text buffer blitted to the linear
                                  // framebuffer; no legacy VGA text mode dependency
    serial:   Handle,             // a PlatformDev object (25, 40): the serial console
                                  // driver, write right (console out; R5-R2-9,
                                  // R5-R5-6); fallback when no framebuffer was
                                  // handed off
    kbd:      Handle,             // a PlatformDev object (25, 40): the kernel's PS/2
                                  // driver exposes a bounded key-event queue through
                                  // this handle, read right (R3-R3-4, R4-R2-9);
                                  // the console service owns no device registers
}

Kbd         = struct {            // the kernel-side PS/2 driver contract lives in 40
    queue:     Ring<KeyEvent; 64>,// the bounded key-event queue this handle reads;
                                  // overflow drops and counts (40 invariant 12)
}

Runtime      = struct {           // the user-space runtime every program runs on
    wrappers: [SysWrapper; 15],   // one per published syscall (30: fifteen entries
                                  // including sys_process_exit and sys_file_ops,
                                  // revision 9), exact signatures (R8-R4-6, R8-R5-1,
                                  // R8-R3-5)
    heap:      *Heap,             // user heap on sys_map with an explicit bump-plus-free
                                  // list allocator per THPCS 9.1; minimum block 64 B,
                                  // arena grown by sys_map in 256 KiB steps
    startup:   fn(),              // program startup convention: set up GS-independent
                                  // frame, apply the image bias (already applied by 25),
                                  // run constructors, call main, exit with the code
}
```
Init grant set (the complete authority inventory at boot; single owner here, referenced by 25): console out (framebuffer Device region plus serial handle), console in (key-event queue handle), root volume, boot config, log drain (R2-R4-16, R3-R3-4).

**Algorithm**
Init sequence (PID 1):
1. Parse the boot config (validated per 70 field rules).
2. Start the log service: drain the kernel LogRing to the protected destination file on the root volume; the handle is never granted to any other process; append-only, hash-chained; retention 4 MiB with rotation.
3. Start the console service: attach the framebuffer Device mapping granted by the kernel at spawn and the serial driver (40); the PS/2 driver is already running in 40 with its bounded key-event queue; the console service is event and render only, owning no device registers (R3-R3-4).
4. Start the network service (time synchronization supplies bounded step-monotonic adjustments to 40).
5. Start the shell on the console.
6. Supervise: on service exit, apply the RestartPolicy; the forced-reclaim escalation applies only when the exit cause was an OOM kill; other causes record the audit event and notify without reclaiming (R2-R4-12).

Service startup order is a topological sort over the declared wants graph, O(V + E), parallel start where the partial order allows. The structured log write path: format into a stack record (bounded 128 B), hash-chain, copy into the LogRing with a release store; the drain runs in the log service's task context. Read access is console-only or by a transfer-gated handle granted by init.

Keyboard input contract: the kernel-side driver in 40 initializes the controller (self-test, port test, enable scanning, scancode translation), owns the ISR, and enqueues into the bounded queue; the console service drains the queue through its input handle and renders (R3-R3-4).

User-space runtime: the startup convention and wrapper table are compiled into every image by the Tether toolchain at the recorded flags; the heap grows through sys_map and never shrinks in R1; the runtime holds no handles beyond those passed by the spawner.

Shell builtins: ls, cat, stat, ps, kill, sysinfo (boot record and DomainStats), mount listing. The shell holds no handles beyond console, the transfer-gated mounts granted by init, and the read-write task handles init grants it for ps and kill — task and process operations go through sys_task_ops with the handle-authority rule (30; R8-R4-3), so the shell can never cancel a task or process it does not hold a handle to.

Pipe runtime protocol (R8-R4-7, owned here per 60's primitives): a pipe is a ring buffer over pages granted through sys_grant_ops, synchronized by sys_wait_ops on the ring's fill and drain words — a reader on an empty ring and a writer on a full ring both wait with a per-call timeout in ns (default 5 s, range 0..=60 s), expiry returns KErr::TimeOut with no data consumed (R1-R4-21), and each transfer wakes the counterpart word; the ring capacity default is 64 KiB. The kernel provides no pipe object (60).

Cost: service start O(image size) per 25; supervision O(1) per event; console blit O(80*25) per frame. Space: O(services) plus the fixed LogRing, font, and text buffer.

**Invariants**
1. The log write path performs no allocation and no I/O (enforcement: audit; checked in the restricted-context review).
2. Every log record is chained to its predecessor; the drain verifies the chain and a broken chain is an audit event (enforcement: audit).
3. The log destination handle is never granted to any process other than the log service (enforcement: Construct, verified by 92 row VP-65-1).
4. Init's grant set is exactly the enumerated boot set; the authority inventory is recorded at boot in the first log records (enforcement: audit).
5. A failed service is never restarted beyond the declared policy; the failure is audited; the forced-reclaim escalation applies only to OOM-kill exits (enforcement: audit).
6. The key event queue is bounded; overflow drops and counts, never blocks the ISR (enforcement: audit).

**Integration Points**
Depends on: 25 (spawn, images, quota), 30 (ABI and the runtime's wrappers), 40 (console input platform path, time adjustments), 52 (the network service), 55 (config and log files), 60 (waits, events). Consumes Handoff data from 70 (framebuffer record; handoff-data class, 00).
Depended on by: 80 (audit events feed the log; 80 calls log_write here), 70 (init: PID 1 spawn, console bring-up).
Signatures at the boundary:
```text
fn service_start(s: &Service) -> Result<Handle, KErr>
fn log_write(ev: LogEvent) -> Result<(), KErr>     // kernel-side, restricted context
// LogEvent = struct { ts: u64, level: Level, msg: [u8; 96] }, declared here
// (R8-R5-4); bounded fields only, formatted into the pre-allocated LogRing
fn console_write(s: &[u8]) -> Result<(), KErr>
```

**Known Limitations**
Single console in R1 (no multi-terminal switching). No login or accounts: R1 is single-operator, multi-process (01); accounts deferred to R2. The log drain depends on the root volume being writable; read-only wraps the LogRing with an audit event. Console renders ASCII only (01); Unicode deferred to R3. The heap never shrinks in R1; the runtime's minimum block is 64 B.
