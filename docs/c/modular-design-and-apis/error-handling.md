---
status: draft
reviewed: false
domain: c
difficulty: intermediate
last_reviewed: null
---

# Error Handling

Error handling is part of the module contract, not an afterthought attached to a return statement. A useful error design preserves enough information for the caller to choose a safe response without exposing unstable implementation details.

Embedded systems need error policies for invalid input, unavailable hardware, timeouts, resource exhaustion, transient faults, permanent faults, and reset or recovery boundaries.

## Learning Objectives

- Choose status-code and error-enum designs.
- Separate success, absence, retryable failure, and fatal failure.
- Propagate errors without losing context.
- Define output validity on failure.
- Design bounded retry and timeout policies.
- Choose fail-safe, degraded, recovery, or reset behavior.

## Status Codes

A status type should communicate the operation’s result:

~~~c
/* sensor_status.h */
enum sensor_status {
    SENSOR_OK = 0,
    SENSOR_BAD_ARGUMENT,
    SENSOR_NOT_READY,
    SENSOR_TIMEOUT,
    SENSOR_CRC_ERROR,
    SENSOR_IO_ERROR,
    SENSOR_NO_MEMORY
};
~~~

Keep values stable when they cross a module or process boundary. Do not assume enum storage width for a binary ABI; use a fixed-width integer representation when required.

Reserve one success value and make failure values distinguishable. Do not overload a valid measurement with a magic error value unless the representation and range make that impossible to confuse.

## Result And Output Contracts

Return the primary status and write outputs only under a documented rule:

~~~c
#include <stdbool.h>
#include <stddef.h>
#include <stdint.h>
#include "sensor_status.h"

bool hardware_read(int16_t *value);

enum sensor_status sensor_read(int16_t *temperature)
{
    int16_t temporary;

    if (temperature == NULL) {
        return SENSOR_BAD_ARGUMENT;
    }
    if (!hardware_read(&temporary)) {
        return SENSOR_IO_ERROR;
    }

    *temperature = temporary;
    return SENSOR_OK;
}
~~~

The temporary prevents a failed operation from partially overwriting the caller’s previous result. If partial output is intentional, return a status that defines exactly which fields are valid.

For multiple outputs, use a result structure with validity rules rather than several unrelated out parameters.

## Error Propagation

Propagate errors at the layer that can make a decision:

<!-- c-check: skip -- application-layer excerpt; enum app_status and the sensor API are not defined on this page -->

~~~c
enum app_status application_start(void)
{
    enum sensor_status sensor_result = sensor_init();
    if (sensor_result != SENSOR_OK) {
        record_sensor_failure(sensor_result);
        return APP_SENSOR_FAILURE;
    }

    if (storage_mount() != 0) {
        sensor_deinit();
        return APP_STORAGE_FAILURE;
    }

    return APP_OK;
}
~~~

Do not collapse every failure into a generic error too early. Preserve the lower-level cause for diagnostics, but translate it into a stable domain-specific status at the boundary.

A useful error record contains operation, module, status, target identifier, timestamp, and recovery action. Avoid logging sensitive payloads or flooding a fault path.

## errno And Hosted Interfaces

The C and POSIX libraries commonly use errno or a return convention for errors. errno is thread-local in many hosted implementations, but it is not a universal ISO C error channel and may not exist in a freestanding environment.

Read or save errno immediately when an interface requires it:

~~~c
#include <errno.h>
#include <fcntl.h>
#include <unistd.h>

void log_open_failure(const char *path, int error);

int open_read_only(const char *path)
{
    int fd = open(path, O_RDONLY);
    if (fd < 0) {
        int saved_errno = errno;
        log_open_failure(path, saved_errno);
        return -saved_errno;
    }
    return fd;
}
~~~

Do not use errno for a driver API merely because it is familiar. A typed status can be smaller, deterministic, and easier to test on a microcontroller.

## Retry And Timeout Policy

Retries need a bounded policy:

~~~c
int device_read_once(void);
void wait_backoff(unsigned int attempt);

enum io_status {
    IO_OK,
    IO_TIMEOUT,
    IO_PERMANENT_FAILURE
};

enum io_status read_with_retry(unsigned int attempts)
{
    for (unsigned int attempt = 0u; attempt < attempts; ++attempt) {
        if (device_read_once() == 0) {
            return IO_OK;
        }

        wait_backoff(attempt);
    }

    return IO_TIMEOUT;
}
~~~

Define maximum attempts, total time, backoff, cancellation, watchdog servicing, and the fault classes that are retryable. Retrying a permanent configuration or safety fault can make recovery slower or unsafe.

Use wrap-safe time comparisons and avoid unbounded loops. An API should expose whether timeout means no progress, a hardware deadline, or a caller cancellation.

## Fail-Safe And Degraded Behavior

When an operation fails, choose among:

- fail safe: disable outputs or move to a known safe state;
- degrade: continue with reduced capability;
- retry: only for a bounded and recoverable condition;
- isolate: stop one subsystem while keeping others active;
- recover: reinitialize hardware or restart a worker;
- reset: use when state corruption or hardware lockup requires a clean boundary;
- report and continue: only when the failure is non-critical.

The policy belongs to the layer with system context. A low-level driver should report precise facts and perform only the safety actions it owns; application policy should decide whether to retry, degrade, or reset.

## Recovery Versus Reset

A recovery path should define what state is discarded and what remains:

~~~c
void link_stop(void);
void link_flush_queues(void);
void link_reset_peripheral(void);
int link_configure(void);
int link_start(void);

enum recovery_result {
    RECOVERY_OK,
    RECOVERY_FAILED
};

enum recovery_result recover_link(void)
{
    link_stop();
    link_flush_queues();
    link_reset_peripheral();

    if (link_configure() != 0) {
        return RECOVERY_FAILED;
    }

    return link_start() == 0 ? RECOVERY_OK : RECOVERY_FAILED;
}
~~~

If recovery fails repeatedly, use a bounded escalation policy. Preserve the original cause and recovery count so a watchdog reset does not erase the diagnosis.

## Assertions And Validation

Assertions are useful for programmer invariants:

~~~c
#include <assert.h>
#include <stddef.h>

struct queue {
    size_t count;
    size_t capacity;
    int *items;
};

void queue_push(struct queue *queue, int value)
{
    assert(queue != NULL);
    assert(queue->count < queue->capacity);
    queue->items[queue->count++] = value;
}
~~~

Do not use an assertion as the only defense against external input, hardware faults, or conditions that can occur in a production build where assertions are disabled. Validate untrusted data and handle operational failures explicitly.

## Error Context

When translating errors, preserve cause and context:

<!-- c-check: skip -- application-layer excerpt; enum app_status and the sensor API are not defined on this page -->

~~~c
struct error_info {
    enum sensor_status status;
    unsigned int operation;
    unsigned int retry_count;
};

enum app_status read_for_application(struct error_info *error)
{
    int16_t value;
    enum sensor_status status = sensor_read(&value);

    if (status != SENSOR_OK) {
        if (error != NULL) {
            error->status = status;
            error->operation = 1u;
            error->retry_count = 0u;
        }
        return APP_SENSOR_FAILURE;
    }

    publish_temperature(value);
    return APP_OK;
}
~~~

Do not expose a pointer to a stack-local error object. Decide whether error information is thread-local, returned by value, passed by output pointer, or stored in an owned diagnostic record.

## Exercises

1. Define a status enum for a UART transaction with invalid input, busy, timeout, framing error, and hardware fault.
2. Implement a function that preserves its output on every failure path.
3. Add bounded retry with a total deadline and cancellation.
4. Translate low-level errors into application statuses while retaining diagnostic cause.
5. Design fail-safe behavior for a sensor, motor, and communication subsystem.
6. Inject each error at initialization, operation, and shutdown and verify recovery order.

### Model Answers

Try each exercise before opening its answer. Where an exercise asks you to build
something, the answer shows one good solution, not the only one.

??? note "Exercise 1: a status enum for a UART transaction"
    ```c
    /* uart_status.h */
    #ifndef UART_STATUS_H
    #define UART_STATUS_H

    #include <stdbool.h>
    #include <stdint.h>

    /* Values are part of the ABI and the fault log: never renumber, only append. */
    enum uart_status {
        UART_STATUS_OK            = 0,
        UART_STATUS_INVALID_INPUT = 1,  /* caller bug: bad pointer, length, or configuration */
        UART_STATUS_BUSY          = 2,  /* transient: a transaction is already in progress */
        UART_STATUS_TIMEOUT       = 3,  /* transient: no progress before the deadline */
        UART_STATUS_FRAMING_ERROR = 4,  /* line noise or baud-rate mismatch; data discarded */
        UART_STATUS_HW_FAULT      = 5,  /* peripheral not responding; needs reset */
        UART_STATUS_COUNT
    };

    /* Stored and transmitted as this type, never as the enum (whose size is the compiler's choice). */
    typedef uint8_t uart_status_wire;

    _Static_assert(UART_STATUS_COUNT <= UINT8_MAX, "status must fit uart_status_wire");

    /* May the same request simply be tried again? A framing error is not included:
       the data is gone, and only the protocol layer can ask the peer to resend it. */
    static inline bool uart_status_is_retryable(enum uart_status status)
    {
        return status == UART_STATUS_BUSY || status == UART_STATUS_TIMEOUT;
    }

    #endif
    ```

    - **Explicit values** because the numbers end up in fault logs and on the wire. An
      unnumbered enum is renumbered silently when someone inserts a value in the middle.
    - **A fixed-width wire type** because `sizeof(enum uart_status)` is the compiler's choice
      (`-fshort-enums` makes it 1 byte; [case study 12](../failure-case-studies/12-enum-size-abi-drift.md)).
    - **One success value, and failures grouped by what the caller can do**: fix its own
      bug, wait, ask for a resend, or reset. The comments state that for each value, and
      `uart_status_is_retryable` puts it in code so callers do not each decide differently.

??? note "Exercise 2: output preserved on every failure path"
    ```c
    #include "uart_status.h"

    #include <assert.h>
    #include <stddef.h>
    #include <stdint.h>
    #include <string.h>

    #define FRAME_MAX 16u

    struct frame {
        uint8_t length;
        uint8_t payload[FRAME_MAX];
    };

    /* Reads exactly length bytes or fails. Supplied by the driver; faked below. */
    enum uart_status uart_read(uint8_t *data, size_t length);

    /* Frame: length byte, payload, XOR checksum. *frame is written only on UART_STATUS_OK. */
    enum uart_status uart_read_frame(struct frame *frame)
    {
        struct frame local;
        uint8_t checksum;
        uint8_t expected;
        enum uart_status status;

        if (frame == NULL) {
            return UART_STATUS_INVALID_INPUT;
        }
        status = uart_read(&local.length, 1u);
        if (status != UART_STATUS_OK) {
            return status;
        }
        if (local.length > FRAME_MAX) {
            return UART_STATUS_FRAMING_ERROR;
        }
        status = uart_read(local.payload, local.length);
        if (status != UART_STATUS_OK) {
            return status;
        }
        status = uart_read(&checksum, 1u);
        if (status != UART_STATUS_OK) {
            return status;
        }
        expected = local.length;
        for (size_t i = 0; i < local.length; i++) {
            expected ^= local.payload[i];
        }
        if (checksum != expected) {
            return UART_STATUS_FRAMING_ERROR;
        }
        *frame = local;                     /* the only write to the output */
        return UART_STATUS_OK;
    }

    /* ---- fake: a byte script, and a call number at which to fail ---- */
    static const uint8_t *script;
    static int fail_call = -1;
    static int calls;

    enum uart_status uart_read(uint8_t *data, size_t length)
    {
        if (calls++ == fail_call) {
            return UART_STATUS_TIMEOUT;
        }
        memcpy(data, script, length);
        script += length;
        return UART_STATUS_OK;
    }

    static enum uart_status run(const uint8_t *bytes, int fail_at, struct frame *frame)
    {
        script = bytes;
        fail_call = fail_at;
        calls = 0;
        return uart_read_frame(frame);
    }

    int main(void)
    {
        static const uint8_t good[] = { 2u, 0x10u, 0x20u, 2u ^ 0x10u ^ 0x20u };
        static const uint8_t bad_sum[] = { 2u, 0x10u, 0x20u, 0x00u };
        static const uint8_t too_long[] = { FRAME_MAX + 1u };
        struct frame frame, before;

        memset(&frame, 0xA5, sizeof frame);
        before = frame;

        for (int fail_at = 0; fail_at < 3; fail_at++) {         /* each of the three reads */
            assert(run(good, fail_at, &frame) == UART_STATUS_TIMEOUT);
            assert(memcmp(&frame, &before, sizeof frame) == 0);
        }
        assert(run(bad_sum, -1, &frame) == UART_STATUS_FRAMING_ERROR);
        assert(memcmp(&frame, &before, sizeof frame) == 0);
        assert(run(too_long, -1, &frame) == UART_STATUS_FRAMING_ERROR);
        assert(memcmp(&frame, &before, sizeof frame) == 0);
        assert(uart_read_frame(NULL) == UART_STATUS_INVALID_INPUT);

        assert(run(good, -1, &frame) == UART_STATUS_OK);
        assert(frame.length == 2u && frame.payload[1] == 0x20u);
        return 0;
    }
    ```

    The frame is assembled in `local` and copied out once. The test fills the output with
    a `0xA5` pattern and compares every byte after each failure: a timeout on each of the
    three reads, a bad checksum, an oversized length, and a NULL argument. A version that
    read straight into `frame->payload` would pass the success test and fail four of these.

??? note "Exercise 3: bounded retry with a total deadline and cancellation"
    ```c
    #include <assert.h>
    #include <stdatomic.h>
    #include <stdbool.h>
    #include <stddef.h>
    #include <stdint.h>

    enum io_status { IO_OK, IO_TRANSIENT, IO_PERMANENT, IO_TIMEOUT, IO_CANCELLED };

    struct retry_policy {
        unsigned int max_attempts;
        uint32_t deadline_ms;           /* total budget, measured from the first attempt */
        uint32_t backoff_ms;            /* first delay; doubled after each failure */
    };

    struct retry_port {
        enum io_status (*attempt)(void *context);           /* one bounded try */
        uint32_t (*now_ms)(void *context);
        void (*sleep_ms)(void *context, uint32_t ms);
        void *context;
    };

    enum io_status retry(const struct retry_policy *policy, const struct retry_port *port,
                         const atomic_bool *cancel)
    {
        const uint32_t start = port->now_ms(port->context);
        uint32_t backoff = policy->backoff_ms;
        enum io_status result = IO_TIMEOUT;

        for (unsigned int attempt = 0u; attempt < policy->max_attempts; attempt++) {
            uint32_t elapsed;

            if (atomic_load(cancel)) {
                return IO_CANCELLED;
            }
            result = port->attempt(port->context);
            if (result != IO_TRANSIENT) {
                return result;                          /* success, or not worth retrying */
            }
            elapsed = port->now_ms(port->context) - start;     /* wrap-safe */
            if (elapsed >= policy->deadline_ms) {
                return IO_TIMEOUT;
            }
            /* Never sleep past the deadline. */
            port->sleep_ms(port->context, backoff < policy->deadline_ms - elapsed
                                          ? backoff : policy->deadline_ms - elapsed);
            backoff = backoff > UINT32_MAX / 2u ? UINT32_MAX : backoff * 2u;
        }
        return IO_TIMEOUT;                              /* attempts exhausted */
    }

    /* ---- fake device and clock ---- */
    struct fake {
        uint32_t now;
        unsigned int attempts;
        unsigned int succeed_on;        /* 0: never */
        enum io_status failure;
        atomic_bool *cancel_after_first;
    };

    static enum io_status fake_attempt(void *context)
    {
        struct fake *fake = context;

        fake->now += 5u;                /* each try takes 5 ms */
        if (++fake->attempts == fake->succeed_on) {
            return IO_OK;
        }
        if (fake->cancel_after_first != NULL) {
            atomic_store(fake->cancel_after_first, true);   /* "another task cancels now" */
        }
        return fake->failure;
    }

    static uint32_t fake_now(void *context) { return ((struct fake *)context)->now; }
    static void fake_sleep(void *context, uint32_t ms) { ((struct fake *)context)->now += ms; }

    static enum io_status run(struct fake *fake, const struct retry_policy *policy, atomic_bool *cancel)
    {
        const struct retry_port port = { fake_attempt, fake_now, fake_sleep, fake };

        return retry(policy, &port, cancel);
    }

    int main(void)
    {
        const struct retry_policy policy = { 10u, 100u, 10u };
        atomic_bool cancel = false;

        struct fake third = { .now = UINT32_MAX - 20u, .succeed_on = 3u, .failure = IO_TRANSIENT };
        assert(run(&third, &policy, &cancel) == IO_OK && third.attempts == 3u);  /* across wrap */

        struct fake never = { .failure = IO_TRANSIENT };
        assert(run(&never, &policy, &cancel) == IO_TIMEOUT);
        assert(never.now <= 100u + 5u);             /* deadline, plus at most one attempt */

        struct fake broken = { .failure = IO_PERMANENT };
        assert(run(&broken, &policy, &cancel) == IO_PERMANENT && broken.attempts == 1u);

        struct fake cancelled = { .failure = IO_TRANSIENT, .cancel_after_first = &cancel };
        assert(run(&cancelled, &policy, &cancel) == IO_CANCELLED && cancelled.attempts == 1u);
        return 0;
    }
    ```

    The loop has three independent bounds: attempts, elapsed time, and cancellation.
    It also refuses to retry an error marked permanent. Points the test checks:

    - the clock starts 20 ms before `UINT32_MAX`, and `now - start` still measures
      correctly across the wrap;
    - the sleep is clipped to the remaining budget, so the total overshoots the deadline by
      at most one attempt (one attempt cannot be interrupted in this design);
    - cancellation is checked before each attempt, and is a different status from a
      timeout, so the caller can tell "gave up" from "was told to stop";
    - the backoff doubles without overflowing.

    On a target with a watchdog, `sleep_ms` is also where the task reports that it is
    still alive. Without that, a long retry budget can look like a hang.

??? note "Exercise 4: translating errors while keeping the cause"
    ```c
    #include "uart_status.h"

    #include <assert.h>
    #include <stddef.h>
    #include <stdint.h>

    /* What the application decides on: stable, few, and about the product, not the bus. */
    enum app_status {
        APP_OK,
        APP_RETRY_LATER,            /* transient; the caller may try again */
        APP_LINK_DOWN,              /* the peer or the cable is gone */
        APP_INTERNAL_ERROR          /* a bug or a broken part; report and reset */
    };

    enum module_id { MODULE_UART = 1, MODULE_SENSOR = 2 };

    /* What the fault log keeps: enough to diagnose without the original stack. */
    struct error_record {
        enum app_status status;
        uint8_t module;             /* enum module_id */
        uint8_t cause;              /* the module's own status value, e.g. enum uart_status */
        uint16_t operation;         /* call site or request ID */
    };

    static enum app_status app_status_from_uart(enum uart_status status)
    {
        switch (status) {
        case UART_STATUS_OK:
            return APP_OK;
        case UART_STATUS_BUSY:
        case UART_STATUS_TIMEOUT:
        case UART_STATUS_FRAMING_ERROR:
            return APP_RETRY_LATER;
        case UART_STATUS_HW_FAULT:
            return APP_LINK_DOWN;
        case UART_STATUS_INVALID_INPUT:
        case UART_STATUS_COUNT:
            break;
        }
        return APP_INTERNAL_ERROR;  /* invalid input is our bug; unknown values too */
    }

    enum app_status app_from_uart(enum uart_status status, uint16_t operation,
                                  struct error_record *record)
    {
        enum app_status result = app_status_from_uart(status);

        if (result != APP_OK && record != NULL) {
            *record = (struct error_record){ result, MODULE_UART, (uint8_t)status, operation };
        }
        return result;
    }

    int main(void)
    {
        struct error_record record = { 0 };

        assert(app_from_uart(UART_STATUS_OK, 7u, &record) == APP_OK && record.module == 0u);
        assert(app_from_uart(UART_STATUS_FRAMING_ERROR, 7u, &record) == APP_RETRY_LATER);
        assert(record.cause == UART_STATUS_FRAMING_ERROR && record.operation == 7u);
        assert(app_from_uart(UART_STATUS_HW_FAULT, 9u, &record) == APP_LINK_DOWN);
        assert(record.module == MODULE_UART && record.cause == UART_STATUS_HW_FAULT);
        assert(app_from_uart((enum uart_status)42, 9u, &record) == APP_INTERNAL_ERROR);
        assert(record.cause == 42u);                /* the unknown value is kept, not lost */
        return 0;
    }
    ```

    The application sees four statuses it can act on. The fault log keeps the module,
    the module's own status value, and the operation, so `APP_RETRY_LATER` caused by a
    framing error can still be told apart from one caused by a timeout. Two details:

    - `switch` with no `default` and `-Wswitch-enum`: adding a value to `enum uart_status`
      produces a warning here, so the mapping cannot silently fall out of date;
    - an unknown value maps to `APP_INTERNAL_ERROR`, and the raw number is still recorded
      (`cause == 42`), which is what the investigation needs.

??? note "Exercise 5: fail-safe behavior for three subsystems"
    For a device that drives a motor from a sensor reading, under commands from a host
    link:

    | Subsystem | Failure | Immediate action, by the driver | Policy, by the application | Escalation |
    | --- | --- | --- | --- | --- |
    | Sensor | out of range, stuck, or stale for more than 3 periods | report the status; do not invent a value | degrade: hold the last good value for at most 100 ms, then treat it as lost | sensor lost → motor safe stop |
    | Sensor | bus timeout | bounded retry (exercise 3) | none, unless the retries fail | reinitialize the bus once, then report the sensor as failed |
    | Motor | overcurrent or driver fault pin | **disable the PWM outputs in hardware** at once (the fault input cuts the outputs directly) | record, then stay stopped until an explicit operator reset | repeated faults → lock out until service |
    | Motor | position not reached in time | stop the move | ramp down and report | none: this is a mechanical problem, so it is reported, not retried |
    | Link | no valid command for 500 ms | none: the link driver cannot judge what that means | treat as "operator gone": ramp the motor to a stop | reconnect in the background; do not restart the motor automatically |
    | Link | CRC errors | drop the frame and count it | ask the host to resend | error rate above a threshold → link degraded |

    The design rules this follows:

    - The **safe state is defined by the motor**: outputs off (or a controlled ramp-down
      where coasting is dangerous). Every chain of failures ends there.
    - The driver acts alone only when waiting would cause damage. Disabling the PWM outputs
      on overcurrent cannot wait for a task. Everything else is reported upward.
    - **A missing input counts as a failure.** A stale reading or a silent link must time
      out into a failure. Otherwise the motor keeps running on old data.
    - **Recovery never restarts motion automatically**. A person, or a defined restart
      sequence, must confirm it.

??? note "Exercise 6: errors injected at init, operation, and shutdown"
    ```c
    #include <assert.h>
    #include <string.h>

    /* ---- fake hardware: every call appends a letter to the trace; bit n of fail_mask fails call n ---- */
    static char trace[32];
    static size_t trace_length;
    static unsigned int fail_mask;

    static int op(char name)
    {
        size_t index = trace_length;

        trace[trace_length++] = name;
        trace[trace_length] = '\0';
        return (fail_mask >> index) & 1u ? -1 : 0;
    }

    /* P/p power on/off, C/c configure/unconfigure, S/s start/stop, R read, X reset */

    /* Init: on failure, undo what succeeded, in reverse order. */
    int sensor_init(void)
    {
        if (op('P') != 0) {
            return -1;
        }
        if (op('C') != 0) {
            goto power_off;
        }
        if (op('S') != 0) {
            goto unconfigure;
        }
        return 0;
    unconfigure:
        (void)op('c');
    power_off:
        (void)op('p');
        return -1;
    }

    /* Shutdown: a failing step must not stop the rest. Report the first error. */
    int sensor_shutdown(void)
    {
        int first_error = 0;
        const char steps[] = { 's', 'c', 'p' };

        for (size_t i = 0; i < sizeof steps; i++) {
            if (op(steps[i]) != 0 && first_error == 0) {
                first_error = -1;
            }
        }
        return first_error;
    }

    /* Operation: a failed read triggers one recovery: stop, reset, configure, start. */
    int sensor_read(void)
    {
        if (op('R') == 0) {
            return 0;
        }
        (void)op('s');
        (void)op('X');
        if (op('C') != 0 || op('S') != 0) {
            return -2;                  /* recovery failed: escalate to the caller */
        }
        return -1;                      /* this read failed, but the sensor works again */
    }

    static const char *run(int (*step)(void), unsigned int fail, int *result)
    {
        trace_length = 0;
        trace[0] = '\0';
        fail_mask = fail;
        *result = step();
        return trace;
    }

    int main(void)
    {
        int result;

        /* init: fail each step in turn */
        assert(strcmp(run(sensor_init, 1u << 0, &result), "P") == 0 && result == -1);
        assert(strcmp(run(sensor_init, 1u << 1, &result), "PCp") == 0 && result == -1);
        assert(strcmp(run(sensor_init, 1u << 2, &result), "PCScp") == 0 && result == -1);
        assert(strcmp(run(sensor_init, 0u, &result), "PCS") == 0 && result == 0);

        /* operation: read fails, then recovery itself fails */
        assert(strcmp(run(sensor_read, 1u << 0, &result), "RsXCS") == 0 && result == -1);
        assert(strcmp(run(sensor_read, 1u << 0 | 1u << 3, &result), "RsXC") == 0 && result == -2);

        /* shutdown: every step still runs when one fails */
        for (unsigned int fail = 0; fail < 3u; fail++) {
            assert(strcmp(run(sensor_shutdown, 1u << fail, &result), "scp") == 0 && result == -1);
        }
        return 0;
    }
    ```

    Each fake call appends a letter to a trace, and a bit mask chooses which calls fail.
    Each test then compares the whole trace, which checks the *order* of recovery, not
    only the final result:

    | Injected at | Trace | Shows |
    | --- | --- | --- |
    | init, step 2 | `PCp` | only what succeeded is undone |
    | init, step 3 | `PCScp` | undone in reverse order |
    | read | `RsXCS` | one recovery, then success |
    | read, then configure during recovery | `RsXC` | recovery stops and escalates (`-2`) |
    | any shutdown step | `scp` | every later step still runs; the first error is returned |

    Shutdown is the case most code gets wrong: a `return` on the first failing step
    leaves the device powered. Shutdown is the one path where you keep going after an
    error.

## Common Mistakes

- Returning magic values that overlap valid results.
- Overwriting output before success is known.
- Collapsing every error into failure without cause.
- Retrying permanent or safety-critical failures.
- Using unbounded retry loops.
- Assuming errno exists or is stable in freestanding code.
- Disabling assertions and losing all input validation.
- Resetting without preserving the original fault context.
- Logging from an interrupt or fault path without a bounded strategy.
- Making a low-level module decide application policy it cannot know.

## Debugging Checklist

1. Enumerate every status and define its caller-visible meaning.
2. Check output validity on every return path.
3. Record operation, cause, context, retry count, and recovery action.
4. Test zero attempts, one attempt, timeout, cancellation, and permanent failure.
5. Verify retry time against watchdog and real-time budgets.
6. Fault-inject hardware, allocation, parsing, and shutdown failures.
7. Check that fail-safe actions execute before resource release.
8. Preserve diagnostic evidence across recovery and reset boundaries.

## Related Topics

- [Modular Design And APIs overview](./index.md)
- [APIs And Opaque Types](./api-and-opaque-types.md)
- [Ownership And Resource Lifetimes](./ownership-and-resource-lifetimes.md)
- [Correctness, Quality, And Security](../correctness-quality-and-security/index.md)
- [Embedded C And Hardware](../embedded-c-and-hardware/index.md)
- [C Programming](../index.md)

## References

- [ISO/IEC 9899 standards and drafts](https://open-std.org/jtc1/sc22/wg14/www/standards.html)
- [C11 public draft N1570](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf)
- [POSIX errno definitions](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/errno.h.html)
- [CERT C error-handling rules](https://wiki.sei.cmu.edu/confluence/display/c)
