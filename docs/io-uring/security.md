# io_uring Security and Hardening

> Attack surface, seccomp bypass, CVEs, and production lockdown

## The attack surface

io_uring executes async operations from a kernel worker thread pool called **io-wq**. When an operation cannot complete inline (blocking read, file open, etc.), the kernel queues it to an io-wq thread. That thread runs with the credentials of the submitting task — the same UID, GID, capabilities, and open file table — but it runs **outside the normal syscall path**.

This matters because every kernel security hook designed around the syscall boundary becomes irrelevant for io-wq execution:

- **seccomp filters** are evaluated at syscall entry; io-wq threads perform equivalent operations without making a syscall from userspace
- **ptrace**-based sandboxes observe system calls; io-wq work is invisible to them
- **audit rules** keyed on syscall numbers may not fire for async paths
- the **personality** field in an SQE allows submitting operations under a *different registered credential*, which is a legitimate feature but widens the attack surface considerably

The io-wq path through `io_uring/io-wq.c` and the core submission machinery in `io_uring/io_uring.c` form a large, complex state machine. Subtle lifetime bugs and type confusions in that state machine have been the source of several privilege-escalation CVEs.

The gap goes deeper than the io-wq thread pool. seccomp's BPF program runs from a hook in the syscall entry path, before the syscall's number and arguments are dispatched. On architectures that use the generic entry code (x86 among them) that is `__secure_computing()` in [`kernel/entry/common.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/kernel/entry/common.c?h=v6.12#n52); some architectures, such as arm64, call `secure_computing()` from their own ptrace code. Work that io-wq performs never passes through that path, so there is no check for it to bypass.

The submission model has the same property, independent of io-wq: `io_uring_enter` lets userspace batch many future operations as binary SQEs in a shared-memory ring, and the kernel consumes them asynchronously. A filter or monitor built around the syscall boundary (seccomp, ptrace) sees one `io_uring_enter` call for however many operations were batched, with no equivalent point to intercept each operation.

LSM hooks work at the point of object access (opening a file, a socket operation), so they still apply to work an io-wq thread performs. The io_uring hooks added in Linux 5.16 ([`cdc1404a4046`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=cdc1404a40461faba23c5a5ad40adcc7eecc1580)) cover what those object hooks did not: the commit message describes io_uring's ability to let a request run with credentials other than the submitter's as "a challenge to LSMs". SELinux has `override_creds` and `sqpoll` permissions for that purpose.

`IORING_REGISTER_RESTRICTIONS` fills a narrower gap: an allowlist that a trusted component applies before handing a ring to untrusted code, independent of whichever LSM (if any) is active. Linux 7.0 adds a per-request filter as well: `IORING_REGISTER_BPF_FILTER` registers BPF programs that io_uring runs on each request (see [`io_uring/bpf_filter.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/io_uring/bpf_filter.c?h=v7.0#n57)).

## seccomp and io_uring

A process can install a strict seccomp filter that allows almost no syscalls, then use io_uring to perform those same operations asynchronously. The kernel does not re-evaluate the submitting process's seccomp policy when an io-wq thread executes the work. A filter sees only the `io_uring_enter` call, not the operations it submits, whether a request completes inline in that call or in an io-wq thread.

```
Userspace (seccomp: deny openat) ──► io_uring_enter ──► SQE: IORING_OP_OPENAT
                                                              │
                                          ┌───────────────────┘
                                          │  io-wq thread
                                          │  (no seccomp check)
                                          ▼
                                      do_filp_open()   ← opens the file
```

`IORING_SETUP_SQPOLL` makes this worse: a dedicated kernel polling thread drains the SQ ring continuously, so the process does not even need to call `io_uring_enter` (a syscall that *could* be blocked by seccomp) after the ring is set up.

Without `IORING_SETUP_SQPOLL` (the default), there is no dedicated polling thread, but a filter still sees only `io_uring_enter`: the operations a call submits are not evaluated as syscalls, whether they complete inline or in an io-wq thread.

`IORING_SETUP_SINGLE_ISSUER` (Linux 6.0) restricts submission to one task, the one that created the ring or, for a ring created with `IORING_SETUP_R_DISABLED`, the one that enables it. It does not change the seccomp bypass property.

The practical consequence: **seccomp alone is not a sufficient sandbox for processes that have access to an io_uring file descriptor**. Google limits io_uring in Android and ChromeOS, and gVisor ships it disabled (see below).

## Controls added over time

These mainline additions restrict who can use io_uring or what a ring may do:

| Version | Change |
|---------|--------|
| 5.10 | `IORING_REGISTER_RESTRICTIONS`: an allowlist of the opcodes, registration operations and SQE flags a ring may use |
| 5.16 | LSM hooks for io_uring ([`cdc1404a4046`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=cdc1404a40461faba23c5a5ad40adcc7eecc1580)); SELinux gains an `io_uring` class with `override_creds` and `sqpoll` permissions |
| 6.0 | `IORING_SETUP_SINGLE_ISSUER`: one task may submit SQEs to the ring |
| 6.6 | `kernel.io_uring_disabled` and `kernel.io_uring_group` sysctls (see below) |
| 6.7 | AppArmor mediation of io_uring |
| 6.15 | SELinux `allowed` permission and a `uring_allowed` LSM hook |
| 7.0 | `IORING_REGISTER_BPF_FILTER`: BPF programs that run on each request |

The sysctls are checked in `io_uring_setup()` ([`io_uring_allowed()`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/io_uring/io_uring.c?h=v6.6#n4088) in 6.6). A value of 2 disables io_uring for every process. A value of 1 disables it except for processes with `CAP_SYS_ADMIN` and members of the group named by `kernel.io_uring_group`. The default, 0, leaves it enabled.

`IORING_SETUP_DEFER_TASKRUN` (Linux 6.1) is not a restriction. It defers task-work completions until an explicit `io_uring_enter(GETEVENTS)` call, instead of running them as soon as they are ready. It requires `IORING_SETUP_SINGLE_ISSUER` and cannot be combined with `IORING_SETUP_SQPOLL`. It is useful for latency-sensitive submission threads that want to control when completion processing happens, and it does not change io-wq usage: blocking operations that cannot complete inline are still offloaded to io-wq threads.

## `IORING_REGISTER_RESTRICTIONS`

A trusted component can **lock a ring down** before handing the ring fd to an untrusted component. The ring must be created disabled (`IORING_SETUP_R_DISABLED`). The component registers restrictions with `IORING_REGISTER_RESTRICTIONS` (`io_uring_register(2)`), which accepts an array of `struct io_uring_restriction` entries, and then enables the ring with `IORING_REGISTER_ENABLE_RINGS`. On a ring that is already enabled, the registration fails with `-EBADFD` ([`io_register_restrictions()`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/io_uring/register.c?h=v7.3#n173)). Only a single registration is allowed, and restrictions cannot be removed for the lifetime of the ring.

Restriction types:

| Type | Effect |
|------|--------|
| `IORING_RESTRICTION_REGISTER_OP` | Allow only the specified `IORING_REGISTER_*` operation |
| `IORING_RESTRICTION_SQE_OP` | Allow only the specified `IORING_OP_*` opcode in SQEs |
| `IORING_RESTRICTION_SQE_FLAGS_ALLOWED` | Mask of SQE flags userspace is allowed to set |
| `IORING_RESTRICTION_SQE_FLAGS_REQUIRED` | Mask of SQE flags that must be set on every SQE |

Registration of restrictions lives in `io_uring/register.c` (in `io_uring/io_uring.c` before Linux 6.8). The per-SQE check, `io_check_restriction()`, is in `io_uring/io_uring.c`.

### Example: handing a restricted ring to an untrusted component

```c
#include <linux/io_uring.h>
#include <sys/syscall.h>
#include <unistd.h>
#include <string.h>
#include <stdint.h>

/* Wrapper — liburing provides io_uring_register() but this shows the raw call */
static int uring_register(int ring_fd, unsigned opcode, void *arg, unsigned nr_args)
{
    return (int)syscall(__NR_io_uring_register, ring_fd, opcode, arg, nr_args);
}

int setup_restricted_ring(unsigned sq_entries)
{
    struct io_uring_params params;
    memset(&params, 0, sizeof(params));

    /*
     * IORING_SETUP_R_DISABLED: create the ring disabled. Restrictions
     * can be registered only while the ring is disabled; the ring
     * accepts submissions after IORING_REGISTER_ENABLE_RINGS.
     */
    params.flags = IORING_SETUP_R_DISABLED;

    int ring_fd = (int)syscall(__NR_io_uring_setup, sq_entries, &params);
    if (ring_fd < 0)
        return ring_fd;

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
     * than READ or WRITE, or with disallowed flags, is rejected with
     * -EACCES. Hand ring_fd to the untrusted component.
     */
    return ring_fd;
}
```

Once the ring is enabled with restrictions registered, the kernel checks each SQE against the restriction bitmap in `io_ring_ctx->restrictions` on the hot submission path. Attempts to use a disallowed opcode or flag return `-EACCES`.

## CVEs and kernel hardening

The complexity of the io_uring state machine — cancellation, timeouts, linked requests, fixed buffers, registered credentials — creates a large surface for subtle memory-safety bugs:

**CVE-2022-29582** — use-after-free in io_uring timeout handling (`fs/io_uring.c`, before the 6.0 split into the `io_uring/` directory). `io_flush_timeouts()` assumed that a timeout was not already being triggered or removed or cancelled elsewhere, so it removed the timeout from the list and cancelled it unconditionally. A local attacker could use the race to escalate privileges. The fix ([`e677edbcabee`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=e677edbcabee849bfdd43f1602bccbecf736a646)) is in mainline 5.18-rc2 and was backported to 5.17.3, 5.16.20, 5.15.34 and 5.10.111. NVD gives it a CVSS v3.1 base score of 7.0 ([CVE record](https://nvd.nist.gov/vuln/detail/CVE-2022-29582)).

**CVE-2023-2598** — missing consecutiveness check in fixed buffer registration's huge-page optimization. When registering a buffer via `IORING_REGISTER_BUFFERS`, the optimisation treated a buffer whose pinned pages all came from one folio as consecutive pages of that folio and coalesced them into a single bvec entry. Pages from the same folio do not have to be consecutive (userspace can, for example, map the same page repeatedly), so the entry gave out-of-bounds access to physical memory beyond the buffer. The optimisation ([`57bebf807e2a`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=57bebf807e2abcf87d96b9de1266104ee2d8fc2f)) came in with 6.3-rc1. The fix ([`776617db78c6`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=776617db78c6d208780e7c69d4d68d1fa82913de)) is in mainline 6.4-rc1 and was backported to 6.3.2, so kernels 6.3.0 and 6.3.1 shipped with the bug. The affected code was in `io_uring/rsrc.c:io_sqe_buffer_register()`.

**General pattern**: most io_uring CVEs share the same shape — a refcount, lifetime, or size calculation goes wrong in the async teardown path, turning a freed object into an exploitable primitive. The combination of multiple io-wq threads, user-controlled lifetimes, and shared kernel objects is inherently difficult to reason about.

Staying on a recent kernel is the most effective mitigation. The io_uring subsystem receives security fixes backported to stable trees, but only for a limited window.

## Android, ChromeOS, and gVisor

Google's June 2023 post on kCTF ([Learnings from kCTF VRP's 42 Linux kernel exploits submissions](https://security.googleblog.com/2023/06/learnings-from-kctf-vrps-42-linux.html)) reports that "60% of the submissions exploited the io_uring component of the Linux kernel" in the preceding year. It describes io_uring as "still affected by severe vulnerabilities" and as providing "strong exploitation primitives", and says that for these reasons Google currently considers it "safe only for use by trusted components". It then lists what Google did:

- **ChromeOS:** "We disabled io_uring (while we explore new ways to sandbox it)."
- **Android:** "Our seccomp-bpf filter ensures that io_uring is unreachable to apps. Future Android releases will use SELinux to limit io_uring access to a select few system processes." AOSP's sepolicy grants io_uring access to some system domains, for example `fastbootd` and `snapuserd`.

**gVisor** ships io_uring disabled. `io_uring_setup` and `io_uring_enter` return `ENOSYS` unless the sentry runs with the `--iouring` flag, which is described as "TEST ONLY; Enables io_uring syscalls in the sentry. Support is experimental and very limited." With the flag set, the sentry handles only `IORING_OP_NOP` and `IORING_OP_READV` and accepts no setup flags. `io_uring_register` always returns `ENOSYS`. (Checked against gVisor's `master` branch.)

**Linux Security Modules**: SELinux has an `io_uring` class with `override_creds` and `sqpoll` permissions since Linux 5.16, and an `allowed` permission since 6.15. AppArmor mediates io_uring from 6.7. Policy can deny `sqpoll` (creating the SQPOLL kernel thread) and `override_creds` (using the `personality` field to run operations under alternate credentials).

```
# SELinux: sqpoll is denied unless a rule allows it; this assertion
# fails the policy build if any rule does
neverallow confined_t self:io_uring sqpoll;

# AppArmor: deny credential override
deny io_uring override_creds,
```

## Best practices for production

**Minimize flags**

- Default: omit `IORING_SETUP_SQPOLL` unless polling latency is critical and the process is trusted. SQPOLL spawns a kernel thread that runs continuously with the process's credentials.
- Use `IORING_SETUP_SINGLE_ISSUER` (Linux 6.0+) for any ring submitted to from a single task.
- Use `IORING_SETUP_DEFER_TASKRUN` (Linux 6.1+) alongside `IORING_SETUP_SINGLE_ISSUER` to control when completion processing runs, rather than having it interrupt the submission thread as soon as results are ready. It does not reduce io-wq usage on its own.

**Lock down rings in sandboxed contexts**

Create the ring with `IORING_SETUP_R_DISABLED`, register `IORING_REGISTER_RESTRICTIONS`, then enable it with `IORING_REGISTER_ENABLE_RINGS`, all before handing the ring fd to any untrusted code. Restrict to the minimum set of opcodes the component needs. This limits the blast radius of a compromised component even if the kernel has an unpatched vulnerability.

**Seccomp policy**

If the process does not need io_uring at all, block `io_uring_setup` in the seccomp filter (or, on Linux 6.6 and later, set `kernel.io_uring_disabled`). If the process creates a ring during initialization and then drops privileges, block `io_uring_setup` after ring creation — this prevents a compromised process from creating additional, unrestricted rings.

**Avoid `personality` (registered credentials) unless necessary**

The `personality` field in an SQE allows operations to run under a pre-registered credential set (`IORING_REGISTER_PERSONALITY`). This is a powerful feature that is easy to misuse. Restrict its use with `IORING_RESTRICTION_REGISTER_OP` to prevent registration of new personalities after the ring is set up.

**Monitor with audit**

The kernel audit subsystem emits records for `io_uring_setup` and `io_uring_register`. In environments with auditd or a SIEM ingesting audit logs, rules on these event types surface unexpected ring creation or capability registration.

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
