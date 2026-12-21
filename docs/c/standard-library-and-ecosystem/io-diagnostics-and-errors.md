---
status: draft
reviewed: false
domain: c
difficulty: intermediate
last_reviewed: null
---

# I/O, Diagnostics, And Errors

Input/output is one of the most implementation-dependent parts of C. ISO stdio provides streams and formatted functions; POSIX provides file descriptors and system calls; embedded systems often replace both with bounded logging, UART drivers, trace buffers, or semihosting.

Diagnostics must respect the execution context, memory budget, failure policy, and security boundary.

## Learning Objectives

- Distinguish ISO streams, POSIX file descriptors, and project logging ports.
- Use formatted I/O with correct format and lifetime rules.
- Handle errno and return values without losing context.
- Choose assertions, logs, counters, traces, and fault records appropriately.
- Design bounded diagnostics for embedded and interrupt contexts.
- Prevent format-string, truncation, and secret-disclosure defects.

## Streams And File Descriptors

A hosted C stream is represented by FILE and accessed through stdio functions:

~~~c
#include <stdio.h>

int write_status(FILE *stream, unsigned int status)
{
    if (stream == NULL) {
        return -1;
    }

    if (fprintf(stream, "status=%u\n", status) < 0) {
        return -2;
    }

    return fflush(stream) == 0 ? 0 : -3;
}
~~~

A POSIX file descriptor is a non-negative integer returned by open, socket, pipe, or similar system calls. It is not interchangeable with FILE. A stream may buffer data and own a descriptor; closing one layer while using the other requires an explicit policy.

On bare metal, neither abstraction may exist. A project logger can expose only bounded write and flush operations and map them to a UART, SWO, RTT, ring buffer, or host stderr.

## Formatted Output

The format string defines how variadic arguments are interpreted:

~~~c
#include <inttypes.h>
#include <stdint.h>
#include <stdio.h>

void print_sample(uint32_t sequence, int16_t temperature)
{
    printf("sequence=%" PRIu32 " temperature=%" PRId16 "\n",
           sequence, temperature);
}
~~~

Use the correct format macros for fixed-width integers, size_t, pointers, and floating types. A mismatch is undefined behavior, not a cosmetic warning.

Keep format strings constant or validate them. Never treat user-controlled input as the format string:

<!-- c-check: expect-warning -->

~~~c
#include <stdio.h>

void unsafe_log(const char *message)
{
    printf(message);
}
~~~

Use printf("%s", message) or a typed logger when message is data.

## Input And Partial Results

Input functions can return partial results, end-of-file, errors, or conversion failures. Do not assume one call fills the requested buffer. POSIX read and write have similar partial-operation behavior.

For formatted input, prefer bounded forms and check the conversion count:

~~~c
#include <stdio.h>

int read_word(FILE *stream, char buffer[16])
{
    if (stream == NULL || buffer == NULL) {
        return -1;
    }

    if (fscanf(stream, "%15s", buffer) != 1) {
        buffer[0] = '\0';
        return -2;
    }

    return 0;
}
~~~

For protocol and device input, a byte-oriented state machine is often easier to bound and validate than scanf-family parsing.

## errno

errno is an error indicator associated with many hosted and POSIX interfaces. It is meaningful only when the called function documents that it sets it, and a subsequent library call may change it.

~~~c
#include <errno.h>
#include <stdio.h>
#include <string.h>

int report_open_error(const char *path)
{
    FILE *stream = fopen(path, "rb");
    if (stream != NULL) {
        fclose(stream);
        return 0;
    }

    int saved = errno;
    fprintf(stderr, "open %s failed: %s\n", path, strerror(saved));
    return saved;
}
~~~

Save errno immediately before calling another function. errno is not a universal ISO C error channel and may require thread-local or reentrancy support in the libc. Do not use it in an ISR unless the runtime explicitly supports that context.

## Assertions

Assertions document programmer invariants:

~~~c
#include <assert.h>
#include <stddef.h>

void queue_commit(size_t count, size_t capacity)
{
    assert(count <= capacity);
}
~~~

An assertion may disappear when NDEBUG is defined. Never use it as the only validation for external input, hardware state, or a recoverable allocation failure. In embedded builds, route assertion failures to a bounded fault record, reset policy, debugger breakpoint, or safe-state handler.

An assertion message should identify the invariant and module. Avoid evaluating side effects inside an assertion because release builds may remove them.

## Logging Levels And Policy

A production logger should define:

- severity levels and filtering;
- timestamp source and wrap behavior;
- module and event identifiers;
- formatting and encoding;
- queue capacity and overflow policy;
- blocking or non-blocking behavior;
- allowed execution contexts;
- redaction of credentials and sensitive data;
- behavior during boot, crash, and recovery;
- persistence and rate limiting.

Use numeric or static event identifiers when flash and timing matter:

~~~c
/* log_record.h */
#include <stdint.h>

enum log_event {
    LOG_SENSOR_TIMEOUT = 1u,
    LOG_DMA_ERROR = 2u,
    LOG_CONFIG_REJECTED = 3u
};

struct log_record {
    uint32_t timestamp;
    uint16_t event;
    int16_t value;
};
~~~

A binary record can be stored in a ring buffer and formatted later in a host tool, reducing target overhead.

## Logging From Interrupts

An ISR logger should normally enqueue a small preformatted or structured record into preallocated storage:

~~~c
#include <stdbool.h>
#include <stdint.h>
#include "log_record.h"

uint32_t timer_ticks(void);
bool log_ring_try_push(const struct log_record *record);

bool log_from_isr(uint16_t event, int16_t value)
{
    struct log_record record = {
        .timestamp = timer_ticks(),
        .event = event,
        .value = value
    };

    return log_ring_try_push(&record);
}
~~~

The queue operation must be designed for the interrupt context. Do not call general malloc, printf, filesystem functions, or a potentially blocking transport from an ISR.

If the queue is full, choose a documented policy: drop newest, drop oldest, increment a loss counter, trigger a fault, or use a reserved emergency record.

## Fault Diagnostics

Fault paths have limited resources. Capture the smallest useful evidence:

- reset and fault reason;
- program counter and stack pointer when valid;
- active task or interrupt;
- module and event;
- recent state transition;
- watchdog and power status;
- a bounded trace buffer;
- integrity marker and version.

Do not assume the logger, heap, clocks, or filesystem are operational after a severe fault. Use a minimal path and defer formatting or upload until the next safe boot.

## Retargeting Output

A common embedded design is:

~~~c
#include <stddef.h>

int uart_putc(unsigned char byte);

int board_write(const char *data, size_t length)
{
    for (size_t i = 0u; i < length; ++i) {
        if (uart_putc((unsigned char)data[i]) != 0) {
            return -1;
        }
    }
    return 0;
}
~~~

The libc may call board_write through a syscall stub, or the project may bypass stdio and call a logger directly. Document whether the function blocks, can be interrupted, and is reentrant.

## Security And Diagnostics

Logs can become an information leak. Do not print passwords, keys, tokens, raw personal data, or memory addresses in production without a documented reason. Validate lengths and format specifiers. Treat diagnostic input as untrusted when it comes from a protocol or user.

## Exercises

1. Write tests for format widths, truncation, negative return values, and saved errno.
2. Design an ISR-safe structured logger with full-queue behavior.
3. Replace printf in a firmware path with event IDs and a host decoder.
4. Add an assertion policy for debug, production, and field-recovery builds.
5. Inject short writes, disconnected UART, and logger queue overflow.
6. Review logs for secrets, addresses, unbounded strings, and timing impact.

### Model Answers

Try each exercise before opening its answer. Where an exercise asks you to build
something, the answer shows one good solution, not the only one.

??? note "Exercise 1: tests for formatting and saved errno"
    ```c
    #include <assert.h>
    #include <errno.h>
    #include <stdio.h>
    #include <string.h>
    #include <wchar.h>

    /* Logging must not change the caller's errno. */
    static void log_message(const char *message)
    {
        int saved = errno;

        fprintf(stderr, "%s\n", message);
        errno = saved;
    }

    int main(void)
    {
        char b[8];

        /* Width is a minimum, precision limits a string. */
        assert(snprintf(b, sizeof b, "%5d", -42) == 5 && strcmp(b, "  -42") == 0);
        assert(snprintf(b, sizeof b, "%.3s", "abcdef") == 3 && strcmp(b, "abc") == 0);

        /* 7 characters fit in 8 bytes; 8 do not. The result is the length needed. */
        assert(snprintf(b, sizeof b, "%s", "1234567") == 7);
        const char *volatile longer = "12345678";
        assert(snprintf(b, sizeof b, "%s", longer) == 8 && strcmp(b, "1234567") == 0);

        /* Negative result: this character does not exist in the "C" locale (glibc). */
        assert(snprintf(b, sizeof b, "%ls", L"\x0151") < 0);

        errno = ENOENT;
        log_message("errno must survive this");
        assert(errno == ENOENT);
        return 0;
    }
    ```

    The negative result is implementation-dependent, so on another libc test the wrapper with
    an injected failure instead. Check `result < 0` **before** casting to `size_t`: otherwise
    an error looks like a huge truncation.

??? note "Exercise 2: an ISR-safe structured logger"
    ```c
    /* log_ring.h */
    #ifndef LOG_RING_H
    #define LOG_RING_H

    #include <stdatomic.h>
    #include <stdbool.h>
    #include <stdint.h>

    struct log_record {
        uint32_t timestamp;
        uint16_t event;
        int16_t value;
    };

    #define LOG_RING_SIZE 4u                    /* power of two */

    /* One producer (a single ISR priority) and one consumer (the log task). */
    struct log_ring {
        struct log_record records[LOG_RING_SIZE];
        _Atomic uint32_t head;                  /* written only by the producer */
        _Atomic uint32_t tail;                  /* written only by the consumer */
        _Atomic uint32_t dropped;               /* written only by the producer */
    };

    /* Never blocks. When full, the new record is dropped and counted. */
    static inline bool log_ring_push(struct log_ring *ring, struct log_record record)
    {
        uint32_t head = atomic_load_explicit(&ring->head, memory_order_relaxed);

        if (head - atomic_load_explicit(&ring->tail, memory_order_acquire) == LOG_RING_SIZE) {
            uint32_t dropped = atomic_load_explicit(&ring->dropped, memory_order_relaxed);
            atomic_store_explicit(&ring->dropped, dropped + 1u, memory_order_relaxed);
            return false;
        }
        ring->records[head % LOG_RING_SIZE] = record;
        atomic_store_explicit(&ring->head, head + 1u, memory_order_release);
        return true;
    }

    static inline bool log_ring_pop(struct log_ring *ring, struct log_record *record)
    {
        uint32_t tail = atomic_load_explicit(&ring->tail, memory_order_relaxed);

        if (tail == atomic_load_explicit(&ring->head, memory_order_acquire)) {
            return false;
        }
        *record = ring->records[tail % LOG_RING_SIZE];
        atomic_store_explicit(&ring->tail, tail + 1u, memory_order_release);
        return true;
    }

    #endif
    ```

    ```c
    #include "log_ring.h"

    #include <assert.h>

    int main(void)
    {
        static struct log_ring ring;
        struct log_record out;

        for (uint16_t i = 0u; i < 6u; i++) {
            assert(log_ring_push(&ring, (struct log_record){ i, i, 0 }) == (i < 4u));
        }
        assert(ring.dropped == 2u);
        for (uint16_t i = 0u; i < 4u; i++) {
            assert(log_ring_pop(&ring, &out) && out.event == i);    /* the oldest are kept */
        }
        assert(!log_ring_pop(&ring, &out));
        return 0;
    }
    ```

    - **Drop newest** keeps the first events, which usually show the cause. Dropping the
      oldest would make the ISR write `tail`, and then the ring has two writers for it.
    - **Nested interrupts break the single-producer rule.** Use one ring per priority, or
      mask interrupts around the push.
    - Only plain atomic loads and stores are used, so it also works on a Cortex-M0, which has
      no atomic read-modify-write instructions.

??? note "Exercise 3: event IDs and a host decoder"
    On the target, `printf("dma error %d\n", code)` becomes one small record:

    <!-- c-check: skip -- statement fragment, not a translation unit -->
    ```c
    log_from_isr(LOG_DMA_ERROR, code);
    ```

    The strings exist only in the host decoder:

    ```c
    #include <inttypes.h>
    #include <stdint.h>
    #include <stdio.h>

    /* Wire format, little-endian: timestamp (4), event (2), value (2). */
    #define RECORD_SIZE 8

    static const char *event_name(unsigned int event)
    {
        switch (event) {
        case 1u: return "sensor timeout, channel";
        case 2u: return "DMA error, code";
        case 3u: return "configuration rejected, field";
        default: return NULL;
        }
    }

    int main(void)                              /* decoder < log.bin */
    {
        uint8_t r[RECORD_SIZE];

        while (fread(r, 1u, sizeof r, stdin) == sizeof r) {
            uint32_t time = r[0] | (uint32_t)r[1] << 8 | (uint32_t)r[2] << 16
                          | (uint32_t)r[3] << 24;
            unsigned int event = r[4] | (unsigned int)r[5] << 8;
            int value = r[6] | r[7] << 8;
            const char *name = event_name(event);

            if (value > INT16_MAX) {
                value -= 65536;
            }
            if (name != NULL) {
                printf("%10" PRIu32 " %s %d\n", time, name, value);
            } else {
                printf("%10" PRIu32 " unknown event %u, value %d\n", time, event, value);
            }
        }
        return 0;
    }
    ```

    The input `10 27 00 00 02 00 fd ff` prints `     10000 DMA error, code -3`. Event numbers
    are append-only, because old logs must stay readable. An unknown event is printed, not
    skipped: it means the decoder is older than the firmware.

??? note "Exercise 4: an assertion policy per build"
    | Build | On failure | Why |
    | --- | --- | --- |
    | Debug | stop in the debugger | the state can be inspected |
    | Production | save a fault record, go to the safe state, reset | nobody is watching |
    | Field recovery | save the record, stay in the recovery image | a reset loop would block the repair |

    One macro, one handler per build:

    ```c
    /* project_assert.h */
    #ifndef PROJECT_ASSERT_H
    #define PROJECT_ASSERT_H

    #include <stdint.h>

    /* Chosen at link time: assert_debug.c, assert_production.c, or assert_recovery.c. */
    _Noreturn void assert_failed(uint16_t module, uint16_t line);

    /* Each .c file defines MODULE_ID. The check is active in every build. */
    #define PROJECT_ASSERT(condition) \
        ((condition) ? (void)0 : assert_failed(MODULE_ID, (uint16_t)__LINE__))

    #endif
    ```

    The condition is evaluated in every build, so a side effect in it does not disappear with
    `NDEBUG`; it is still bad style. A module number replaces `__FILE__`, which would store
    path strings in flash. Input validation returns an error and never uses this macro.

??? note "Exercise 5: injected short writes, disconnect, and overflow"
    ```c
    #include <assert.h>
    #include <stddef.h>
    #include <string.h>

    /* Returns bytes accepted (may be fewer than length), or -1 if disconnected. */
    typedef int (*sink_fn)(const char *data, size_t length);

    struct logger {
        char pending[8];
        size_t used;
        unsigned int lost;
    };

    static void logger_put(struct logger *log, const char *data, size_t length)
    {
        if (length > sizeof log->pending - log->used) {
            log->lost++;                        /* whole message dropped */
            return;
        }
        memcpy(log->pending + log->used, data, length);
        log->used += length;
    }

    /* One attempt; unsent bytes stay pending for the next call. */
    static int logger_flush(struct logger *log, sink_fn sink)
    {
        int sent = sink(log->pending, log->used);

        if (sent < 0) {
            return -1;
        }
        log->used -= (size_t)sent;
        memmove(log->pending, log->pending + sent, log->used);
        return 0;
    }

    static char line[32];                       /* what arrived on the wire */

    static int short_sink(const char *data, size_t length)      /* at most 3 bytes per call */
    {
        size_t n = length < 3u ? length : 3u;

        strncat(line, data, n);
        return (int)n;
    }

    static int disconnected_sink(const char *data, size_t length)
    {
        (void)data;
        (void)length;
        return -1;
    }

    int main(void)
    {
        struct logger log = { .used = 0u };

        logger_put(&log, "hello", 5u);
        assert(logger_flush(&log, disconnected_sink) == -1 && log.used == 5u);  /* kept */
        logger_put(&log, "world", 5u);
        assert(log.lost == 1u && log.used == 5u);                               /* overflow */

        assert(logger_flush(&log, short_sink) == 0 && log.used == 2u);          /* short write */
        assert(logger_flush(&log, short_sink) == 0 && log.used == 0u);
        assert(strcmp(line, "hello") == 0);     /* nothing lost or repeated */
        return 0;
    }
    ```

    The logger never retries in a loop. A disconnected UART therefore costs one failed call,
    not a blocked task, and `lost` tells the reader that the log has gaps.

??? note "Exercise 6: a log review"
    | Log call | Problem | Fix |
    | --- | --- | --- |
    | `log("login %s / %s", user, password)` | secret | log only the result and a user ID |
    | `log("buffer at %p", buffer)` | address helps an attacker bypass ASLR | log a buffer index |
    | `log(message_from_peer)` | format-string attack | `log("%s", ...)` |
    | `log("peer says %s", text)` | unbounded, may contain line breaks | `%.32s`, and escape control characters |
    | `log("sample %d", x)` in a 10 kHz loop | timing, flooding | a counter, or one summary per second |

    Size the timing impact with the transport: at 115200 baud (8N1) one character takes about
    87 µs, so a blocking 40-character line costs about 3.5 ms.

## Common Mistakes

- Treating FILE streams and file descriptors as the same abstraction.
- Ignoring partial reads and writes.
- Passing a non-constant format string to printf.
- Using the wrong format specifier for a variadic argument.
- Calling strerror or errno-dependent code in an unsupported context.
- Using assertions for input validation or required side effects.
- Calling printf, malloc, or blocking I/O from an ISR.
- Assuming logs always survive a crash.
- Emitting secrets or unbounded user-controlled strings.
- Ignoring logger queue overflow and loss accounting.

## Debugging Checklist

1. Identify the I/O layer: ISO stream, POSIX descriptor, RTOS port, or hardware driver.
2. Check return values, partial results, EOF, and errno rules.
3. Verify formats with compiler warnings and correct headers.
4. Record context, blocking, allocation, and locking behavior.
5. Test full queues, disconnected devices, and fault-path resource loss.
6. Inspect the map file for formatted-I/O and floating-point footprint.
7. Capture structured fault evidence before attempting recovery.
8. Review diagnostic output for sensitive data and unbounded input.

## Related Topics

- [Standard Library And Ecosystem overview](./index.md)
- [Standard Library Overview](./standard-library-overview.md)
- [Memory And String APIs](./memory-and-string-apis.md)
- [POSIX And System Interfaces](./posix-and-system-interfaces.md)
- [Embedded libc Implementations](./embedded-libc.md)
- [C Programming](../index.md)

## References

- [ISO/IEC 9899 standards and drafts](https://open-std.org/jtc1/sc22/wg14/www/standards.html)
- [C11 public draft N1570](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf)
- [POSIX errno and I/O specifications](https://pubs.opengroup.org/onlinepubs/9799919799/functions/V2_chap02.html)
- [GCC format warnings](https://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html)
- [CERT C input/output rules](https://wiki.sei.cmu.edu/confluence/display/c)
