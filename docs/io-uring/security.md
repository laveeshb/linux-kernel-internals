# io_uring Security and Hardening

> Attack surface, seccomp, CVEs, and production lockdown

## The attack surface

io_uring can execute operations from a kernel worker thread pool called **io-wq**. When an operation cannot complete inline, the kernel first tries to wait for readiness through its poll machinery, which works for files that support polling such as sockets. Otherwise it can queue the request to an io-wq thread (a file open is an example). Buffered reads on some filesystems have a further path that retries from task work. Which path a request takes depends on the opcode, the file and the SQE flags (`IOSQE_ASYNC` sends the request to io-wq without an inline attempt). An io-wq thread runs with the credentials of the submitting task (or of the `personality` the SQE selects) — the same UID, GID, capabilities, and open file table — but it runs **outside the normal syscall path**. With `IORING_SETUP_SQPOLL` the submitting task is the SQPOLL thread, which uses the credentials of the process that created the ring.

This matters because every kernel security hook designed around the syscall boundary becomes irrelevant for io-wq execution:

- **seccomp filters** are evaluated at syscall entry; io-wq threads perform equivalent operations without making a syscall from userspace
- **ptrace**-based sandboxes observe system calls; io-wq work is invisible to them
- **audit rules** on a syscall such as `openat` do not match an `IORING_OP_OPENAT` operation (see "Monitor with audit" below for the io_uring-specific record)
- the **personality** field in an SQE allows submitting operations under a *different registered credential*, which is a legitimate feature but widens the attack surface considerably

The io-wq path through `io_uring/io-wq.c` and the core submission machinery in `io_uring/io_uring.c` form a large, complex state machine. io_uring has been the site of CVEs, two of which are described below.

The gap goes deeper than the io-wq thread pool. seccomp's BPF program runs from a hook in the syscall entry path, before the syscall's number and arguments are dispatched. On architectures that use the generic entry code (x86 among them) that is `__secure_computing()` in [`kernel/entry/common.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/kernel/entry/common.c?h=v6.12#n52) in 6.12 and `__seccomp_permit_syscall()` in [`include/linux/entry-common.h`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/linux/entry-common.h?h=v7.3#n98) in 7.3; the call site has moved between releases. Other architectures call it from their own entry or ptrace code. Work that io-wq performs never passes through that path, so there is no check for it to bypass.

The submission model has the same property, independent of io-wq: `io_uring_enter` lets userspace batch many future operations as binary SQEs in a shared-memory ring, and the kernel consumes them inside that call or, with `IORING_SETUP_SQPOLL`, from a kernel thread. A filter or monitor built around the syscall boundary (seccomp, ptrace) sees one `io_uring_enter` call for however many operations were batched, with no equivalent point to intercept each operation.

LSM hooks work at the point of object access (for example `security_file_open()`, called from [`do_dentry_open()`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/fs/open.c?h=v7.3#n973) when a file is opened), so they are not tied to the syscall entry path. The io_uring hooks added in Linux 5.16 ([`cdc1404a4046`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=cdc1404a40461faba23c5a5ad40adcc7eecc1580)) cover what those object hooks did not: the commit message describes io_uring's ability to let a request run with credentials other than the submitter's as "a challenge to LSMs". SELinux has `override_creds` and `sqpoll` permissions for that purpose, and later releases added `cmd` and `allowed` (`allowed` in 6.15).

`IORING_REGISTER_RESTRICTIONS` fills a narrower gap: an allowlist that a trusted component applies before handing a ring to untrusted code, independent of whichever LSM (if any) is active. Linux 7.0 adds per-request filtering as well. `IORING_REGISTER_BPF_FILTER` registers classic BPF programs that io_uring runs on requests with a given opcode, when built with `CONFIG_IO_URING_BPF` (see [`io_uring/bpf_filter.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/io_uring/bpf_filter.c?h=v7.0#n57)).

## seccomp and io_uring

A process can install a strict seccomp filter that allows almost no syscalls, then use io_uring to perform those same operations asynchronously. The kernel does not re-evaluate the submitting process's seccomp policy when an io-wq thread executes the work. A filter sees only the `io_uring_enter` call, not the operations it submits, whether a request completes inline in that call, after a poll wakeup or in an io-wq thread.

```
Userspace (seccomp: deny openat) ──► io_uring_enter ──► SQE: IORING_OP_OPENAT
                                                              │
                                          ┌───────────────────┘
                                          │  io-wq thread
                                          │  (no seccomp check)
                                          ▼
                                      do_filp_open()   ← opens the file
```

The diagram shows the io-wq path. A request that can complete inline is executed within the `io_uring_enter` call itself, and a seccomp filter on `openat` does not see it either. (From Linux 7.0 the function is named `do_file_open()`.)

`IORING_SETUP_SQPOLL` makes this worse: a dedicated kernel polling thread drains the SQ ring, so while that thread is awake the process does not need to call `io_uring_enter` (a syscall that *could* be blocked by seccomp) to submit. The thread sleeps after `sq_thread_idle` of inactivity, and waking it takes an `io_uring_enter` call.

Without `IORING_SETUP_SQPOLL` (the default), there is no dedicated polling thread, but a filter still sees only `io_uring_enter`: the operations a call submits are not evaluated as syscalls, wherever they complete.

`IORING_SETUP_SINGLE_ISSUER` (Linux 6.0) restricts submission to one task, the one that created the ring or, for a ring created with `IORING_SETUP_R_DISABLED`, the one that enables it (for rings without `IORING_SETUP_SQPOLL`). It does not change what a seccomp filter sees.

The practical consequence: **seccomp alone is not a sufficient sandbox for processes that have access to an io_uring file descriptor**. Google reported limiting io_uring in Android and ChromeOS in 2023, and gVisor ships it disabled (both described below).

## Controls added over time

These mainline additions restrict who can use io_uring or what a ring may do:

| Version | Change |
|---------|--------|
| 5.10 | `IORING_REGISTER_RESTRICTIONS`: an allowlist of the opcodes, registration operations and SQE flags a ring may use (see below for how 7.0 changed this) |
| 5.16 | LSM hooks for io_uring ([`cdc1404a4046`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=cdc1404a40461faba23c5a5ad40adcc7eecc1580)); SELinux gains an `io_uring` class with `override_creds` and `sqpoll` permissions |
| 6.0 | `IORING_SETUP_SINGLE_ISSUER`: one task may submit SQEs to the ring |
| 6.6 | `kernel.io_uring_disabled` and `kernel.io_uring_group` sysctls (see below) |
| 6.7 | AppArmor mediation of io_uring |
| 6.15 | SELinux `allowed` permission and a `uring_allowed` LSM hook |
| 7.0 | Restrictions for registration opcodes and for SQE opcodes are tracked separately ([`d6406c45f148`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=d6406c45f14842019cfaaba19fe2a76ef9fa831c)); a task can register restrictions of its own (`io_uring_register()` with fd -1); `IORING_REGISTER_BPF_FILTER`: classic BPF programs that run on requests with a given opcode |

The sysctls are checked in `io_uring_setup()` ([`io_uring_allowed()`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/io_uring/io_uring.c?h=v6.6#n4088) in 6.6), so they stop processes from creating new rings and do not affect rings that already exist. A value of 2 stops every process from creating a ring. A value of 1 stops every process except those with `CAP_SYS_ADMIN` and members of the group named by `kernel.io_uring_group`. The default, 0, allows ring creation.

`IORING_SETUP_DEFER_TASKRUN` (Linux 6.1) is not a restriction. It defers task-work completions until an explicit `io_uring_enter(GETEVENTS)` call, instead of running them as soon as they are ready. It requires `IORING_SETUP_SINGLE_ISSUER` and cannot be combined with `IORING_SETUP_SQPOLL`. It lets a submission thread choose when completion processing runs. It does not change how requests are executed: requests that would be queued to io-wq still are.

## `IORING_REGISTER_RESTRICTIONS`

A trusted component can **lock a ring down** before handing the ring fd to an untrusted component. To restrict a ring, create it disabled (`IORING_SETUP_R_DISABLED`). The component registers restrictions with `IORING_REGISTER_RESTRICTIONS` (`io_uring_register(2)`), which accepts an array of `struct io_uring_restriction` entries, and then enables the ring with `IORING_REGISTER_ENABLE_RINGS`. On a ring that is already enabled, the registration fails with `-EBADFD` (or `-EACCES` if the ring's own registration opcodes are restricted and the list does not allow it) ([`io_register_restrictions()`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/io_uring/register.c?h=v7.3#n173)). Only a single registration is allowed per ring, and restrictions cannot be removed for the lifetime of the ring. From Linux 7.0 a task can also register restrictions for itself by calling `io_uring_register()` with fd -1 ([`io_register_restrictions_task()`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/io_uring/register.c?h=v7.0#n201)). Like a seccomp filter, this needs `no_new_privs` or `CAP_SYS_ADMIN`. The restrictions are copied into rings the task creates afterwards, and registering restrictions on such a ring then fails: with `-EBUSY` on a disabled ring, where the copy counts as the single registration, and with `-EACCES` if the copied list restricts registration opcodes and does not allow the one being registered (from 7.3 and 7.2.11 that check also applies to a disabled ring). From 7.3 (and 7.2.11 in the stable tree, commit [`6da8f402e362`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=6da8f402e362b2f546e2efb7167fc9597aef6faf)) a task list that restricts registration therefore has to allow `IORING_REGISTER_ENABLE_RINGS` for the task to enable rings it creates disabled. In 7.0 to 7.2.10 (and in all 7.0.y and 7.1.y releases to date) a disabled ring was exempt from the copied list. On an enabled ring the call fails with `-EACCES` if the copied list restricts registration and does not allow `IORING_REGISTER_RESTRICTIONS`, and with `-EBADFD` otherwise. From 7.4 (and 7.3.2 in the stable tree, commit [`4a93427e99a8`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=4a93427e99a8524f3612f29ec8bc0da5f8435a51)) the same list also applies to the task's own fd -1 calls.

Restriction types:

| Type | Effect |
|------|--------|
| `IORING_RESTRICTION_REGISTER_OP` | Allow only the specified `IORING_REGISTER_*` operation |
| `IORING_RESTRICTION_SQE_OP` | Allow only the specified `IORING_OP_*` opcode in SQEs |
| `IORING_RESTRICTION_SQE_FLAGS_ALLOWED` | Mask of SQE flags userspace is allowed to set |
| `IORING_RESTRICTION_SQE_FLAGS_REQUIRED` | Mask of SQE flags that must be set on every SQE |

What a restriction list restricts depends on the release. Up to Linux 6.19 a ring with any restriction registered rejects every registration opcode and every SQE opcode that the list does not allow. From 7.0 the two are tracked separately ([`io_parse_restrictions()`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/io_uring/register.c?h=v7.0#n111)): registration opcodes are restricted only if the list has an `IORING_RESTRICTION_REGISTER_OP` entry and SQE opcodes only if it has an `IORING_RESTRICTION_SQE_OP` or SQE-flags entry. An empty list restricts both. A list should therefore contain both kinds of entry.

In mainline, registration of restrictions lives in `io_uring/register.c` from Linux 6.8, in `io_uring/io_uring.c` from 6.0 to 6.7, and in `fs/io_uring.c` before 6.0. Stable 5.10.162, 5.15.83, 5.18.18 and 5.19.2 and later releases of those branches already have the `io_uring/` directory. The per-SQE check, `io_check_restriction()`, is in `io_uring/io_uring.c` from 6.0 through mainline 7.3 (`fs/io_uring.c` before) and in `io_uring/io_uring.h` from 7.4 (stable 7.3.9 and later too).

### Example: handing a restricted ring to an untrusted component

```c
#include <linux/io_uring.h>
#include <sys/syscall.h>
#include <unistd.h>
#include <string.h>
#include <errno.h>

/* Wrapper — liburing provides io_uring_register() but this shows the raw call */
static int uring_register(int ring_fd, unsigned opcode, void *arg, unsigned nr_args)
{
    long ret = syscall(__NR_io_uring_register, ring_fd, opcode, arg, nr_args);
    return ret < 0 ? -errno : (int)ret;
}

int setup_restricted_ring(unsigned sq_entries, struct io_uring_params *params)
{
    memset(params, 0, sizeof(*params));

    /*
     * IORING_SETUP_R_DISABLED: create the ring disabled. Restrictions
     * can be registered only while the ring is disabled; the ring
     * accepts submissions after IORING_REGISTER_ENABLE_RINGS.
     */
    params->flags = IORING_SETUP_R_DISABLED;

    int ring_fd = (int)syscall(__NR_io_uring_setup, sq_entries, params);
    if (ring_fd < 0)
        return -errno;

    /* Build the restriction list */
    struct io_uring_restriction restrictions[] = {
        /* Only allow IORING_OP_READ and IORING_OP_WRITE */
        {
            .opcode     = IORING_RESTRICTION_SQE_OP,
            .sqe_op     = IORING_OP_READ,
        },
        {
            .opcode     = IORING_RESTRICTION_SQE_OP,
            .sqe_op     = IORING_OP_WRITE,
        },
        /* Only allow IOSQE_IO_LINK and IOSQE_ASYNC on any SQE — anything
         * else, including IOSQE_FIXED_FILE and IOSQE_IO_DRAIN, is rejected */
        {
            .opcode             = IORING_RESTRICTION_SQE_FLAGS_ALLOWED,
            .sqe_flags          = IOSQE_IO_LINK | IOSQE_ASYNC,
        },
        /*
         * From Linux 7.0, registration opcodes are restricted only if
         * the list has a REGISTER_OP entry. Once the ring is enabled,
         * IORING_REGISTER_ENABLE_RINGS fails with -EBADFD, so allowing
         * it grants nothing.
         */
        {
            .opcode             = IORING_RESTRICTION_REGISTER_OP,
            .register_op        = IORING_REGISTER_ENABLE_RINGS,
        },
    };

    int ret = uring_register(ring_fd, IORING_REGISTER_RESTRICTIONS,
                              restrictions,
                              sizeof(restrictions) / sizeof(restrictions[0]));
    if (ret < 0) {
        close(ring_fd);
        return ret;
    }

    /* Enable the ring; the restrictions apply from here on. */
    ret = uring_register(ring_fd, IORING_REGISTER_ENABLE_RINGS, NULL, 0);
    if (ret < 0) {
        close(ring_fd);
        return ret;
    }

    /*
     * ring_fd is now enabled and locked: any SQE with an opcode other
     * than READ or WRITE, or with disallowed flags, is rejected (with
     * -EACCES in its CQE once it passes basic validation), and any valid
     * registration opcode other than
     * IORING_REGISTER_ENABLE_RINGS makes io_uring_register() fail
     * with -EACCES. Hand ring_fd to the untrusted
     * component, together with the params the kernel filled in
     * (sq_entries, cq_entries, sq_off, cq_off), which it needs to map
     * the rings.
     */
    return ring_fd;
}
```

Once the ring is enabled with restrictions registered, the kernel checks each SQE against the restriction bitmap in `io_ring_ctx->restrictions` on the hot submission path. An SQE that passes the earlier validation (known opcode, known flags, flags the opcode supports) but uses an opcode the list does not allow, or a flag that is disallowed or missing, completes with `-EACCES` in its CQE. An SQE that fails that validation completes with `-EINVAL` or `-EOPNOTSUPP` instead. A disallowed registration opcode fails the `io_uring_register()` call with `-EACCES`.

## CVEs and kernel hardening

The complexity of the io_uring state machine — cancellation, timeouts, linked requests, fixed buffers, registered credentials — creates a large surface for subtle memory-safety bugs:

**CVE-2022-29582** — use-after-free in io_uring timeout handling (`fs/io_uring.c`, before the 6.0 split into the `io_uring/` directory). `io_flush_timeouts()` assumed that a timeout was not already being triggered or removed or cancelled elsewhere, so it removed the timeout from the list and cancelled it unconditionally. NVD describes it as a use-after-free that a local user can trigger, in a race that "perhaps can only be exploited infrequently". The fix ([`e677edbcabee`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=e677edbcabee849bfdd43f1602bccbecf736a646)) is in mainline 5.18-rc2 and was backported to 5.17.3, 5.16.20, 5.15.34 and 5.10.111. NVD gives it a CVSS v3.1 base score of 7.0 ([CVE record](https://nvd.nist.gov/vuln/detail/CVE-2022-29582)).

**CVE-2023-2598** — missing consecutiveness check in fixed buffer registration's huge-page optimization. When registering a buffer via `IORING_REGISTER_BUFFERS`, the optimization treated a buffer whose pinned pages all came from one folio as consecutive pages of that folio and coalesced them into a single bvec entry. The fix commit says "Pages that are from the same folio do not necessarily need to be consecutive", so the entry gave out-of-bounds access to physical memory beyond the buffer, which NVD describes as enabling full local privilege escalation ([CVE record](https://nvd.nist.gov/vuln/detail/CVE-2023-2598)). The optimization ([`57bebf807e2a`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=57bebf807e2abcf87d96b9de1266104ee2d8fc2f)) came in with 6.3-rc1. The fix ([`776617db78c6`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=776617db78c6d208780e7c69d4d68d1fa82913de)) is in mainline 6.4-rc1 and was backported to 6.3.2, so kernels 6.3.0 and 6.3.1 shipped with the bug. The affected code was in `io_uring/rsrc.c:io_sqe_buffer_register()`.

The two bugs fail differently: CVE-2022-29582 is a race between concurrent timeout paths, and CVE-2023-2598 is a missing check at registration time. Fixes reach stable trees as backports, and the entries above list the stable releases that carry each one.

## Android, ChromeOS, and gVisor

Google's June 2023 post on kCTF ([Learnings from kCTF VRP's 42 Linux kernel exploits submissions](https://security.googleblog.com/2023/06/learnings-from-kctf-vrps-42-linux.html)) reports that "60% of the submissions exploited the io_uring component of the Linux kernel" in the preceding year. It describes io_uring as "still affected by severe vulnerabilities" and as providing "strong exploitation primitives", and says that for these reasons Google considered it in 2023 "safe only for use by trusted components". The post's "Limiting io_uring" list includes:

- **ChromeOS:** "We disabled io_uring (while we explore new ways to sandbox it)."
- **Android:** "Our seccomp-bpf filter ensures that io_uring is unreachable to apps. Future Android releases will use SELinux to limit io_uring access to a select few system processes." AOSP's sepolicy grants io_uring access to some system domains, for example [`fastbootd`](https://android.googlesource.com/platform/system/sepolicy/+/refs/heads/main/private/fastbootd.te) and [`snapuserd`](https://android.googlesource.com/platform/system/sepolicy/+/refs/heads/main/private/snapuserd.te) (as of December 2026).
- **GKE AutoPilot:** "We are investigating disabling io_uring by default."
- "It is disabled on production Google servers."

**gVisor** ships io_uring disabled. `io_uring_setup` and `io_uring_enter` return `ENOSYS` unless the sentry runs with the `--iouring` flag ([`runsc/config/flags.go`](https://github.com/google/gvisor/blob/master/runsc/config/flags.go)), which is described as "TEST ONLY; Enables io_uring syscalls in the sentry. Support is experimental and very limited." With the flag set, the sentry handles only `IORING_OP_NOP` and `IORING_OP_READV` and accepts no setup flags ([`sys_iouring.go`](https://github.com/google/gvisor/blob/master/pkg/sentry/syscalls/linux/sys_iouring.go), [`iouringfs.go`](https://github.com/google/gvisor/blob/master/pkg/sentry/fsimpl/iouringfs/iouringfs.go)). `io_uring_register` always returns `ENOSYS` ([`linux64.go`](https://github.com/google/gvisor/blob/master/pkg/sentry/syscalls/linux/linux64.go)). This describes gVisor's `master` branch in December 2026.

**Linux Security Modules**: SELinux has had an `io_uring` class with `override_creds` and `sqpoll` permissions since Linux 5.16. Later releases added a `cmd` permission and, in 6.15, `allowed`. AppArmor mediates io_uring from 6.7. Policy can deny `sqpoll` (creating the SQPOLL kernel thread) and `override_creds` (using the `personality` field to run operations under alternate credentials).

```
# SELinux: sqpoll is denied unless a rule allows it; this assertion
# fails the policy build if any rule does
neverallow confined_t self:io_uring sqpoll;

# AppArmor: deny credential override
deny io_uring override_creds,
```

## Best practices for production

**Minimize flags**

- Default: omit `IORING_SETUP_SQPOLL` unless polling latency is critical and the process is trusted. SQPOLL spawns a kernel thread that runs with the process's credentials.
- Use `IORING_SETUP_SINGLE_ISSUER` (Linux 6.0+) for any ring submitted to from a single task.
- Use `IORING_SETUP_DEFER_TASKRUN` (Linux 6.1+) alongside `IORING_SETUP_SINGLE_ISSUER` to control when completion processing runs, rather than having it interrupt the submission thread as soon as results are ready. It does not reduce io-wq usage on its own.

**Lock down rings in sandboxed contexts**

Create the ring with `IORING_SETUP_R_DISABLED`, register `IORING_REGISTER_RESTRICTIONS`, then enable it with `IORING_REGISTER_ENABLE_RINGS`, all before handing the ring fd to any untrusted code. Restrict to the minimum set of opcodes the component needs. This limits what a compromised component can ask the ring to do.

**Seccomp policy**

If the process does not need io_uring at all, block `io_uring_setup` in the seccomp filter. If no process on the system needs io_uring, `kernel.io_uring_disabled` (Linux 6.6 and later, system-wide) stops ring creation altogether. If the process creates a ring during initialization and then drops privileges, block `io_uring_setup` after ring creation — this prevents a compromised process from creating additional, unrestricted rings.

**Avoid `personality` (registered credentials) unless necessary**

The `personality` field in an SQE allows operations to run under a pre-registered credential set (`IORING_REGISTER_PERSONALITY`). Include an `IORING_RESTRICTION_REGISTER_OP` entry that leaves out `IORING_REGISTER_PERSONALITY` to prevent registration of new personalities after the ring is set up, and list the SQE opcodes the component needs as well (from Linux 7.0 the two kinds of entry are independent).

**Monitor with audit**

`io_uring_setup` and `io_uring_register` are audited like any other syscall. Since Linux 5.16 the audit subsystem also has an io_uring record type, `AUDIT_URINGOP` (1336), which covers individual operations. A record is written if an `always` audit rule matches (a rule on the io_uring filter list; for an operation that runs inside `io_uring_enter`, a syscall rule that matches that call; a rule on the task list, or a rule on a file the operation touches), or, when at least one audit rule is loaded, if another audit record such as an LSM denial is generated while the operation runs. A rule marked `never` suppresses the record. Opcodes flagged `audit_skip` (in `io_uring/opdef.c` from 6.0), including `IORING_OP_READ`, `IORING_OP_WRITE`, `IORING_OP_SEND` and `IORING_OP_RECV`, produce no record. In environments with auditd or a SIEM ingesting audit logs, rules for these syscalls and records surface unexpected ring creation and the operations that are recorded.

## Further reading

- [Architecture and Rings](io-uring-arch.md) — SQ/CQ layout, SQE/CQE structures
- [Operations and Advanced Features](io-uring-ops.md) — Supported ops, SQPOLL, fixed buffers
- `io_uring/io_uring.c` — core submission path and restriction enforcement
- `io_uring/register.c` — registration of restrictions (Linux 6.8 and later)
- `io_uring/rsrc.c` — fixed buffer registration, CVE-2023-2598 site
- `io_uring/io-wq.c` — worker thread pool implementation
- `include/uapi/linux/io_uring.h` — `IORING_RESTRICTION_*` constants and `struct io_uring_restriction`
- [Auditing io_uring](https://lwn.net/Articles/858023/) — LWN article on adding LSM and audit hooks to io_uring
- [CVE-2022-29582 writeup](https://ruia-ruia.github.io/2022/08/05/CVE-2022-29582-io-uring/) — detailed exploitation analysis
