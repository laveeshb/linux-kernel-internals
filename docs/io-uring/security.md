# io_uring Security and Hardening

> Attack surface, seccomp, CVEs, and production lockdown

## The attack surface

io_uring can execute operations from a kernel worker thread pool called **io-wq**. When an operation cannot complete inline, the kernel first tries to wait for readiness through its poll machinery ([`io_queue_async()`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/io_uring/io_uring.c?h=v7.3#n1610)), which works for files that support polling such as sockets. Otherwise it can queue the request to an io-wq thread (a file open is an example). Buffered reads on some filesystems have a further path that retries from task work ([`io_rw_should_retry()`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/io_uring/rw.c?h=v7.3#n794)). Which path a request takes depends on the opcode, the file and the SQE flags (`IOSQE_ASYNC` sends the request to io-wq without an inline attempt). An io-wq thread runs with the credentials of the submitting task, recorded when the request is queued to io-wq ([`io_prep_async_work()`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/io_uring/io_uring.c?h=v7.3#n361), or of the `personality` the SQE selects) — the same UID, GID and capabilities, and the same open file table ([`create_io_thread()`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/kernel/fork.c?h=v7.3#n2708)) — but it runs **outside the normal syscall path**. With `IORING_SETUP_SQPOLL` the submitting task is the SQPOLL thread, which uses the credentials of the process that created the ring ([`sq_creds`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/io_uring/sqpoll.c?h=v7.3#n221)).

This matters because controls built around the syscall boundary do not see io-wq execution:

- **seccomp filters** are evaluated at syscall entry; io-wq threads perform equivalent operations without making a syscall from userspace
- **audit rules** on a syscall such as `openat` apply to that syscall, and io_uring operations are matched by their own filter list ([`AUDIT_FILTER_URING_EXIT`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/uapi/linux/audit.h?h=v7.3#n181)) (see "Monitor with audit" below for the io_uring-specific record)
- the **personality** field in an SQE allows submitting operations under a *different registered credential* ([`io_init_req()`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/io_uring/io_uring.c?h=v7.3#n1827))

io_uring has been the site of CVEs, two of which are described below.

The gap goes deeper than the io-wq thread pool. seccomp's BPF program runs from a hook in the syscall entry path, before the syscall's number and arguments are dispatched. On architectures that use the generic entry code (x86 among them) that is `__secure_computing()` in [`kernel/entry/common.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/kernel/entry/common.c?h=v6.12#n52) in 6.12 and `__seccomp_permit_syscall()` in [`include/linux/entry-common.h`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/linux/entry-common.h?h=v7.3#n98) in 7.3; the call site has moved between releases. Other architectures call it from their own entry or ptrace code. Work that io-wq performs never passes through that path, so there is no check for it to bypass.

The submission model has the same property, independent of io-wq: `io_uring_enter` lets userspace batch many future operations as binary SQEs in a shared-memory ring, and the kernel consumes them inside that call or, with `IORING_SETUP_SQPOLL`, from a kernel thread. A filter or monitor built around the syscall boundary (seccomp) sees one `io_uring_enter` call for however many operations were batched, with no equivalent point to intercept each operation.

LSM hooks work at the point of object access (for example `security_file_open()`, called from [`do_dentry_open()`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/fs/open.c?h=v7.3#n973) when a file is opened), so they are not tied to the syscall entry path. The io_uring hooks added in Linux 5.16 ([`cdc1404a4046`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=cdc1404a40461faba23c5a5ad40adcc7eecc1580)) cover what those object hooks did not: the commit message describes io_uring's ability to let a request run with credentials other than the submitter's as "a challenge to LSMs". SELinux has `override_creds` and `sqpoll` permissions for that purpose ([5.16 class map](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/security/selinux/include/classmap.h?h=v5.16#n255)), and later releases added `cmd` ([6.0](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/security/selinux/include/classmap.h?h=v6.0#n256)) and `allowed` ([6.15](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/security/selinux/include/classmap.h?h=v6.15#n182), with the [`uring_allowed` hook](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/linux/lsm_hook_defs.h?h=v6.15#n458)).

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

The diagram shows the io-wq path. A request that can complete inline is executed within the `io_uring_enter` call itself, and a seccomp filter on `openat` does not see it either. (From Linux 7.0 the function is named [`do_file_open()`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/io_uring/openclose.c?h=v7.0#n150).)

`IORING_SETUP_SQPOLL` adds a case: a dedicated kernel polling thread drains the SQ ring, so while that thread is awake the process does not need to call `io_uring_enter` (a syscall that *could* be blocked by seccomp) to submit. The thread sleeps after `sq_thread_idle` milliseconds of inactivity ([`sqpoll.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/io_uring/sqpoll.c?h=v7.3#n473)), and waking it takes an `io_uring_enter` call.

Without `IORING_SETUP_SQPOLL` (the default), there is no dedicated polling thread, but a filter still sees only `io_uring_enter`: the operations a call submits are not evaluated as syscalls, wherever they complete.

`IORING_SETUP_SINGLE_ISSUER` ([Linux 6.0](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/uapi/linux/io_uring.h?h=v6.0#n158)) restricts submission to one task ([`tctx.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/io_uring/tctx.c?h=v7.3#n203)), the one that created the ring ([`io_uring.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/io_uring/io_uring.c?h=v7.3#n3063)) or, for a ring created with `IORING_SETUP_R_DISABLED`, the one that enables it ([`register.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/io_uring/register.c?h=v7.3#n283)) (for rings without `IORING_SETUP_SQPOLL`). It does not change what a seccomp filter sees.

The practical consequence: **seccomp alone is not a sufficient sandbox for processes that have access to an io_uring file descriptor**. Google reported limiting io_uring in Android and ChromeOS in 2023, and gVisor ships it disabled (both described below).

## Controls added over time

These mainline additions restrict who can use io_uring or what a ring may do:

| Version | Change |
|---------|--------|
| 5.10 | [`IORING_REGISTER_RESTRICTIONS`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/uapi/linux/io_uring.h?h=v5.10#n272): an allowlist of the opcodes, registration operations and SQE flags a ring may use (see below for how 7.0 changed this) |
| 5.16 | LSM hooks for io_uring ([`cdc1404a4046`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=cdc1404a40461faba23c5a5ad40adcc7eecc1580)); SELinux gains an `io_uring` class with `override_creds` and `sqpoll` permissions ([class map](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/security/selinux/include/classmap.h?h=v5.16#n255)) |
| 6.0 | `IORING_SETUP_SINGLE_ISSUER`: one task may submit SQEs to the ring |
| 6.6 | `kernel.io_uring_disabled` and `kernel.io_uring_group` sysctls (see below) |
| 6.7 | AppArmor mediation of io_uring ([`lsm.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/security/apparmor/lsm.c?h=v6.7#n633)) |
| 6.15 | SELinux `allowed` permission and a `uring_allowed` LSM hook ([hook](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/linux/lsm_hook_defs.h?h=v6.15#n458)) |
| 7.0 | Restrictions for registration opcodes and for SQE opcodes are tracked separately ([`d6406c45f148`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=d6406c45f14842019cfaaba19fe2a76ef9fa831c)); a task can register restrictions of its own (`io_uring_register()` with fd -1); `IORING_REGISTER_BPF_FILTER`: classic BPF programs that run on requests with a given opcode |

The sysctls are checked in `io_uring_setup()` ([`io_uring_allowed()`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/io_uring/io_uring.c?h=v6.6#n4088) in 6.6), so they stop processes from creating new rings and do not affect rings that already exist. A value of 2 stops every process from creating a ring. A value of 1 stops every process except those with `CAP_SYS_ADMIN` and members of the group named by `kernel.io_uring_group`. The default, 0, allows ring creation.

`IORING_SETUP_DEFER_TASKRUN` ([Linux 6.1](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/uapi/linux/io_uring.h?h=v6.1#n166)) is not a restriction. It defers task-work completions until an explicit `io_uring_enter(GETEVENTS)` call, instead of running them as soon as they are ready. It requires `IORING_SETUP_SINGLE_ISSUER` and cannot be combined with `IORING_SETUP_SQPOLL` ([SQPOLL check](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/io_uring/io_uring.c?h=v7.3#n2810), [SINGLE_ISSUER check](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/io_uring/io_uring.c?h=v7.3#n2832)). It lets a submission thread choose when completion processing runs.

## `IORING_REGISTER_RESTRICTIONS`

A trusted component can **lock a ring down** before handing the ring fd to an untrusted component. To restrict a ring, create it disabled (`IORING_SETUP_R_DISABLED`). The component registers restrictions with `IORING_REGISTER_RESTRICTIONS` (`io_uring_register(2)`), which accepts an array of `struct io_uring_restriction` entries ([types](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/uapi/linux/io_uring.h?h=v7.3#n960)), and then enables the ring with `IORING_REGISTER_ENABLE_RINGS`. On a ring that is already enabled, the registration fails with `-EBADFD` ([`io_register_restrictions()`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/io_uring/register.c?h=v7.3#n173)). Only a single registration is allowed per ring ([`-EBUSY`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/io_uring/register.c?h=v7.3#n178)), and restrictions cannot be removed for the lifetime of the ring. From Linux 7.0 a task can also register restrictions for itself by calling `io_uring_register()` with fd -1 ([`io_register_restrictions_task()`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/io_uring/register.c?h=v7.0#n201)). Like a seccomp filter, this needs `no_new_privs` or `CAP_SYS_ADMIN` in the task's user namespace, and the restrictions are copied into rings the task creates afterwards ([`io_uring.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/io_uring/io_uring.c?h=v7.0#n2997)).

Restriction types:

| Type | Effect |
|------|--------|
| `IORING_RESTRICTION_REGISTER_OP` | Allow only the specified `IORING_REGISTER_*` operation |
| `IORING_RESTRICTION_SQE_OP` | Allow only the specified `IORING_OP_*` opcode in SQEs |
| `IORING_RESTRICTION_SQE_FLAGS_ALLOWED` | Mask of SQE flags userspace is allowed to set |
| `IORING_RESTRICTION_SQE_FLAGS_REQUIRED` | Mask of SQE flags that must be set on every SQE |

What a restriction list restricts depends on the release. Up to Linux 6.19 a ring with any restriction registered ([`ctx->restricted`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/io_uring/register.c?h=v6.19#n628)) rejects every registration opcode and every SQE opcode that the list does not allow. From 7.0 the two are tracked separately ([`io_parse_restrictions()`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/io_uring/register.c?h=v7.0#n111)): registration opcodes are restricted only if the list has an `IORING_RESTRICTION_REGISTER_OP` entry and SQE opcodes only if it has an `IORING_RESTRICTION_SQE_OP` or SQE-flags entry. An empty list restricts both. A list should therefore contain both kinds of entry.

Registration of restrictions lives in [`io_uring/register.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/io_uring/register.c?h=v6.8#n159) from Linux 6.8 (it was in [`io_uring/io_uring.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/io_uring/io_uring.c?h=v6.7#n4218) from 6.0 to 6.7). The per-SQE check, `io_check_restriction()`, is called from [`io_uring/io_uring.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/io_uring/io_uring.c?h=v7.3#n1785).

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
         * it grants nothing; the entry makes the list restrict
         * registration opcodes at all.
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
     * than READ or WRITE, or with disallowed flags, is rejected (normally
     * with -EACCES in its CQE), and any valid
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

Once the ring is enabled with restrictions registered, the kernel checks each SQE against the restriction bitmap in `io_ring_ctx->restrictions` on the hot submission path. An SQE that the list rejects completes with `-EACCES` in its CQE. Other validation (unknown opcode or flags) can fail the SQE with a different error, and the order of those checks differs between releases. A disallowed registration opcode fails the `io_uring_register()` call with `-EACCES`.

## CVEs and kernel hardening

Two examples of io_uring CVEs:

**CVE-2022-29582** — use-after-free in io_uring timeout handling (`fs/io_uring.c`, before the 6.0 split into the `io_uring/` directory). `io_flush_timeouts()` assumed that a timeout was not already being triggered or removed or cancelled elsewhere, so it removed the timeout from the list and cancelled it unconditionally. NVD describes it as a use-after-free that a local user can trigger, in a race that "perhaps can only be exploited infrequently". The fix ([`e677edbcabee`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=e677edbcabee849bfdd43f1602bccbecf736a646)) is in mainline 5.18-rc2 and was backported to [5.17.3](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/commit/?id=11cd7959400258beb1dc17c8680055966263f316), [5.16.20](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/commit/?id=d568c13d9d29d3151540a0d1b20c3a1ca801a662), [5.15.34](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/commit/?id=ba7261af2b030ab2c06189be1fc77b273716839f) and [5.10.111](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/commit/?id=2827328e646d0c2d3db1bfcad4b5f5016ce0d643). NVD gives it a CVSS v3.1 base score of 7.0 ([CVE record](https://nvd.nist.gov/vuln/detail/CVE-2022-29582)).

**CVE-2023-2598** — missing consecutiveness check in fixed buffer registration's huge-page optimization. When registering a buffer via `IORING_REGISTER_BUFFERS`, the optimization treated a buffer whose pinned pages all came from one folio as consecutive pages of that folio and coalesced them into a single bvec entry. The fix commit says "Pages that are from the same folio do not necessarily need to be consecutive", so the entry gave out-of-bounds access to physical memory beyond the buffer, which NVD describes as enabling full local privilege escalation ([CVE record](https://nvd.nist.gov/vuln/detail/CVE-2023-2598)). The optimization ([`57bebf807e2a`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=57bebf807e2abcf87d96b9de1266104ee2d8fc2f)) came in with 6.3-rc1. The fix ([`776617db78c6`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=776617db78c6d208780e7c69d4d68d1fa82913de)) is in mainline 6.4-rc1 and was backported to [6.3.2](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/commit/?id=3a0a9211d7d0138d55aecd209b05e6d4a9eec383), so kernels 6.3.0 and 6.3.1 shipped with the bug. The affected code was in `io_uring/rsrc.c:io_sqe_buffer_register()`.

The two bugs fail differently: CVE-2022-29582 is a race between concurrent timeout paths, and CVE-2023-2598 is a missing check at registration time. Fixes reach stable trees as backports, and the entries above list the stable releases that carry each one.

## Android, ChromeOS, and gVisor

Google's June 2023 post on kCTF ([Learnings from kCTF VRP's 42 Linux kernel exploits submissions](https://security.googleblog.com/2023/06/learnings-from-kctf-vrps-42-linux.html)) reports that "60% of the submissions exploited the io_uring component of the Linux kernel" in the preceding year. It describes io_uring as "still affected by severe vulnerabilities" and as providing "strong exploitation primitives", and says that for these reasons Google considered it in 2023 "safe only for use by trusted components". The post's "Limiting io_uring" list includes:

- **ChromeOS:** "We disabled io_uring (while we explore new ways to sandbox it)."
- **Android:** "Our seccomp-bpf filter ensures that io_uring is unreachable to apps. Future Android releases will use SELinux to limit io_uring access to a select few system processes." AOSP's sepolicy grants io_uring access to some system domains, for example [`fastbootd`](https://android.googlesource.com/platform/system/sepolicy/+/4571ddd9440721fec583c906a337de949a77749e/private/fastbootd.te) and [`snapuserd`](https://android.googlesource.com/platform/system/sepolicy/+/4571ddd9440721fec583c906a337de949a77749e/private/snapuserd.te) (at AOSP commit `4571ddd9440721fec583c906a337de949a77749e` of `platform/system/sepolicy`, dated March 2025 and the head of `main` when read in December 2026).
- **GKE AutoPilot:** "We are investigating disabling io_uring by default."
- "It is disabled on production Google servers."

**gVisor** ships io_uring disabled. `io_uring_setup` and `io_uring_enter` return `ENOSYS` unless the sentry runs with the `--iouring` flag ([`runsc/config/flags.go`](https://github.com/google/gvisor/blob/f936acc01627cde94e6d9dfc6f2c3e9d5569b9e3/runsc/config/flags.go)), which is described as "TEST ONLY; Enables io_uring syscalls in the sentry. Support is experimental and very limited." With the flag set, the sentry handles only `IORING_OP_NOP` and `IORING_OP_READV` and accepts no setup flags ([`sys_iouring.go`](https://github.com/google/gvisor/blob/f936acc01627cde94e6d9dfc6f2c3e9d5569b9e3/pkg/sentry/syscalls/linux/sys_iouring.go), [`iouringfs.go`](https://github.com/google/gvisor/blob/f936acc01627cde94e6d9dfc6f2c3e9d5569b9e3/pkg/sentry/fsimpl/iouringfs/iouringfs.go)). `io_uring_register` always returns `ENOSYS` ([`linux64.go`](https://github.com/google/gvisor/blob/f936acc01627cde94e6d9dfc6f2c3e9d5569b9e3/pkg/sentry/syscalls/linux/linux64.go)). This describes gVisor commit `f936acc01627cde94e6d9dfc6f2c3e9d5569b9e3` (`master` in December 2026).

**Linux Security Modules**: SELinux has had an `io_uring` class with `override_creds` and `sqpoll` permissions since Linux 5.16. Later releases added a `cmd` permission and, in 6.15, `allowed`. AppArmor mediates io_uring from 6.7 ([`lsm.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/security/apparmor/lsm.c?h=v6.7#n633)). Policy can deny `sqpoll` (creating the SQPOLL kernel thread, [`security_uring_sqpoll()`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/io_uring/sqpoll.c?h=v7.3#n461)) and `override_creds` (using the `personality` field to run operations under alternate credentials, [`security_uring_override_creds()`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/io_uring/io_uring.c?h=v7.3#n1827)).

An AppArmor profile can deny credential override with a rule of this form ([apparmor.d(5), IO_URING RULE](https://manpages.ubuntu.com/manpages/noble/man5/apparmor.d.5.html)):

```
deny io_uring override_creds,
```

## Best practices for production

**Minimize flags**

- Default: omit `IORING_SETUP_SQPOLL` unless polling latency is critical and the process is trusted. SQPOLL spawns a kernel thread that runs with the process's credentials.
- Use `IORING_SETUP_SINGLE_ISSUER` (Linux 6.0+) for any ring submitted to from a single task.
- Use `IORING_SETUP_DEFER_TASKRUN` (Linux 6.1+) alongside `IORING_SETUP_SINGLE_ISSUER` to control when completion processing runs, rather than having it interrupt the submission thread as soon as results are ready.

**Lock down rings in sandboxed contexts**

Create the ring with `IORING_SETUP_R_DISABLED`, register `IORING_REGISTER_RESTRICTIONS`, then enable it with `IORING_REGISTER_ENABLE_RINGS`, all before handing the ring fd to any untrusted code. Restrict to the minimum set of opcodes the component needs. This limits what a compromised component can ask the ring to do.

**Seccomp policy**

If the process does not need io_uring at all, block `io_uring_setup` in the seccomp filter. If no process on the system needs io_uring, setting `kernel.io_uring_disabled` to 2 (Linux 6.6 and later, system-wide) stops ring creation altogether. If the process creates a ring during initialization and then drops privileges, block `io_uring_setup` after ring creation — this prevents a compromised process from creating additional, unrestricted rings.

**Avoid `personality` (registered credentials) unless necessary**

The `personality` field in an SQE allows operations to run under a pre-registered credential set (`IORING_REGISTER_PERSONALITY`). Include an `IORING_RESTRICTION_REGISTER_OP` entry that leaves out `IORING_REGISTER_PERSONALITY` to prevent registration of new personalities after the ring is set up, and list the SQE opcodes the component needs as well (from Linux 7.0 the two kinds of entry are independent).

**Monitor with audit**

`io_uring_setup` and `io_uring_register` are audited like any other syscall ([`__audit_syscall_entry()`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/kernel/auditsc.c?h=v7.3#n1986)). Since Linux 5.16 the audit subsystem also has an io_uring record type, [`AUDIT_URINGOP` (1336)](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/uapi/linux/audit.h?h=v5.16#n121), which covers individual operations. Whether a record is written depends on the audit rules that are loaded ([`__audit_uring_exit()`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/kernel/auditsc.c?h=v7.3#n1912)). Opcodes flagged `audit_skip` (in [`fs/io_uring.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/fs/io_uring.c?h=v5.16#n918) in 5.16 to 5.19 and [`io_uring/opdef.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/io_uring/opdef.c?h=v6.0#n51) from 6.0), including `IORING_OP_READ`, `IORING_OP_WRITE`, `IORING_OP_SEND` and `IORING_OP_RECV`, produce no record. In environments with auditd or a SIEM ingesting audit logs, rules for `io_uring_setup` and `io_uring_register` surface unexpected ring creation.

## Further reading

- [Architecture and Rings](io-uring-arch.md) — SQ/CQ layout, SQE/CQE structures
- [Operations and Advanced Features](io-uring-ops.md) — Supported ops, SQPOLL, fixed buffers
- `io_uring/io_uring.c` — core submission path
- `io_uring/register.c` — registration of restrictions (Linux 6.8 and later)
- `io_uring/rsrc.c` — fixed buffer registration, CVE-2023-2598 site
- `io_uring/io-wq.c` — worker thread pool implementation
- `include/uapi/linux/io_uring.h` — `IORING_RESTRICTION_*` constants and `struct io_uring_restriction`
- [Auditing io_uring](https://lwn.net/Articles/858023/) — LWN article on adding LSM and audit hooks to io_uring
- [CVE-2022-29582 writeup](https://ruia-ruia.github.io/2022/08/05/CVE-2022-29582-io-uring/) — detailed exploitation analysis
