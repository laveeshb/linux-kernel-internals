# io_uring vs epoll

> When to replace your event loop, when to keep it, and how to migrate

## The problem both solve

Modern servers need to wait on many file descriptors at once without spinning
or blocking. The naive approach — one thread per connection — needs a
stack per connection and a context switch per wakeup.

The Unix answer has evolved through several interfaces:

| Interface | Introduced | Mechanism | Scalability limit |
|-----------|-----------|-----------|-------------------|
| `select(2)` | — | bitmaps ([`core_sys_select()`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/fs/select.c?h=v7.3#n621)) | 1024 fd cap with the standard `fd_set` ([`__FD_SETSIZE`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/uapi/linux/posix_types.h?h=v7.3#n23)) |
| `poll(2)` | — | walks the `pollfd[]` array ([`do_poll()`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/fs/select.c?h=v7.3#n883)) | visits all N entries on each call |
| `epoll(7)` | — | red-black tree ([`rbr`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/fs/eventpoll.c?h=v7.3#n320)) + ready list ([`rdllist`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/fs/eventpoll.c?h=v7.3#n311)) | `epoll_wait` returns entries from the ready list ([`ep_send_events()`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/fs/eventpoll.c?h=v7.3#n2128)) |
| `io_uring` | [Linux 5.1](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/fs/io_uring.c?h=v5.1) (`fs/io_uring.c` is absent in 5.0) | shared-memory rings | — |

`epoll` solved the scalability problem for **network sockets**: the kernel
tracks interest in a red-black tree and pushes ready fds into a linked list
that `epoll_wait` drains.

The gaps that remained:

- Files without a poll method cannot be added to an epoll instance, which
  includes regular files on [ext4](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/fs/ext4/file.c?h=v7.3#n1035), [XFS](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/fs/xfs/xfs_file.c?h=v7.3#n2157) and [btrfs](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/fs/btrfs/file.c?h=v7.3#n3819) (their `file_operations` have no `.poll` for regular files). `epoll_ctl(EPOLL_CTL_ADD)`
  returns -1 with `errno` set to `EPERM` for them, so reading such a file means
  a blocking `read()` or a thread pool.
- Every operation still needs at least one syscall: `epoll_ctl` to register,
  `epoll_wait` to block, then `read`/`write`/`accept` to do the I/O.
- No way to batch submissions or results across heterogeneous operation types.
- No kernel-side submission polling and no integrated timers. epoll has a
  separate busy-poll mode (since Linux [4.12](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/fs/eventpoll.c?h=v4.12#n408), when built with `CONFIG_NET_RX_BUSY_POLL`, with per-instance parameters through [`EPIOCSPARAMS`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/uapi/linux/eventpoll.h?h=v6.9#n98) since 6.9), and zero-copy send is a separate
  mechanism ([`MSG_ZEROCOPY`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/net/ipv4/tcp.c?h=v7.3#n1140)).

`io_uring` adds a single unified submission/completion interface that covers
network I/O, file I/O, timers, and cancellation. Under SQPOLL, userspace
submits work by writing to shared memory, with no syscall while the SQPOLL
thread is awake.

---

## epoll internals

### Setup

```c
/* Create an epoll instance (flags: EPOLL_CLOEXEC or 0) */
int epfd = epoll_create1(EPOLL_CLOEXEC);

struct epoll_event ev = {
    .events  = EPOLLIN | EPOLLET,  /* edge-triggered read interest */
    .data.fd = client_fd,
};
epoll_ctl(epfd, EPOLL_CTL_ADD, client_fd, &ev);
```

```c
/* Block until events arrive (or timeout_ms elapses) */
struct epoll_event events[MAX_EVENTS];
int n = epoll_wait(epfd, events, MAX_EVENTS, timeout_ms);
for (int i = 0; i < n; i++) {
    handle_fd(events[i].data.fd, events[i].events);
}
```

### Kernel data structures

```
epoll instance (struct eventpoll)
  ├─ rbr: red-black tree
  │    Each node is a struct epitem (one per registered fd)
  │    epoll_ctl ADD inserts into the tree (ep_rbtree_insert)
  │
  └─ rdllist: doubly-linked ready list
       When a registered file becomes ready, its wait-queue callback
       (ep_poll_callback) puts the epitem on rdllist.
       epoll_wait drains rdllist into the userspace events[] array.
```

`epoll_wait` copies events from the ready list ([`ep_send_events()`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/fs/eventpoll.c?h=v7.3#n2128)) and does not walk every registered fd, so its work
grows with the number of ready fds and not with the number registered.

### Edge-triggered vs level-triggered

- **Level-triggered (default):** an fd that was returned stays on the ready list, so `epoll_wait` returns it again while it is still ready ([`ep_send_events()`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/fs/eventpoll.c?h=v7.3#n2114)).
- **Edge-triggered (`EPOLLET`):** fires only on *state change* (new data
  arrival). Userspace must drain the fd completely with non-blocking reads.

### EPOLLONESHOT

`EPOLLONESHOT` disables the fd after one event. Userspace must re-arm with
`EPOLL_CTL_MOD` after processing. After one event `EPOLLONESHOT` clears the event mask, which leaves the descriptor disabled until the next `EPOLL_CTL_MOD` ([`ep_send_events()`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/fs/eventpoll.c?h=v7.3#n2112), [`ep_poll_callback()`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/fs/eventpoll.c?h=v7.3#n1507)).

```c
ev.events = EPOLLIN | EPOLLONESHOT;
epoll_ctl(epfd, EPOLL_CTL_MOD, fd, &ev);  /* re-arm after handling */
```

---

## Where epoll falls short

### Regular files

```c
/* Fails on ext4, XFS and btrfs: no poll method */
ev.events = EPOLLIN;
int ret = epoll_ctl(epfd, EPOLL_CTL_ADD, open("big_file", O_RDONLY), &ev);
/* ret == -1, errno == EPERM */
```

`epoll_ctl(EPOLL_CTL_ADD)` fails with `EPERM` when the file has no poll method
([`fs/eventpoll.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/fs/eventpoll.c?h=v7.3#n2651)). Common filesystems
such as ext4, XFS and btrfs define none for regular files, so epoll cannot express "wake me when
this disk read is done." The actual I/O happens synchronously in a `read()`
call, which can block.

### Syscall cost per batch

An unbatched request can involve these calls:

```
epoll_wait()          — syscall 1: block/wait
read() / recv()       — syscall 2: get data
write() / send()      — syscall 3: send response
epoll_ctl(MOD/ADD)    — syscall 4: re-arm if EPOLLONESHOT
```

At 100 K requests per second, that is 400 K syscalls per second if each
request makes the four calls above and nothing is batched. Each syscall crosses
the user/kernel boundary, and the cost of that crossing depends on the CPU and
its mitigations.

### No submission batching

`epoll_ctl` takes one fd at a time. Registering 1000 fds on startup means
1000 individual syscalls.

### No integrated timers

Timeouts require a separate `timerfd_create` + `EPOLL_CTL_ADD` or the
`epoll_wait` timeout argument, which is a per-call timeout and not a
deadline on an individual operation.

### No cancellation

There is no operation that cancels an individual `epoll_wait` call: it returns
when an event arrives, the timeout expires or a signal interrupts it, in which case it returns `-EINTR` ([`ep_poll()`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/fs/eventpoll.c?h=v7.3#n2301)).

---

## io_uring's unified model

io_uring presents one ring for *all* asynchronous operations. The same
submission path handles:

```
Network:  IORING_OP_ACCEPT, IORING_OP_RECV, IORING_OP_SEND
Files:    IORING_OP_READ, IORING_OP_WRITE, IORING_OP_FSYNC
Poll:     IORING_OP_POLL_ADD, IORING_OP_POLL_REMOVE
Timers:   IORING_OP_TIMEOUT, IORING_OP_TIMEOUT_REMOVE
Other:    IORING_OP_CONNECT, IORING_OP_OPENAT, IORING_OP_CLOSE,
          IORING_OP_STATX, IORING_OP_SPLICE, IORING_OP_SEND_ZC
```

### IORING_OP_POLL_ADD — replacing epoll_wait

```c
struct io_uring_sqe *sqe = io_uring_get_sqe(&ring);
io_uring_prep_poll_add(sqe, fd, POLLIN);
sqe->user_data = (uintptr_t)conn;  /* context pointer */
io_uring_submit(&ring);

/* Later, harvest completions */
struct io_uring_cqe *cqe;
io_uring_wait_cqe(&ring, &cqe);
if (cqe->res >= 0 && (cqe->res & POLLIN)) {
    handle_readable((struct conn *)cqe->user_data);
}
io_uring_cqe_seen(&ring, cqe);
```

One-shot by default. Re-submit the SQE to re-arm, just like `EPOLLONESHOT`.

### IORING_POLL_ADD_MULTI — persistent fd monitoring

```c
sqe->len = IORING_POLL_ADD_MULTI;  /* multishot: don't auto-cancel */
```

With `IORING_POLL_ADD_MULTI`, a single submission keeps generating CQEs every
time the fd becomes ready, without re-arming. In 7.3 the request is edge-triggered for later events (the level flag first appears in 6.0). At submission the kernel polls once. If the fd is already ready, a one-shot poll completes immediately, while a multishot poll posts a CQE with `IORING_CQE_F_MORE` and stays armed ([`__io_arm_poll_handler()`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/io_uring/poll.c?h=v7.3#n553), [`io_poll_add()`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/io_uring/poll.c?h=v7.3#n901)):
[`io_poll_parse_events()`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/io_uring/poll.c?h=v7.3#n849) adds `EPOLLET` unless
`IORING_POLL_ADD_LEVEL` is set, and `IORING_OP_POLL_ADD` rejects that flag with
`-EINVAL` ([`io_poll_add_prep()`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/io_uring/poll.c?h=v7.3#n892)).
Cancel with `IORING_OP_POLL_REMOVE`.

```c
/* Cancel a multishot poll */
struct io_uring_sqe *sqe = io_uring_get_sqe(&ring);
io_uring_prep_poll_remove(sqe, user_data_tag);
io_uring_submit(&ring);
```

### Pipelining: CONNECT + SEND in one ring

With linked SQEs (`IOSQE_IO_LINK`), a chain of operations completes in order
without returning to userspace between steps:

```c
/* SQE 0: connect; IOSQE_IO_LINK makes SQE 1 wait for it */
sqe = io_uring_get_sqe(&ring);
io_uring_prep_connect(sqe, sock_fd, (struct sockaddr *)&addr, sizeof(addr));
sqe->flags |= IOSQE_IO_LINK;
sqe->user_data = TAG_CONNECT;

/* SQE 1: send; runs only if the connect succeeded, and is
   cancelled with -ECANCELED otherwise (see IOSQE_IO_LINK in
   io_uring_enter(2)) */
sqe = io_uring_get_sqe(&ring);
io_uring_prep_send(sqe, sock_fd, request, request_len, 0);
sqe->user_data = TAG_SEND;

io_uring_submit(&ring);
```

### File I/O without a separate thread pool

```c
/* Regular file read — submitted through the ring, not O_NONBLOCK faking */
sqe = io_uring_get_sqe(&ring);
io_uring_prep_read(sqe, file_fd, buf, 4096, offset);
sqe->user_data = TAG_FILE_READ;
io_uring_submit(&ring);
/* A file on ext4, XFS or btrfs cannot be added to epoll (epoll_ctl fails
   with EPERM), so a plain read() here can block the calling thread.
   io_uring completes the read inline if it can and otherwise
   normally finishes it asynchronously, without the submitter waiting. */
```

---

## Feature comparison

| Feature | epoll | io_uring |
|---------|-------|---------|
| Network socket readiness | Yes | Yes (`IORING_OP_POLL_ADD`) |
| Network socket I/O | Via `recv`/`send` after event | `IORING_OP_RECV` / `IORING_OP_SEND` |
| Regular file I/O | Not on files without a poll method, such as ext4, XFS and btrfs (`epoll_ctl` fails with `EPERM`) | Yes (`IORING_OP_READ` / `IORING_OP_WRITE`) |
| Zero-copy send | Separate mechanism (`MSG_ZEROCOPY`) | Yes (`IORING_OP_SEND_ZC`, kernel ≥ 6.0) |
| Kernel-side submission polling | No (busy-poll mode is separate) | Yes (`IORING_SETUP_SQPOLL`) |
| Batched submission | No (one fd per `epoll_ctl`) | Yes (fill ring, one submit) |
| Batched completion harvest | Yes (`epoll_wait` returns N) | Yes (drain CQ ring) |
| Linked/chained operations | No | Yes (`IOSQE_IO_LINK`, `IOSQE_IO_HARDLINK`) |
| Multishot (persistent) | Yes (a registration persists unless `EPOLLONESHOT` is set) | Yes (`IORING_POLL_ADD_MULTI`, multishot accept/recv) |
| Integrated timeouts | No (`timerfd` workaround) | Yes (`IORING_OP_TIMEOUT`, timeout-linked ops) |
| Cancellation | No | Yes (`IORING_OP_ASYNC_CANCEL`) |
| Fixed buffers / registered fds | No | Yes (`IORING_REGISTER_BUFFERS` / `IORING_REGISTER_FILES`) |

---

## Syscall overhead

### epoll path (per request, echo server example)

```
Client sends data:
  1. epoll_wait()             ← wake on EPOLLIN
  2. recv(fd, buf, len, 0)    ← read data
  3. send(fd, buf, len, 0)    ← write response
  [4. epoll_ctl(MOD, ...)     ← re-arm if EPOLLONESHOT]

= up to 3–4 syscalls per request when nothing is batched
```

### io_uring path (without SQPOLL)

```
Client sends data:
  1. io_uring_enter()         ← submit the SQEs for N connections (RECV, or the
                                 SEND for a RECV that just completed) and wait
                                 for CQEs (or io_uring_submit + io_uring_wait_cqe)

= 1 syscall per batch of N SQEs, not per request
```

### io_uring path (with SQPOLL)

```
Client sends data:
  (no syscall — kernel SQPOLL thread sees new SQEs in shared memory)
  Completions appear in CQ ring
  Userspace reads CQ ring directly

= no syscall while the SQPOLL thread is awake
  (io_uring_enter is needed to wake it, or to block waiting for completions)
```

### Where the syscall savings come from

These follow from the design. They are not measurements, and the size of the
effect depends on the workload, kernel version and CPU mitigations.

- An epoll server makes an `epoll_wait` call per batch of ready fds, plus a
  `read` or `write` syscall per operation. Operations submitted together to
  io_uring share the cost of one `io_uring_enter` call.
- Batching submissions — filling the SQ ring before a single
  `io_uring_enter` call — amortizes the fixed per-syscall cost across many
  operations.
- With SQPOLL, a kernel thread picks up new SQEs, so a busy ring needs no
  `io_uring_enter` call to submit. After the thread has been idle for
  `sq_thread_idle` it sleeps, and the application then checks
  `IORING_SQ_NEED_WAKEUP` and calls `io_uring_enter` to wake it.
- Zero-copy send (`IORING_OP_SEND_ZC`) can avoid copying the user buffer into
  the kernel on send.

---

## Side-by-side: echo server

### epoll version

```c
#define _GNU_SOURCE  /* for accept4() */
#include <sys/epoll.h>
#include <sys/socket.h>
#include <netinet/in.h>
#include <unistd.h>
#include <errno.h>

#define MAX_EVENTS 64
#define BUF_SIZE   4096

int main(void) {
    int listen_fd = socket(AF_INET, SOCK_STREAM | SOCK_NONBLOCK | SOCK_CLOEXEC, 0);
    int opt = 1;
    setsockopt(listen_fd, SOL_SOCKET, SO_REUSEADDR, &opt, sizeof(opt));

    struct sockaddr_in addr = {
        .sin_family = AF_INET,
        .sin_port   = htons(8080),
        .sin_addr   = { .s_addr = INADDR_ANY },
    };
    bind(listen_fd, (struct sockaddr *)&addr, sizeof(addr));
    listen(listen_fd, 128);

    int epfd = epoll_create1(EPOLL_CLOEXEC);

    /* Register listen socket */
    struct epoll_event ev = { .events = EPOLLIN, .data.fd = listen_fd };
    epoll_ctl(epfd, EPOLL_CTL_ADD, listen_fd, &ev);

    struct epoll_event events[MAX_EVENTS];
    char buf[BUF_SIZE];

    for (;;) {
        int n = epoll_wait(epfd, events, MAX_EVENTS, -1); /* syscall 1 */
        for (int i = 0; i < n; i++) {
            int fd = events[i].data.fd;

            if (fd == listen_fd) {
                /* Accept new connection */
                int conn = accept4(listen_fd, NULL, NULL,
                                   SOCK_NONBLOCK | SOCK_CLOEXEC); /* syscall 2 */
                ev.events  = EPOLLIN | EPOLLET;
                ev.data.fd = conn;
                epoll_ctl(epfd, EPOLL_CTL_ADD, conn, &ev); /* syscall 3 */
            } else {
                /* Read and echo */
                ssize_t r;
                while ((r = recv(fd, buf, sizeof(buf), 0)) > 0) { /* syscall 4 */
                    send(fd, buf, r, 0);                           /* syscall 5 */
                }
                if (r == 0 || (r < 0 && errno != EAGAIN)) {
                    epoll_ctl(epfd, EPOLL_CTL_DEL, fd, NULL);      /* syscall 6 */
                    close(fd);                                      /* syscall 7 */
                }
            }
        }
    }
}
```

### io_uring version

```c
#include <liburing.h>
#include <stdint.h>
#include <stdlib.h>
#include <sys/socket.h>
#include <netinet/in.h>
#include <unistd.h>

#define QUEUE_DEPTH  256
#define BUF_SIZE     4096

/* Tags encoded in user_data to identify CQE type */
#define TAG_ACCEPT  0x0100000000000000ULL
#define TAG_RECV    0x0200000000000000ULL
#define TAG_SEND    0x0300000000000000ULL

struct conn {
    int  fd;
    char buf[BUF_SIZE];
};

static void submit_accept(struct io_uring *ring, int listen_fd) {
    struct io_uring_sqe *sqe = io_uring_get_sqe(ring);
    /* multishot: keeps generating CQEs for every new connection */
    io_uring_prep_multishot_accept(sqe, listen_fd, NULL, NULL, 0);
    sqe->user_data = TAG_ACCEPT;
}

static void submit_recv(struct io_uring *ring, struct conn *c) {
    struct io_uring_sqe *sqe = io_uring_get_sqe(ring);
    io_uring_prep_recv(sqe, c->fd, c->buf, BUF_SIZE, 0);
    sqe->user_data = TAG_RECV | (uintptr_t)c;
}

static void submit_send(struct io_uring *ring, struct conn *c, int len) {
    struct io_uring_sqe *sqe = io_uring_get_sqe(ring);
    io_uring_prep_send(sqe, c->fd, c->buf, len, 0);
    sqe->user_data = TAG_SEND | (uintptr_t)c;
}

int main(void) {
    int listen_fd = socket(AF_INET, SOCK_STREAM | SOCK_CLOEXEC, 0);
    int opt = 1;
    setsockopt(listen_fd, SOL_SOCKET, SO_REUSEADDR, &opt, sizeof(opt));

    struct sockaddr_in addr = {
        .sin_family = AF_INET,
        .sin_port   = htons(8080),
        .sin_addr   = { .s_addr = INADDR_ANY },
    };
    bind(listen_fd, (struct sockaddr *)&addr, sizeof(addr));
    listen(listen_fd, 128);

    struct io_uring ring;
    io_uring_queue_init(QUEUE_DEPTH, &ring, 0);

    /* Submit multishot accept; re-submit it if a CQE arrives without
       IORING_CQE_F_MORE (see the accept branch below) */
    submit_accept(&ring, listen_fd);
    io_uring_submit(&ring); /* initial submit */

    for (;;) {
        struct io_uring_cqe *cqe;
        io_uring_wait_cqe(&ring, &cqe); /* wait for a completion */

        uint64_t tag  = cqe->user_data & 0xff00000000000000ULL;
        void    *ptr  = (void *)(uintptr_t)(cqe->user_data & ~0xff00000000000000ULL);

        if (tag == TAG_ACCEPT) {
            if (cqe->res >= 0) {
                /* New connection fd in cqe->res */
                struct conn *c = calloc(1, sizeof(*c));
                c->fd = cqe->res;
                submit_recv(&ring, c); /* post RECV immediately */
                io_uring_submit(&ring);
            }
            /* multishot: the accept stays armed while IORING_CQE_F_MORE is
               set; when it is clear, the accept has ended and must be
               submitted again */
            /* Resubmitting immediately after a persistent error such as
               -EMFILE would spin; production code would back off or wait
               for a connection to close first. This example resubmits. */
            if (!(cqe->flags & IORING_CQE_F_MORE)) {
                submit_accept(&ring, listen_fd);
                io_uring_submit(&ring);
            }

        } else if (tag == TAG_RECV) {
            struct conn *c = ptr;
            if (cqe->res > 0) {
                submit_send(&ring, c, cqe->res); /* echo back */
                io_uring_submit(&ring);
            } else {
                close(c->fd);
                free(c);
            }

        } else if (tag == TAG_SEND) {
            struct conn *c = ptr;
            if (cqe->res > 0) {
                submit_recv(&ring, c); /* wait for next message */
                io_uring_submit(&ring);
            } else {
                close(c->fd);
                free(c);
            }
        }

        io_uring_cqe_seen(&ring, cqe);
    }
}
```

Key differences between the two versions:

- The io_uring version never calls `epoll_ctl`, `recv`, or `send` directly —
  those are expressed as SQEs.
- `multishot_accept` fires a CQE for every new connection without re-arming
  while `IORING_CQE_F_MORE` is set; the epoll code calls
  `accept4` and `epoll_ctl ADD` per client.
- Neither example handles short writes: a `send` can accept fewer bytes than
  requested, and production code has to send the rest. The epoll example also
  ignores the result of `send`, which fails with `EAGAIN` when the socket
  buffer is full.
- This example submits separately for each completion that queues new work. A production loop would drain
  all ready CQEs (as Migration Step 1 does with `io_uring_for_each_cqe`) and
  submit once, so that one `io_uring_enter` covers many completions.

---

## Migration patterns

### Step 1: replace `epoll_wait` with CQE drain

```c
/* Before */
int n = epoll_wait(epfd, events, MAX, -1);
for (int i = 0; i < n; i++) { handle(events[i]); }

/* After */
struct io_uring_cqe *cqe;
unsigned head;
io_uring_submit_and_wait(&ring, 1);  /* wait for at least one completion */
unsigned count = 0;
io_uring_for_each_cqe(&ring, head, cqe) {
    handle_cqe(cqe);
    count++;
}
io_uring_cq_advance(&ring, count);  /* bulk-advance head */
```

### Step 2: replace `epoll_ctl ADD` with `IORING_OP_POLL_ADD`

```c
/* Before */
struct epoll_event ev = { .events = EPOLLIN, .data.fd = fd };
epoll_ctl(epfd, EPOLL_CTL_ADD, fd, &ev);

/* After */
struct io_uring_sqe *sqe = io_uring_get_sqe(&ring);
io_uring_prep_poll_add(sqe, fd, POLLIN);
sqe->user_data = (uintptr_t)conn;
/* one-shot: submit again after each CQE to keep watching the fd
   (or use io_uring_prep_poll_multishot()) */
/* batch with other SQEs; call io_uring_submit once */
```

### Step 3: replace post-event `recv` with `IORING_OP_RECV`

```c
/* Before (two-step: epoll says ready, then recv) */
/* epoll_wait fires */
ssize_t r = recv(fd, buf, len, 0);

/* After (one-step: submit RECV, get result in CQE) */
struct io_uring_sqe *sqe = io_uring_get_sqe(&ring);
io_uring_prep_recv(sqe, fd, buf, len, 0);
sqe->user_data = TAG_RECV | (uintptr_t)conn;  /* conn: your per-connection struct */
/* result arrives as cqe->res, no separate recv() call */
```

### Step 4: optionally enable SQPOLL

```c
struct io_uring_params params = {
    .flags          = IORING_SETUP_SQPOLL,
    .sq_thread_idle = 10000, /* ms before SQPOLL thread sleeps */
};
io_uring_queue_init_params(QUEUE_DEPTH, &ring, &params);
/* io_uring_submit() is still needed to publish new SQEs; with SQPOLL
   it normally enters the kernel only to wake the SQPOLL thread
   (IORING_SQ_NEED_WAKEUP) */
```

On mainline kernels older than 5.11 SQPOLL requires `CAP_SYS_ADMIN` and works only with registered files (`IOSQE_FIXED_FILE`) for requests that take a file ([5.10](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/fs/io_uring.c?h=v5.10#n6122), [`IORING_FEAT_SQPOLL_NONFIXED`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/uapi/linux/io_uring.h?h=v5.11#n263) in 5.11). In
5.11 and [5.12](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/fs/io_uring.c?h=v5.12#n7925) it requires `CAP_SYS_ADMIN` or `CAP_SYS_NICE`. From 5.13 it
needs no special privileges. Stable branches that carry a later io_uring,
such as 5.10 from 5.10.162 ([`788d0824269b`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/commit/?id=788d0824269bef539fe31a785b1517882eafed93)), follow the later behaviour.

### Incremental migration strategy

```
Phase 1: introduce ring alongside epoll
  ├─ create io_uring ring at startup
  ├─ route new file I/O through io_uring (replace pread/pwrite threads)
  └─ keep existing epoll loop for socket events

Phase 2: migrate socket events
  ├─ replace EPOLL_CTL_ADD with IORING_OP_POLL_ADD for new connections
  ├─ replace recv/send after epoll event with IORING_OP_RECV / IORING_OP_SEND
  └─ drain epoll instances as fd count drops to zero

Phase 3: remove epoll entirely
  ├─ replace remaining epoll_ctl calls
  └─ optionally enable SQPOLL once correctness is confirmed
```

---

## When to keep epoll

**Portability is required.** epoll and io_uring are both Linux interfaces. A codebase that must also run on other operating systems needs an abstraction layer over the native event interface on each system.

**Kernel version constraints.** Mainline releases that added io_uring features:

```
5.1   — initial release
5.7   — IORING_OP_SPLICE, IOSQE_BUFFER_SELECT
5.10  — IORING_REGISTER_RESTRICTIONS
5.11  — SQPOLL usable non-root with CAP_SYS_NICE
5.13  — SQPOLL fully unprivileged, multishot poll (IORING_POLL_ADD_MULTI)
5.19  — multishot accept
6.0   — multishot recv/recvmsg, IORING_OP_SEND_ZC
```

Sources for the list, each at the first tag that has it in
`include/uapi/linux/io_uring.h`:
[`IORING_OP_SPLICE`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/uapi/linux/io_uring.h?h=v5.7#n129),
[`IOSQE_BUFFER_SELECT`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/uapi/linux/io_uring.h?h=v5.7#n86),
[`IORING_REGISTER_RESTRICTIONS`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/uapi/linux/io_uring.h?h=v5.10#n272),
[`IORING_POLL_ADD_MULTI`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/uapi/linux/io_uring.h?h=v5.13#n166),
[`IORING_ACCEPT_MULTISHOT`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/uapi/linux/io_uring.h?h=v5.19#n262),
[`IORING_OP_SEND_ZC`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/uapi/linux/io_uring.h?h=v6.0#n208) and
[`IORING_RECV_MULTISHOT`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/uapi/linux/io_uring.h?h=v6.0#n276).
SQPOLL needed `CAP_SYS_ADMIN` in
[5.10](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/fs/io_uring.c?h=v5.10#n7786) and `CAP_SYS_ADMIN` or `CAP_SYS_NICE` in
[5.11](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/fs/io_uring.c?h=v5.11#n8173), and neither in [5.13](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/fs/io_uring.c?h=v5.13#n7955) (the SQPOLL setup branch has no `capable()` call).

Mainline kernels older than 5.1 have no io_uring. The list above shows some of the features
that later releases added, so the deployment target's kernel decides which
opcodes are available.

**Small, simple event loops.** A single-threaded daemon watching 10 sockets
has little to batch per `io_uring_enter` call.

**`eventfd` / `signalfd` / `timerfd` heavy usage.** These are all valid epoll
targets ([eventfd](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/fs/eventfd.c?h=v7.3#n307), [signalfd](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/fs/signalfd.c?h=v7.3#n246), [timerfd](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/fs/timerfd.c?h=v7.3#n417) all define `.poll`). While io_uring can `POLL_ADD` on them, the existing epoll integration
already covers them.

**Audit and debugging tools.** Profiling and tracing keyed on
`epoll_wait` calls does not see io_uring's operations one by one: most of its
activity happens inside `io_uring_enter` or in kernel threads, so tooling needs
to understand io_uring.

**Existing large codebase with mature epoll logic.** If the event loop is
deeply embedded in a production system, migration means re-testing the event loop.

---

## When io_uring wins

**New high-performance network servers.** If starting from scratch and
targeting a kernel that has the io_uring features the design needs, io_uring
is a candidate. Its syscall savings grow with the number of operations per
`io_uring_enter` call.

**Many concurrent connections.** With many connections, the total number of
syscalls in an epoll loop grows with the event rate. io_uring's batched
submit/complete loop spreads each syscall across the events handled with it.

**Mixed file + network I/O.** Databases, object stores, and proxies that
read files and serve network clients in the same loop have both kinds of work. With epoll,
file I/O requires a thread pool (because regular files on common filesystems cannot be added to
epoll) or Linux AIO ([`io_submit`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/fs/aio.c?h=v7.3#n2135) and [`io_getevents`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/fs/aio.c?h=v7.3#n2304)), which has its own submission and completion calls
to fit around the event loop. io_uring handles both with
identical SQE/CQE semantics.

**Replacing Linux AIO for databases.** Linux AIO submits with `io_submit` and
collects results with `io_getevents`. io_uring covers file I/O through the same
SQE/CQE interface it uses for sockets and other operations.

**Latency-critical paths.** With SQPOLL, submission needs no syscall while the
SQPOLL thread is awake.

**Zero-copy send for large payloads.** `IORING_OP_SEND_ZC` avoids the
userspace→kernel buffer copy on `send`, though the kernel can fall back to copying ([`IORING_NOTIF_USAGE_ZC_COPIED`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/uapi/linux/io_uring.h?h=v6.2#n313)).

**Wanting to simplify the I/O threading model.** epoll-based servers may
have a dedicated thread pool for blocking file I/O alongside the event loop
threads. io_uring can express both in a single ring, which removes the separate thread
pool from the application's own code.

---

## `io_uring_prep_poll_add` and `IORING_POLL_ADD_MULTI` in depth

For teams that want a minimal migration — "use io_uring as a better epoll" —
`IORING_OP_POLL_ADD` is the entry point.

### One-shot poll (epoll EPOLLONESHOT equivalent)

```c
struct io_uring_sqe *sqe = io_uring_get_sqe(&ring);
io_uring_prep_poll_add(sqe, fd, POLLIN | POLLRDHUP);
io_uring_sqe_set_data(sqe, conn);

io_uring_submit(&ring);

/* CQE arrives when fd is readable */
struct io_uring_cqe *cqe;
io_uring_wait_cqe(&ring, &cqe);
struct conn *c = io_uring_cqe_get_data(cqe);
/* cqe->res contains the poll mask that fired */
io_uring_cqe_seen(&ring, cqe);

/* Must re-submit to watch fd again (like EPOLLONESHOT + EPOLL_CTL_MOD) */
```

### Multishot poll

```c
struct io_uring_sqe *sqe = io_uring_get_sqe(&ring);
io_uring_prep_poll_multishot(sqe, fd, POLLIN);
io_uring_sqe_set_data(sqe, conn);
io_uring_submit(&ring);

/* A CQE arrives each time the fd signals readiness. Check
   IORING_CQE_F_MORE in cqe->flags: it stays set while the poll
   remains armed. */
struct io_uring_cqe *cqe;
io_uring_wait_cqe(&ring, &cqe);
if (!(cqe->flags & IORING_CQE_F_MORE)) {
    /* poll was cancelled or error — re-submit if needed */
}
io_uring_cqe_seen(&ring, cqe);
```

`IORING_CQE_F_MORE` being set means the multishot poll is still armed in the
kernel. When it is absent, the request has ended and the fd is no longer watched ([`IORING_POLL_ADD_MULTI` comment](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/uapi/linux/io_uring.h?h=v7.3#n371)).

### Cancelling a multishot poll

```c
struct io_uring_sqe *sqe = io_uring_get_sqe(&ring);
io_uring_prep_poll_remove(sqe, (uintptr_t)conn);  /* matches user_data */
io_uring_submit(&ring);
/* The remove request completes with 0 when it found the poll, and the
   cancelled poll completes with -ECANCELED ([io_poll_remove()] in
   io_uring/poll.c) */
```

### poll mask reference

```c
POLLIN      — data available to read          (EPOLLIN equivalent)
POLLOUT     — space available to write        (EPOLLOUT equivalent)
POLLRDHUP   — peer closed write end           (EPOLLRDHUP equivalent)
POLLHUP     — hang-up (connection closed)     (EPOLLHUP equivalent)
POLLERR     — error condition                 (EPOLLERR equivalent)
POLLPRI     — urgent / out-of-band data       (EPOLLPRI equivalent)
```

---

## Further reading

- [io_uring Architecture and Rings](io-uring-arch.md) — SQ/CQ ring layout,
  SQE/CQE structs, submission and completion flows
- [io_uring Operations and Advanced Features](io-uring-ops.md) — Full op list,
  SQPOLL, fixed buffers, registered files
- [`liburing.h`](https://github.com/axboe/liburing/blob/liburing-2.5/src/include/liburing.h) — the `io_uring_prep_*` helpers that fill the SQE fields described above
- `io_uring/poll.c` in the kernel tree — implementation of `IORING_OP_POLL_ADD`
  and multishot logic
- [io_uring design document](https://kernel.dk/io_uring.pdf) (kernel.dk)
- `man 7 epoll`, `man 2 epoll_ctl`, `man 2 epoll_wait` — epoll reference
