---
status: draft
reviewed: false
domain: c
difficulty: intermediate
last_reviewed: null
---

# POSIX And System Interfaces

POSIX defines interfaces for operating-system services such as files, processes, threads, signals, sockets, memory mapping, and terminal control. POSIX is not ISO C, and Linux adds further APIs and behavior. Embedded Linux applications can use these interfaces inside a process; bare-metal firmware generally cannot.

## Learning Objectives

- Distinguish ISO C streams and POSIX file descriptors.
- Use open, read, write, close, and poll with partial-result and errno rules.
- Understand feature-test macros and platform availability.
- Recognize process, thread, signal, socket, mmap, ioctl, and termios boundaries.
- Design cancellation, shutdown, and resource-lifetime behavior.
- Keep POSIX dependencies behind platform-specific modules.

## ISO C, POSIX, And Linux

| Layer | Examples | Portability |
| --- | --- | --- |
| ISO C | fopen, fread, malloc, memcpy | C implementations, subject to hosted/freestanding support |
| POSIX | open, read, poll, pthread_create, mmap | POSIX systems |
| Linux-specific | epoll, eventfd, signalfd, ioctl details, sysfs | Linux kernel and libc |
| Project/platform | device nodes, board services, vendor ioctl | Product image and kernel contract |

Compile and link options may expose or hide declarations. Feature-test macros must be defined before system headers:

~~~c
#define _POSIX_C_SOURCE 200809L
#include <unistd.h>
~~~

The supported value depends on the platform and target libc. Do not define a feature macro merely to silence a missing declaration without checking the requested API’s availability.

## File Descriptors

A file descriptor is a process-local integer resource:

~~~c
#define _GNU_SOURCE
#include <fcntl.h>
#include <unistd.h>

int open_device_read_only(const char *path)
{
    int fd = open(path, O_RDONLY | O_CLOEXEC);
    if (fd < 0) {
        return -1;
    }
    return fd;
}

int close_device(int *fd)
{
    if (fd == NULL || *fd < 0) {
        return 0;
    }

    int result = close(*fd);
    *fd = -1;
    return result;
}
~~~

A successful open returns a non-negative descriptor. Close invalidates it, but interrupted or unusual close behavior must be checked against the target platform. Never reuse a descriptor after close without assigning the new value deliberately.

File-descriptor ownership should be explicit. A wrapper that owns a descriptor should close it in its destructor or shutdown path; a borrowed descriptor should not be closed by the callee.

## read And write

POSIX read and write may transfer fewer bytes than requested:

~~~c
#include <errno.h>
#include <stddef.h>
#include <unistd.h>

ssize_t write_all(int fd, const void *data, size_t length)
{
    const unsigned char *bytes = data;
    size_t written = 0u;

    while (written < length) {
        ssize_t result = write(fd, bytes + written, length - written);
        if (result > 0) {
            written += (size_t)result;
            continue;
        }
        if (result < 0 && errno == EINTR) {
            continue;
        }
        return -1;
    }

    return (ssize_t)written;
}
~~~

A nonblocking descriptor may return EAGAIN or EWOULDBLOCK. A device or socket may return zero according to its semantics. Handle cancellation and deadlines; do not spin indefinitely on repeated interruptions or temporary errors.

Do not convert ssize_t to size_t before checking for a negative error result.

## poll And epoll

poll waits for readiness across descriptors:

~~~c
#include <poll.h>

int wait_for_input(int fd, int timeout_ms)
{
    struct pollfd entry = {
        .fd = fd,
        .events = POLLIN
    };

    return poll(&entry, 1u, timeout_ms);
}
~~~

A positive return indicates entries with events, zero is timeout, and negative is error. Inspect revents rather than assuming requested events are the only outcome; hangup, error, and invalid-descriptor flags matter.

Linux epoll scales to many descriptors but is Linux-specific. Model descriptor registration, removal, event edge/level semantics, and lifetime carefully. A closed or reused descriptor can create confusing stale events if shutdown ordering is wrong.

## Processes And Exec

fork duplicates a process address space and execution state; exec replaces the process image. These are powerful hosted/Linux mechanisms with substantial memory, signal, file-descriptor, and error semantics.

Embedded Linux services should define:

- which descriptors survive exec;
- close-on-exec policy;
- signal and child-reaping behavior;
- privilege and environment handling;
- allocation and copy-on-write cost;
- restart and watchdog policy;
- behavior when fork or exec fails.

Do not use fork/exec in a bare-metal or RTOS abstraction layer. Keep process management in a Linux-specific module.

## Threads

POSIX pthreads provide thread creation, synchronization, attributes, and cancellation. A thread function’s context must remain alive until it exits:

~~~c
#include <pthread.h>
#include <stddef.h>

struct worker_state;

void process_work(struct worker_state *state);

static void *worker(void *context)
{
    struct worker_state *state = context;
    process_work(state);
    return NULL;
}

int start_thread(pthread_t *thread, struct worker_state *state)
{
    return pthread_create(thread, NULL, worker, state);
}
~~~

Define join/detach ownership, stack size, scheduling policy, cancellation points, signal masks, and shutdown order. Do not call pthread APIs from a signal handler or assume they map to an RTOS task with identical priority and timing behavior.

## Signals

Signals interrupt normal process execution asynchronously. Use a minimal handler and communicate with the main loop through a safe mechanism:

~~~c
#include <signal.h>

static volatile sig_atomic_t shutdown_requested;

static void handle_shutdown(int signal_number)
{
    (void)signal_number;
    shutdown_requested = 1;
}
~~~

On Linux, signalfd, a self-pipe, or an eventfd can move signal handling into a pollable main loop. The exact option depends on process architecture and portability requirements.

Never perform arbitrary locking, allocation, stdio, or device operations from a signal handler.

## Sockets

Socket APIs add address, protocol, blocking, and partial-operation contracts:

- check address-family and byte-order conversions;
- handle partial send and receive;
- distinguish connection close from transient error;
- set explicit timeouts and nonblocking policy;
- validate message lengths before parsing;
- close descriptors on every failure path;
- avoid treating network input as trusted.

Embedded Linux daemons should separate socket transport from protocol parsing so the parser can be fuzzed and host-tested without a live network.

## mmap

mmap maps files or device memory into a process address space:

~~~c
#include <sys/mman.h>
#include <unistd.h>

void *map_region(int fd, size_t length)
{
    void *region = mmap(NULL, length, PROT_READ | PROT_WRITE,
                        MAP_SHARED, fd, 0);
    return region == MAP_FAILED ? NULL : region;
}
~~~

Check page alignment, offset requirements, protection, cache behavior, synchronization, and lifetime. A mapping must be unmapped with munmap, and a device mapping requires a kernel and hardware contract. Do not use mmap as a portable C memory allocator.

## ioctl And Device Files

ioctl is a device-specific command boundary. Correctness depends on the kernel driver’s command numbers, structure layout, direction, size, compat ABI, and synchronization.

Wrap ioctl calls in a typed project API that validates inputs and translates errors. Do not pass a packed or uninitialized structure directly to a kernel interface. Initialize reserved fields and define 32-bit/64-bit compatibility.

## termios

Serial devices on Linux are configured through termios. A robust serial module defines baud, parity, stop bits, raw/canonical mode, read timeout, flow control, flush policy, and shutdown behavior. It must handle partial reads, hangups, and device removal.

Keep termios setup in a Linux adapter. The portable protocol layer should receive byte spans and return parser statuses.

## Shared Memory And Dynamic Loading

Shared memory requires synchronization, mapping lifetime, ABI layout, cache/coherency assumptions, and crash recovery. Use fixed-width fields, versioning, and robust ownership rules for shared structures.

dlopen and dlsym add runtime symbol and lifetime behavior. They are inappropriate for most safety-critical firmware unless the product explicitly needs dynamic modules and has a signed, versioned loading policy.

## Exercises

1. Write a write_all helper and test EINTR, partial writes, zero-length input, and nonblocking errors.
2. Build a poll loop that handles input, hangup, error, and timeout.
3. Wrap a device descriptor in an owning opaque type with close-on-destroy behavior.
4. Design a Linux serial adapter whose parser is independent of termios.
5. Compare signal handler, self-pipe, and signalfd shutdown designs.
6. Define an ioctl structure with size, version, reserved fields, and explicit error translation.
7. Test mmap and device removal paths without leaking descriptors or mappings.

### Model Answers

Try each exercise before opening its answer. Where an exercise asks you to build
something, the answer shows one good solution, not the only one.

??? note "Exercise 1: write_all and its tests"
    A scripted `write` makes the rare cases repeatable:

    ```c
    #define _POSIX_C_SOURCE 200809L
    #include <assert.h>
    #include <errno.h>
    #include <stddef.h>
    #include <unistd.h>

    typedef ssize_t (*write_fn)(int fd, const void *data, size_t length);

    /* Returns 0 or -1 with errno set. *written is valid in both cases. */
    static int write_all(write_fn write_some, int fd, const void *data, size_t length,
                         size_t *written)
    {
        const unsigned char *bytes = data;

        *written = 0u;
        while (*written < length) {
            ssize_t n = write_some(fd, bytes + *written, length - *written);

            if (n > 0) {
                *written += (size_t)n;
            } else if (n == 0) {
                errno = EIO;                    /* no progress: do not loop forever */
                return -1;
            } else if (errno != EINTR) {
                return -1;                      /* includes EAGAIN: the caller polls */
            }
        }
        return 0;
    }

    /* Each step: bytes to accept, or a negative errno value. */
    static const int *script;

    static ssize_t fake_write(int fd, const void *data, size_t length)
    {
        int step = *script++;

        (void)fd;
        (void)data;
        if (step < 0) {
            errno = -step;
            return -1;
        }
        return (size_t)step < length ? (ssize_t)step : (ssize_t)length;
    }

    int main(void)
    {
        size_t written;

        script = (const int[]){ 2, -EINTR, 3 };                 /* partial, interrupted, rest */
        assert(write_all(fake_write, 1, "hello", 5u, &written) == 0 && written == 5u);

        script = (const int[]){ 2, -EAGAIN };
        assert(write_all(fake_write, 1, "hello", 5u, &written) == -1);
        assert(errno == EAGAIN && written == 2u);               /* resume from byte 2 */

        script = NULL;                                          /* must not be called */
        assert(write_all(fake_write, 1, "", 0u, &written) == 0 && written == 0u);
        return 0;
    }
    ```

    Production code passes `write` itself. The `written` output is what the version above on
    this page lacks: after `EAGAIN` the caller could not know where to continue, and would send
    the first bytes twice.

??? note "Exercise 2: a poll loop"
    ```c
    #define _POSIX_C_SOURCE 200809L
    #include <assert.h>
    #include <errno.h>
    #include <poll.h>
    #include <unistd.h>

    enum wait_result { WAIT_DATA, WAIT_CLOSED, WAIT_TIMEOUT, WAIT_ERROR };

    static enum wait_result read_ready(int fd, int timeout_ms, char *data, size_t capacity,
                                       ssize_t *length)
    {
        struct pollfd entry = { .fd = fd, .events = POLLIN };
        int count;

        do {
            count = poll(&entry, 1u, timeout_ms);       /* EINTR restarts the full timeout */
        } while (count < 0 && errno == EINTR);

        if (count < 0 || (entry.revents & (POLLNVAL | POLLERR)) != 0) {
            return WAIT_ERROR;
        }
        if (count == 0) {
            return WAIT_TIMEOUT;
        }
        /* POLLIN or POLLHUP: read decides. Unread data may remain after a hangup. */
        *length = read(fd, data, capacity);
        if (*length < 0) {
            return WAIT_ERROR;
        }
        return *length == 0 ? WAIT_CLOSED : WAIT_DATA;
    }

    int main(void)
    {
        int fds[2];
        char data[8];
        ssize_t n;

        assert(pipe(fds) == 0);
        assert(read_ready(fds[0], 10, data, sizeof data, &n) == WAIT_TIMEOUT);

        assert(write(fds[1], "abc", 3u) == 3);
        close(fds[1]);                                  /* data and hangup together */
        assert(read_ready(fds[0], 10, data, sizeof data, &n) == WAIT_DATA && n == 3);
        assert(read_ready(fds[0], 10, data, sizeof data, &n) == WAIT_CLOSED);

        close(fds[0]);
        assert(read_ready(fds[0], 10, data, sizeof data, &n) == WAIT_ERROR);    /* POLLNVAL */
        return 0;
    }
    ```

    The common mistake is to close on `POLLHUP` before reading, which loses the last data. If
    the total time matters, compute the remaining timeout from `CLOCK_MONOTONIC` after `EINTR`.

??? note "Exercise 3: an owning opaque device type"
    ```c
    /* device.h */
    #ifndef DEVICE_H
    #define DEVICE_H

    #include <stddef.h>
    #include <sys/types.h>

    struct device;

    struct device *device_open(const char *path);       /* NULL on failure, errno set */
    ssize_t device_read(struct device *device, void *data, size_t capacity);
    void device_destroy(struct device *device);         /* closes; NULL is allowed */

    #endif
    ```

    ```c
    #define _POSIX_C_SOURCE 200809L
    #include "device.h"

    #include <assert.h>
    #include <errno.h>
    #include <fcntl.h>
    #include <stdlib.h>
    #include <unistd.h>

    struct device {
        int fd;                                 /* owned; never handed out */
    };

    struct device *device_open(const char *path)
    {
        struct device *device = malloc(sizeof *device);

        if (device == NULL) {
            return NULL;
        }
        device->fd = open(path, O_RDONLY | O_CLOEXEC);
        if (device->fd < 0) {
            int saved = errno;
            free(device);
            errno = saved;
            return NULL;
        }
        return device;
    }

    ssize_t device_read(struct device *device, void *data, size_t capacity)
    {
        ssize_t n;

        do {
            n = read(device->fd, data, capacity);
        } while (n < 0 && errno == EINTR);
        return n;
    }

    void device_destroy(struct device *device)
    {
        if (device != NULL) {
            (void)close(device->fd);            /* never retry: Linux has released the fd */
            free(device);
        }
    }

    int main(void)
    {
        char byte = 1;
        struct device *zero = device_open("/dev/zero");

        assert(zero != NULL && device_read(zero, &byte, 1u) == 1 && byte == 0);
        device_destroy(zero);
        device_destroy(NULL);
        assert(device_open("/dev/does-not-exist") == NULL && errno == ENOENT);
        return 0;
    }
    ```

    There is no `device_fd()` accessor, because a caller could then close the descriptor or
    keep it after `device_destroy`. If an event loop needs it, document it as borrowed.

??? note "Exercise 4: a serial adapter with an independent parser"
    The parser sees only bytes, so it runs on any host without a serial port:

    ```c
    /* line_parser.h */
    #ifndef LINE_PARSER_H
    #define LINE_PARSER_H

    #include <stddef.h>

    struct line_parser {
        char line[64];
        size_t used;
        int overflow;
    };

    /* Feed one byte. Returns 1 when parser->line holds a complete line, -1 when a too
       long line ended and was discarded, otherwise 0. */
    int line_parser_feed(struct line_parser *parser, char byte);

    #endif
    ```

    Only the adapter includes `termios.h`:

    ```c
    #define _DEFAULT_SOURCE
    #include <errno.h>
    #include <fcntl.h>
    #include <termios.h>
    #include <unistd.h>

    /* 115200 8N1, raw, no flow control, non-blocking. Returns an owned fd or -1. */
    int serial_open(const char *path)
    {
        struct termios settings;
        int saved;
        int fd = open(path, O_RDWR | O_NOCTTY | O_NONBLOCK | O_CLOEXEC);

        if (fd < 0) {
            return -1;
        }
        if (tcgetattr(fd, &settings) != 0) {
            goto fail;
        }
        cfmakeraw(&settings);
        settings.c_cflag |= CLOCAL | CREAD;
        settings.c_cflag &= ~(tcflag_t)(CSTOPB | CRTSCTS);
        if (cfsetspeed(&settings, B115200) != 0
            || tcsetattr(fd, TCSAFLUSH, &settings) != 0) {
            goto fail;
        }
        return fd;

    fail:
        saved = errno;
        close(fd);
        errno = saved;
        return -1;
    }
    ```

    The main loop connects them: `poll`, `read` a block, feed each byte. `read` may split a
    line anywhere, and the parser does not notice. Raw mode is essential: the default settings
    echo input and translate `\r`, which corrupts binary protocols.

??? note "Exercise 5: handler flag, self-pipe, and signalfd"
    | Design | Wakes `poll`? | Portability | Main risk |
    | --- | --- | --- | --- |
    | Flag in a handler | only through `EINTR` | ISO C / POSIX | a signal just before `poll` is noticed only at the next wakeup |
    | Self-pipe | yes | POSIX | the pipe must be non-blocking, and the handler must save `errno` |
    | `signalfd` | yes | Linux | the signal must be blocked in **all** threads and unblocked before `exec` |

    For a Linux-only daemon with an event loop, use `signalfd`: there is no handler at all, so
    no async-signal-safety rules. For portable code, use the self-pipe. The flag alone is
    enough only if the loop has a short timeout, or uses `ppoll`, which unblocks the signal and
    starts waiting in one atomic step.

??? note "Exercise 6: a versioned ioctl structure"
    ```c
    /* sensor_ioctl.h */
    #ifndef SENSOR_IOCTL_H
    #define SENSOR_IOCTL_H

    #include <stdint.h>
    #include <sys/ioctl.h>

    struct sensor_config_v1 {
        uint32_t size;                          /* sizeof(struct sensor_config_v1) */
        uint32_t version;                       /* 1 */
        uint64_t period_ns;                     /* 8-byte aligned at offset 8 */
        uint32_t channel;
        uint32_t reserved[3];                   /* must be 0; the driver rejects others */
    };

    /* Same layout for 32-bit and 64-bit callers: no pointers, no long, no padding. */
    _Static_assert(sizeof(struct sensor_config_v1) == 32, "ioctl ABI changed");

    #define SENSOR_SET_CONFIG _IOW('s', 1, struct sensor_config_v1)

    #endif
    ```

    ```c
    #include "sensor_ioctl.h"

    #include <errno.h>

    enum sensor_result {
        SENSOR_OK, SENSOR_BAD_CONFIG, SENSOR_BUSY, SENSOR_GONE, SENSOR_UNSUPPORTED, SENSOR_FAILED
    };

    enum sensor_result sensor_set_config(int fd, uint32_t channel, uint64_t period_ns)
    {
        struct sensor_config_v1 config = {      /* reserved fields become 0 */
            .size = sizeof config, .version = 1u, .period_ns = period_ns, .channel = channel
        };

        if (ioctl(fd, SENSOR_SET_CONFIG, &config) == 0) {
            return SENSOR_OK;
        }
        switch (errno) {
        case EINVAL: return SENSOR_BAD_CONFIG;
        case EBUSY:  return SENSOR_BUSY;
        case ENODEV: return SENSOR_GONE;
        case ENOTTY: return SENSOR_UNSUPPORTED; /* this driver does not know the command */
        default:     return SENSOR_FAILED;
        }
    }
    ```

    Reserved fields can get a meaning later only if the driver rejects nonzero values today.
    Otherwise old programs that pass garbage would suddenly enable new features.

??? note "Exercise 7: mmap and removal without leaks"
    ```c
    #define _POSIX_C_SOURCE 200809L
    #include <assert.h>
    #include <fcntl.h>
    #include <stddef.h>
    #include <stdlib.h>
    #include <sys/mman.h>
    #include <sys/stat.h>
    #include <unistd.h>

    struct region {
        void *base;
        size_t length;
    };

    /* On failure nothing stays open or mapped. */
    static int region_open(struct region *region, const char *path)
    {
        struct stat status;
        void *base = MAP_FAILED;
        int fd = open(path, O_RDONLY | O_CLOEXEC);

        if (fd < 0) {
            return -1;
        }
        if (fstat(fd, &status) == 0 && status.st_size > 0) {
            base = mmap(NULL, (size_t)status.st_size, PROT_READ, MAP_SHARED, fd, 0);
        }
        close(fd);                              /* the mapping stays valid without the fd */
        if (base == MAP_FAILED) {
            return -1;
        }
        *region = (struct region){ base, (size_t)status.st_size };
        return 0;
    }

    static void region_close(struct region *region)
    {
        if (region->base != NULL) {
            munmap(region->base, region->length);
            *region = (struct region){ NULL, 0u };
        }
    }

    static int lowest_free_fd(void)             /* grows if a descriptor leaks */
    {
        int fd = dup(0);

        close(fd);
        return fd;
    }

    int main(void)
    {
        char path[] = "/tmp/region-XXXXXX";
        struct region region = { NULL, 0u };
        int fd = mkstemp(path);
        int before = lowest_free_fd();

        assert(fd >= 0 && region_open(&region, path) == -1);        /* empty: cannot be mapped */
        assert(write(fd, "data", 4u) == 4);
        assert(region_open(&region, path) == 0);
        assert(unlink(path) == 0);                                  /* "removed" while in use */
        assert(((const char *)region.base)[0] == 'd');              /* still valid */
        region_close(&region);
        region_close(&region);                                      /* second call: no effect */
        assert(region_open(&region, path) == -1);                   /* gone */
        assert(lowest_free_fd() == before);
        close(fd);
        return 0;
    }
    ```

    A deleted file stays readable through the mapping, but a **truncated** one does not: access
    beyond the new end raises `SIGBUS`. A removed device behaves according to its driver:
    `read` commonly fails with `ENODEV` or `EIO`, `poll` reports `POLLHUP` or `POLLERR`, and
    access through a mapping may raise `SIGBUS` or return all ones. Handle all of these with the
    same close path.

## Common Mistakes

- Calling POSIX APIs from a portable ISO C or bare-metal layer.
- Treating file descriptors as streams without buffering and ownership analysis.
- Assuming read or write completes the requested length.
- Converting signed syscall results to unsigned before checking errors.
- Ignoring EINTR, EAGAIN, hangup, and partial operations.
- Performing unsafe work in signal handlers.
- Passing uninitialized or ABI-unstable structures to ioctl.
- Treating mmap as ordinary heap memory.
- Forgetting close, unmap, join, or child-reap paths.
- Trusting network or device input without bounds validation.

## Debugging Checklist

1. Record target OS, libc, feature macros, and compiler options.
2. Trace descriptor and mapping ownership from creation to shutdown.
3. Log syscall return values and errno immediately.
4. Test partial, interrupted, nonblocking, timeout, and device-removal cases.
5. Inspect poll revents and socket close behavior.
6. Check ioctl structure sizes, alignment, reserved fields, and compat ABI.
7. Use strace, lsof, gdb, and target logs where available.
8. Keep the protocol and policy layers independent from POSIX transport code.

## Related Topics

- [Standard Library And Ecosystem overview](./index.md)
- [I/O, Diagnostics, And Errors](./io-diagnostics-and-errors.md)
- [Embedded libc Implementations](./embedded-libc.md)
- [Embedded Linux](../platform-specific-c/embedded-linux.md)
- [Linux Userspace And System Programming](../../linux-userspace-and-system-programming/index.md)
- [C Programming](../index.md)

## References

- [POSIX.1-2024 base definitions](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap01.html)
- [POSIX open](https://pubs.opengroup.org/onlinepubs/9799919799/functions/open.html)
- [POSIX read and write](https://pubs.opengroup.org/onlinepubs/9799919799/functions/read.html)
- [Linux man-pages project](https://www.kernel.org/doc/man-pages/)
