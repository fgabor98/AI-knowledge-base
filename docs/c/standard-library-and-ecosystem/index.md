---
status: draft
reviewed: false
domain: c
difficulty: intermediate
last_reviewed: null
---

# Standard Library And Ecosystem

The C library is a family of contracts rather than one universal binary. ISO C defines language-level headers and functions; a hosted libc implements them with an operating system or runtime; a freestanding implementation may provide only a subset; POSIX and RTOS libraries add platform interfaces; vendor libraries add hardware behavior.

This chapter teaches how to choose and use those layers without confusing a portable C facility with a Linux, RTOS, compiler, or vendor API.

## What This Chapter Teaches

For every library call, identify:

1. Which standard or platform defines it?
2. What headers, feature macros, link libraries, and startup support are required?
3. What are the valid inputs, ownership, lifetime, and thread-safety rules?
4. Can it allocate, block, access global state, use floating point, or touch the filesystem?
5. What does the embedded implementation actually include and cost?
6. What happens when the operation fails or is interrupted?

## Recommended Progression

1. [Standard Library Overview](./standard-library-overview.md) — map ISO C headers and hosted/freestanding boundaries.
2. [Memory And String APIs](./memory-and-string-apis.md) — use byte and text functions with explicit bounds.
3. [I/O, Diagnostics, And Errors](./io-diagnostics-and-errors.md) — understand streams, formatting, logging, and error channels.
4. [Numeric, Time, And Character APIs](./numeric-time-and-character-apis.md) — account for precision, locale, time bases, and code size.
5. [Atomics, Threads, And Signals](./atomics-threads-and-signals.md) — select C concurrency facilities and know their target limits.
6. [Embedded libc Implementations](./embedded-libc.md) — understand retargeting, reentrancy, syscalls, and footprint.
7. [POSIX And System Interfaces](./posix-and-system-interfaces.md) — use file descriptors, sockets, mmap, and Linux interfaces accurately.
8. [Common Embedded Libraries](./common-embedded-libraries.md) — evaluate HALs, RTOSes, protocol stacks, and support libraries.

## Library Boundaries

| Layer | Examples | Contract source |
| --- | --- | --- |
| ISO C | stdint.h, memcpy, fopen, strtod, thrd_create | Selected ISO C edition and implementation |
| C implementation | newlib, picolibc, musl, glibc, vendor libc | Library documentation, ABI, build options |
| POSIX | open, read, poll, mmap, pthreads, sockets | POSIX version and operating system |
| RTOS | task, queue, semaphore, timer APIs | RTOS documentation and port |
| Vendor/BSP | register HAL, CMSIS, SDK drivers | Chip and board documentation |
| Third-party | lwIP, mbed TLS, USB, filesystem stacks | Project version, configuration, license, API docs |

A symbol’s familiar spelling does not establish portability. For example, printf is in ISO C, open is POSIX, a vendor GPIO function belongs to a platform SDK, and a FreeRTOS queue API is neither ISO C nor POSIX.

## Choosing A Facility

Before adding a library call, check:

- correctness and exact contract;
- target availability and required startup support;
- worst-case latency;
- stack, static RAM, heap, and flash cost;
- locking and reentrancy;
- interrupt and DMA interaction;
- locale, floating-point, filesystem, or syscall dependencies;
- license and update policy;
- testability and fault injection;
- whether a smaller project-local abstraction is safer.

Do not replace a standard function by hand for performance until a target measurement shows the need. Do replace an unsuitable general facility when the embedded contract requires bounded storage, no allocation, no blocking, or deterministic formatting.

## Hosted, Freestanding, And Embedded Linux

A hosted environment provides the full required standard library and a defined startup model. A freestanding implementation has a smaller required library and implementation-defined startup and termination. Embedded Linux usually provides a hosted C environment inside a process, while kernel and early-boot code use different APIs and restrictions.

The same source module may have several adapters:

- a host implementation using stdio and POSIX;
- a bare-metal implementation using a UART and static buffers;
- an RTOS implementation using queues and tasks;
- a Linux implementation using file descriptors and epoll.

Keep the portable policy above those adapters.

## Footprint And Determinism

Library use can pull in more than the called symbol suggests:

- formatted I/O may add parsing, conversion, locking, and locale support;
- floating-point formatting may add large conversion code;
- malloc may add heap state and locks;
- time functions may require syscalls or timezone data;
- threads may require a runtime, TLS, and scheduler;
- locale and wide-character functions may add tables;
- filesystem functions may add buffering and file-system code.

Measure the linked image, map file, stack, and worst-case timing. Enable only the library features the product needs.

## A Practical Selection Record

For each nontrivial facility, record:

~~~text
Facility: formatted logging
Layer: project wrapper over target UART / host stderr
Allowed contexts: task and host test; not ISR
Allocates: no in normal path
Blocks: may wait for output queue
Failure: drops record and increments counter
Representation: ASCII subset, explicit newline policy
Tests: full queue, malformed format, concurrent producers
Target evidence: flash, RAM, stack, worst-case latency
~~~

This record turns an implicit library assumption into a reviewable engineering decision.

## Chapter Outcomes

After completing this chapter, you should be able to:

- distinguish ISO C, libc, POSIX, RTOS, vendor, and third-party APIs;
- choose a library facility based on contract and target cost;
- use memory, string, I/O, numeric, time, and character functions safely;
- explain why errno, streams, locale, and TLS may differ on embedded targets;
- use C atomics without confusing them with RTOS synchronization;
- retarget an embedded libc deliberately;
- assess an external embedded library for API, footprint, ownership, licensing, and maintenance;
- isolate platform facilities behind stable project interfaces.

## Running Exercise

Build a portable diagnostic service with multiple backends:

1. A host backend writes to stderr.
2. A bare-metal backend writes bounded records to a UART queue.
3. An RTOS backend uses a task-safe queue.
4. A Linux backend writes to a file descriptor.
5. All backends share severity, timestamp, truncation, and failure semantics.
6. Measure the cost and context restrictions of each implementation.

### Model Answer

??? note "The diagnostic service, step by step"
    The shared part decides everything the backends must agree on (step 5):

    ```c
    /* diag.h */
    #ifndef DIAG_H
    #define DIAG_H

    #include <stddef.h>
    #include <stdint.h>

    enum diag_severity { DIAG_ERROR, DIAG_WARNING, DIAG_INFO };

    struct diag_backend {
        /* Accepts the whole record or nothing. Returns 0 if accepted. */
        int (*write)(void *context, const char *record, size_t length);
        uint32_t (*now_ms)(void);
        void *context;
    };

    struct diag {
        struct diag_backend backend;
        enum diag_severity threshold;
        uint32_t dropped;                       /* one task per struct diag */
    };

    /* Writes "<ms> <E|W|I> <text>\n". Long text is cut and marked with '~'. */
    void diag_write(struct diag *diag, enum diag_severity severity, const char *text);

    #endif
    ```

    ```c
    #include "diag.h"

    #include <assert.h>
    #include <inttypes.h>
    #include <stdio.h>
    #include <string.h>

    #define RECORD_MAX 32u

    void diag_write(struct diag *diag, enum diag_severity severity, const char *text)
    {
        char record[RECORD_MAX];
        size_t length;
        int needed;

        if (severity > diag->threshold) {
            return;
        }
        needed = snprintf(record, sizeof record, "%" PRIu32 " %c %s\n",
                          diag->backend.now_ms(), "EWI"[severity], text);
        if (needed < 0) {
            diag->dropped++;
            return;
        }
        length = (size_t)needed;
        if (length >= sizeof record) {
            length = sizeof record - 1u;
            record[length - 2u] = '~';
            record[length - 1u] = '\n';
        }
        if (diag->backend.write(diag->backend.context, record, length) != 0) {
            diag->dropped++;                    /* never retried, never blocks */
        }
    }

    /* ---- backend 1: host ---- */
    static int stderr_write(void *context, const char *record, size_t length)
    {
        (void)context;
        return fwrite(record, 1u, length, stderr) == length ? 0 : -1;
    }

    /* ---- backend 2: UART queue, reduced to its buffer ---- */
    struct uart_queue {
        char data[40];
        size_t used;
    };

    static int uart_queue_write(void *context, const char *record, size_t length)
    {
        struct uart_queue *queue = context;

        if (length > sizeof queue->data - queue->used) {
            return -1;
        }
        memcpy(queue->data + queue->used, record, length);
        queue->used += length;
        return 0;
    }

    static uint32_t fake_now(void)
    {
        return 42u;
    }

    int main(void)
    {
        struct uart_queue queue = { .used = 0u };
        struct diag host = { { stderr_write, fake_now, NULL }, DIAG_INFO, 0u };
        struct diag uart = { { uart_queue_write, fake_now, &queue }, DIAG_WARNING, 0u };

        diag_write(&host, DIAG_INFO, "started");
        diag_write(&uart, DIAG_INFO, "filtered");
        assert(queue.used == 0u);

        diag_write(&uart, DIAG_ERROR, "a text that is longer than one record");
        assert(queue.used == RECORD_MAX - 1u);
        assert(memcmp(queue.data + queue.used - 2u, "~\n", 2u) == 0);

        diag_write(&uart, DIAG_ERROR, "no room left");
        assert(uart.dropped == 1u && queue.used == RECORD_MAX - 1u);
        return 0;
    }
    ```

    The other steps build on answers from the chapter's pages:

    | Step | Backend | Build on | Allowed context | Main cost |
    | --- | --- | --- | --- | --- |
    | 1 | stderr | above | tasks; may block | none that matters on a host |
    | 2 | UART queue | [ISR-safe ring](io-diagnostics-and-errors.md#model-answers) (exercise 2) | task; the UART ISR drains it | queue RAM |
    | 3 | RTOS queue | [queue port and fake](common-embedded-libraries.md#model-answers) (exercise 2) | any task; send with timeout 0 | record size × queue depth |
    | 4 | file descriptor | [`write_all`](posix-and-system-interfaces.md#model-answers) (exercise 1) | tasks; not signal handlers | one system call per record |

    - **Step 6, cost:** the `snprintf` in the shared part dominates flash and stack
      ([memory exercise 5](memory-and-string-apis.md#model-answers)). If that is too much, send
      event numbers and format them on the host
      ([I/O exercise 3](io-diagnostics-and-errors.md#model-answers)).
    - **Interrupts:** no backend makes `diag_write` ISR-safe, because it formats text. An ISR
      uses the structured ring and lets a task call `diag_write`.
    - **Step 4, partial writes:** after a partial write to a file descriptor the record cannot
      be taken back. The backend must finish the record before the next one, or count it as
      dropped and start the next record on a new line.

## Related Topics

- [Language Fundamentals](../language-fundamentals/index.md)
- [Semantics And Memory](../semantics-and-memory/index.md)
- [Modular Design And APIs](../modular-design-and-apis/index.md)
- [Compilation, Linking, And ABI](../compilation-linking-and-abi/index.md)
- [Correctness, Quality, And Security](../correctness-quality-and-security/index.md)
- [Embedded C And Hardware](../embedded-c-and-hardware/index.md)
- [C Programming](../index.md)
- [Topic Map](../../topic-map.md)

## References

- [ISO/IEC 9899 standards and drafts — WG14](https://open-std.org/jtc1/sc22/wg14/www/standards.html)
- [C11 public draft N1570](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf)
- [POSIX.1-2024 base definitions](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap01.html)
- [GCC C library and runtime options](https://gcc.gnu.org/onlinedocs/gcc/Link-Options.html)
