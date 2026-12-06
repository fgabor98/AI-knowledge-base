---
status: draft
reviewed: false
domain: c
difficulty: intermediate
last_reviewed: null
---

# APIs And Opaque Types

An API is a contract between a caller and an implementation. The function signature is only one part of that contract. A robust C API also defines representation visibility, ownership, valid states, error behavior, timing, reentrancy, execution context, and versioning.

Opaque types are one of C’s strongest techniques for keeping representation private while allowing efficient, type-checked access.

## Learning Objectives

- Separate public declarations from private representations.
- Design opaque handles and lifecycle functions.
- Document pointer, length, ownership, and context rules.
- Build initialization and shutdown contracts.
- Use versioned structures without unsafe size assumptions.
- Evaluate API stability across compilers, ABIs, boards, and product releases.

## Public And Private Boundaries

A public header should expose only what callers need:

~~~c
/* sensor.h */
#ifndef SENSOR_H
#define SENSOR_H

#include <stddef.h>
#include <stdint.h>

struct sensor;

enum sensor_result {
    SENSOR_OK,
    SENSOR_BAD_ARGUMENT,
    SENSOR_NOT_READY,
    SENSOR_IO_ERROR
};

struct sensor *sensor_create(void);
void sensor_destroy(struct sensor *sensor);
enum sensor_result sensor_read(struct sensor *sensor,
                               int16_t *temperature);
void sensor_close(struct sensor *sensor);

#endif
~~~

The representation of struct sensor is private. Callers can pass a pointer but cannot allocate it by value, access members, or apply sizeof. This prevents callers from depending on layout.

The source file completes the type:

~~~c
#include "sensor.h"

struct sensor {
    uint32_t state;
    uint8_t channel;
};
~~~

Private representation allows the implementation to add fields, change layout, or move from a structure to a handle table without recompiling callers against a leaked layout, although ABI and allocation policy still matter.

## Opaque Handles

A handle can be an opaque pointer, an integer token, or a structure containing validation information:

~~~c
typedef struct uart uart_t;

uart_t *uart_open(unsigned int instance);
void uart_close(uart_t *uart);
~~~

Opaque pointers are convenient when the implementation allocates or owns a context. Integer handles can make stale-handle detection and table ownership explicit, but they require a defined namespace, width, and validation policy.

Do not expose a void pointer as an opaque handle unless losing type checking is intentional. A named incomplete structure gives callers useful diagnostics.

## Lifecycle Contracts

Define the lifecycle as a state machine:

| State | Allowed operations | Ownership |
| --- | --- | --- |
| Uncreated | create/open only | No handle exists |
| Created | configure, query, start | Module owns internal state |
| Active | read/write/service/stop | Hardware or task may be active |
| Quiescing | stop, flush, close | No new asynchronous work |
| Destroyed | None | All pointers and callbacks are invalid |

Initialization should be explicit about repeated calls:

~~~c
#include "sensor.h"

enum sensor_result sensor_init(struct sensor *sensor);
enum sensor_result sensor_start(struct sensor *sensor);
enum sensor_result sensor_stop(struct sensor *sensor);
void sensor_deinit(struct sensor *sensor);
~~~

State checks should reject invalid transitions rather than relying on callers to remember hidden order. Deinitialization must stop interrupts, DMA, callbacks, and worker tasks before releasing the context.

## Pointer And Length Contracts

Make bounds and mutability visible:

<!-- c-check: skip -- declaration excerpt; struct packet and enum packet_result belong to a packet module not shown -->

~~~c
enum packet_result packet_parse(const uint8_t *data,
                                size_t length,
                                struct packet *result);

enum packet_result packet_encode(uint8_t *destination,
                                 size_t capacity,
                                 const struct packet *packet,
                                 size_t *written);
~~~

Document whether null is permitted for an empty input, whether result is unchanged on failure, whether written is required, and whether packet contains borrowed pointers.

Avoid APIs that accept an unbounded pointer and rely on a convention known only to the implementation.

## Versioned Structures

When a structure crosses a module, plugin, bootloader, or firmware boundary, include a size or version field:

~~~c
#include <stdint.h>

struct driver_config {
    uint32_t size;
    uint32_t version;
    uint32_t flags;
    uint32_t baud_rate;
};

#define DRIVER_CONFIG_INIT \
    { sizeof(struct driver_config), 1u, 0u, 115200u }
~~~

The callee can accept older sizes and ignore fields introduced later, or reject unsupported versions. It must validate size before reading optional members; a pointer to a smaller object is not made safe by the structure declaration.

For a public ABI, also define packing, alignment, byte order, calling convention, error width, and ownership. A size field does not solve all ABI compatibility problems.

## Thread And Interrupt Contracts

Document context restrictions next to declarations:

~~~c
#include "sensor.h"

/* May block; task context only; not safe from an ISR. */
enum sensor_result sensor_read_blocking(struct sensor *sensor,
                                        int16_t *temperature);

/* Bounded; ISR-safe if the caller provides a valid preallocated result. */
enum sensor_result sensor_try_read(struct sensor *sensor,
                                   int16_t *temperature);
~~~

Comments are not a substitute for implementation, but they make review and static checks possible. Use separate functions when context restrictions materially differ.

## Error And Output Rules

A function should define whether outputs are written on failure. This convention is easy to test:

~~~c
#include <stdbool.h>
#include "sensor.h"

bool hardware_read(struct sensor *sensor, int16_t *temperature);

enum sensor_result sensor_read(struct sensor *sensor, int16_t *temperature)
{
    int16_t temporary;

    if (sensor == NULL || temperature == NULL) {
        return SENSOR_BAD_ARGUMENT;
    }

    if (!hardware_read(sensor, &temporary)) {
        return SENSOR_IO_ERROR;
    }

    *temperature = temporary;
    return SENSOR_OK;
}
~~~

The output is committed only after the operation succeeds. If partial results are useful, define which fields are valid and how the caller detects them.

## ABI And Representation

An API intended to cross a binary boundary must specify:

- language linkage and name mangling expectations;
- calling convention and symbol visibility;
- integer widths and signedness;
- structure alignment and packing;
- allocation and release functions;
- error representation;
- thread and callback rules;
- version negotiation;
- endianness and serialization.

Do not expose standard-library types, compiler-specific structures, or ownership-sensitive implementation types across an ABI without a deliberate compatibility policy.

## Testability

An API is easier to test when it separates policy from mechanisms:

~~~c
#include "sensor.h"

struct sensor_io {
    int (*read_raw)(void *context, uint16_t *value);
    uint32_t (*now_ticks)(void *context);
    void *context;
};

enum sensor_result sensor_sample(const struct sensor_io *io,
                                 int16_t *temperature);
~~~

A host test can provide deterministic read and time functions. A target adapter supplies registers and timer ticks. The public contract stays the same while hardware effects are isolated.

## Exercises

1. Design an opaque handle for a UART with create, configure, start, stop, and destroy operations.
2. Add a size and version field to a configuration structure and test older and newer callers.
3. Write an API contract for an asynchronous read including callback, buffer ownership, and shutdown.
4. Split a blocking function into task-context and bounded non-blocking variants.
5. Replace a concrete hardware dependency with a small injected port and a host fake.
6. Review an existing header and list every undocumented pointer, error, timing, and context assumption.

### Model Answers

Try each exercise before opening its answer. Where an exercise asks you to build
something, the answer shows one good solution, not the only one.

??? note "Exercise 1: an opaque UART handle"
    ```c
    /* uart.h */
    #ifndef UART_H
    #define UART_H

    #include <stdint.h>

    typedef struct uart uart_t;

    enum uart_result {
        UART_OK,
        UART_BAD_ARGUMENT,
        UART_BAD_STATE
    };

    struct uart_config {
        uint32_t baud;
        uint8_t data_bits;      /* 7 or 8 */
        uint8_t stop_bits;      /* 1 or 2 */
    };

    /*
     * Lifecycle: create -> configure (repeatable) -> start <-> stop -> destroy.
     * All calls: task context, one owner per handle, not thread-safe.
     */
    uart_t *uart_create(unsigned int instance);     /* NULL: no such instance, or already open */
    enum uart_result uart_configure(uart_t *uart, const struct uart_config *config); /* stopped only */
    enum uart_result uart_start(uart_t *uart);      /* needs a configuration */
    enum uart_result uart_stop(uart_t *uart);       /* returns after the IRQ is disabled */
    void uart_destroy(uart_t *uart);                /* stops first if needed; NULL is a no-op */

    #endif
    ```

    ```c
    /* uart.c */
    #include "uart.h"

    #include <stdbool.h>
    #include <stddef.h>

    #define UART_INSTANCES 2u

    enum uart_state { UART_CLOSED, UART_CREATED, UART_CONFIGURED, UART_ACTIVE };

    struct uart {
        enum uart_state state;
        unsigned int instance;
        struct uart_config config;
    };

    static struct uart uarts[UART_INSTANCES];     /* no heap: one slot per peripheral */

    static void hw_apply(unsigned int instance, const struct uart_config *config)
    {
        (void)instance; (void)config;             /* registers on target, a fake on host */
    }

    static void hw_enable(unsigned int instance, bool on)
    {
        (void)instance; (void)on;
    }

    uart_t *uart_create(unsigned int instance)
    {
        if (instance >= UART_INSTANCES || uarts[instance].state != UART_CLOSED) {
            return NULL;
        }
        uarts[instance] = (struct uart){ .state = UART_CREATED, .instance = instance };
        return &uarts[instance];
    }

    enum uart_result uart_configure(uart_t *uart, const struct uart_config *config)
    {
        if (uart == NULL || config == NULL || config->baud == 0u
            || (config->data_bits != 7u && config->data_bits != 8u)
            || (config->stop_bits != 1u && config->stop_bits != 2u)) {
            return UART_BAD_ARGUMENT;
        }
        if (uart->state != UART_CREATED && uart->state != UART_CONFIGURED) {
            return UART_BAD_STATE;
        }
        uart->config = *config;
        hw_apply(uart->instance, config);
        uart->state = UART_CONFIGURED;
        return UART_OK;
    }

    enum uart_result uart_start(uart_t *uart)
    {
        if (uart == NULL) {
            return UART_BAD_ARGUMENT;
        }
        if (uart->state != UART_CONFIGURED) {
            return UART_BAD_STATE;
        }
        hw_enable(uart->instance, true);
        uart->state = UART_ACTIVE;
        return UART_OK;
    }

    enum uart_result uart_stop(uart_t *uart)
    {
        if (uart == NULL) {
            return UART_BAD_ARGUMENT;
        }
        if (uart->state != UART_ACTIVE) {
            return UART_BAD_STATE;
        }
        hw_enable(uart->instance, false);
        uart->state = UART_CONFIGURED;
        return UART_OK;
    }

    void uart_destroy(uart_t *uart)
    {
        if (uart == NULL) {
            return;
        }
        if (uart->state == UART_ACTIVE) {
            (void)uart_stop(uart);
        }
        uart->state = UART_CLOSED;
    }
    ```

    ```c
    /* uart_test.c */
    #include "uart.h"

    #include <assert.h>
    #include <stddef.h>

    int main(void)
    {
        const struct uart_config config = { 115200u, 8u, 1u };
        const struct uart_config bad = { 115200u, 9u, 1u };
        uart_t *uart = uart_create(0u);

        assert(uart != NULL);
        assert(uart_create(0u) == NULL);                        /* one owner */
        assert(uart_create(7u) == NULL);                        /* no such instance */
        assert(uart_start(uart) == UART_BAD_STATE);             /* not configured yet */
        assert(uart_configure(uart, &bad) == UART_BAD_ARGUMENT);
        assert(uart_configure(uart, &config) == UART_OK);
        assert(uart_start(uart) == UART_OK);
        assert(uart_configure(uart, &config) == UART_BAD_STATE); /* not while active */
        assert(uart_stop(uart) == UART_OK);
        assert(uart_stop(uart) == UART_BAD_STATE);
        assert(uart_start(uart) == UART_OK);
        uart_destroy(uart);                                     /* stops, then releases */
        uart = uart_create(0u);                                 /* the slot is free again */
        assert(uart != NULL);
        uart_destroy(uart);
        uart_destroy(NULL);
        return 0;
    }
    ```

    The test passes under ASan and UBSan. The design choices:

    - **Static pool, no heap:** one slot per peripheral, so `uart_create` doubles as the
      "already open" check, and the module works where `malloc` is forbidden. Callers
      still cannot see `struct uart` or apply `sizeof` to it.
    - **The state machine is in the module:** every call checks the state, so calling
      start before configure is a status code, not a hardware fault.
    - **`uart_destroy` stops first:** destroying an active UART is the common shutdown
      path, so the module handles it instead of returning an error the caller may ignore.
    - **Limit:** a pointer into the pool cannot detect a stale handle after the slot is
      reused. A handle that packs the slot index and a generation counter into an integer
      can, as [Callbacks exercise 2](callbacks-and-function-tables.md#model-answers) does
      for completions.

??? note "Exercise 2: a configuration structure with size and version"
    ```c
    #include <assert.h>
    #include <stddef.h>
    #include <stdint.h>
    #include <string.h>

    /* ---- driver_config.h, version 2 ---- */
    struct driver_config {
        uint32_t size;              /* sizeof the caller's structure */
        uint32_t version;           /* header version the caller was built with */
        uint32_t flags;
        uint32_t baud_rate;
        uint32_t rx_timeout_ms;     /* added in version 2 */
    };

    #define DRIVER_CONFIG_V1_SIZE offsetof(struct driver_config, rx_timeout_ms)
    #define DRIVER_CONFIG_INIT \
        { sizeof(struct driver_config), 2u, 0u, 115200u, 20u }

    enum driver_result { DRIVER_OK, DRIVER_BAD_ARGUMENT, DRIVER_UNSUPPORTED };

    /* ---- driver.c ---- */
    static struct driver_config active;

    enum driver_result driver_configure(const struct driver_config *config)
    {
        struct driver_config local = { .rx_timeout_ms = 20u };     /* defaults for old callers */
        uint32_t caller_size;
        size_t size;

        if (config == NULL) {
            return DRIVER_BAD_ARGUMENT;
        }
        memcpy(&caller_size, config, sizeof caller_size);   /* the one field every version has */
        if (caller_size < DRIVER_CONFIG_V1_SIZE) {
            return DRIVER_BAD_ARGUMENT;
        }
        size = caller_size;
        if (size > sizeof local) {
            /* A newer caller: accept only if every field this version does not know is zero. */
            const unsigned char *extra = (const unsigned char *)config + sizeof local;

            for (size_t i = 0; i < size - sizeof local; i++) {
                if (extra[i] != 0u) {
                    return DRIVER_UNSUPPORTED;
                }
            }
            size = sizeof local;
        }
        memcpy(&local, config, size);       /* never reads past the caller's object */
        if (local.baud_rate == 0u) {
            return DRIVER_BAD_ARGUMENT;
        }
        active = local;
        return DRIVER_OK;
    }

    /* ---- tests: callers built against other versions of the header ---- */
    struct driver_config_v1 { uint32_t size, version, flags, baud_rate; };
    struct driver_config_v3 { uint32_t size, version, flags, baud_rate, rx_timeout_ms, tx_fifo_depth; };

    int main(void)
    {
        struct driver_config_v1 old = { sizeof old, 1u, 0u, 9600u };
        struct driver_config current = DRIVER_CONFIG_INIT;
        struct driver_config_v3 newer = { sizeof newer, 3u, 0u, 57600u, 5u, 0u };

        assert(driver_configure((const struct driver_config *)&old) == DRIVER_OK);
        assert(active.baud_rate == 9600u && active.rx_timeout_ms == 20u);   /* default filled */

        assert(driver_configure(&current) == DRIVER_OK && active.baud_rate == 115200u);

        assert(driver_configure((const struct driver_config *)&newer) == DRIVER_OK);
        assert(active.baud_rate == 57600u && active.rx_timeout_ms == 5u);
        newer.tx_fifo_depth = 16u;                                  /* a feature v2 lacks */
        assert(driver_configure((const struct driver_config *)&newer) == DRIVER_UNSUPPORTED);
        assert(active.baud_rate == 57600u);                         /* nothing applied */

        old.size = 8u;
        assert(driver_configure((const struct driver_config *)&old) == DRIVER_BAD_ARGUMENT);
        return 0;
    }
    ```

    The test uses three structure types to stand for three versions of the header, so
    ASan checks that the driver never reads past a smaller caller's object. The rules:

    - **Size is the layout.** Copy `min(size, sizeof local)` bytes into a local with
      defaults already set. A v1 caller gets the default timeout, and no field beyond its
      size is read.
    - **A newer caller is accepted only if the extra bytes are zero.** A v3 caller
      that leaves the new field at 0 asks for nothing v2 cannot do. If it sets the field,
      the driver rejects the call instead of silently ignoring a request. Linux uses the
      same rule for `clone3` and `openat2`.
    - **The version is the meaning.** Bump it when a field's interpretation changes.
      Adding a field does not need a new version, because the size already shows it.
    - **The size is read with `memcpy`.** It is the one field every version has, and
      reading it as raw bytes avoids accessing a v1 object through the v2 type.

??? note "Exercise 3: a contract for an asynchronous read"
    ```c
    /* sensor_async.h */
    #ifndef SENSOR_ASYNC_H
    #define SENSOR_ASYNC_H

    #include <stddef.h>
    #include <stdint.h>

    struct sensor;

    enum sensor_async_result {
        SENSOR_ASYNC_OK,
        SENSOR_ASYNC_BAD_ARGUMENT,
        SENSOR_ASYNC_BUSY,          /* a read is already in flight */
        SENSOR_ASYNC_STOPPED,       /* sensor_async_stop() has run */
        SENSOR_ASYNC_IO_ERROR,
        SENSOR_ASYNC_CANCELLED
    };

    /*
     * Completion callback. Called exactly once per successfully started read.
     * result:   SENSOR_ASYNC_OK, SENSOR_ASYNC_IO_ERROR or SENSOR_ASYNC_CANCELLED.
     * received: bytes written to the buffer; may be nonzero even on error.
     * Context:  interrupt context, except for cancellation (see sensor_async_stop).
     *           Must not block. May start the next read; must not call sensor_async_stop.
     */
    typedef void (*sensor_read_done)(void *context, enum sensor_async_result result,
                                     size_t received);

    /*
     * Starts reading up to capacity bytes into buffer and returns at once.
     *
     * Returns SENSOR_ASYNC_OK if the read started: done will be called exactly once.
     * Any other result: nothing started, done is never called, buffer is untouched.
     *
     * buffer:   from a successful return until done runs, the buffer is OWNED BY THE DRIVER.
     *           The caller must not read, write, or free it, and it must outlive the call
     *           (not a local of a function that returns first). On DMA targets it must also
     *           be in DMA-capable memory and cache-line aligned. capacity >= 1.
     * done:     required (non-NULL).
     * context:  passed to done unchanged; must stay valid until done has returned.
     * Calls:    task or interrupt context; one read in flight per sensor.
     */
    enum sensor_async_result sensor_read_async(struct sensor *sensor,
                                               uint8_t *buffer, size_t capacity,
                                               sensor_read_done done, void *context);

    /*
     * Shutdown. Rejects new reads (SENSOR_ASYNC_STOPPED), cancels the read in flight, and
     * waits for it. If a read was pending, its done has run before this returns: with
     * SENSOR_ASYNC_CANCELLED from this task, or with its real result from the ISR if the
     * hardware finished first. On return the driver holds no reference to any buffer or
     * context, and both may be freed. Task context only; may block.
     */
    void sensor_async_stop(struct sensor *sensor);

    #endif
    ```

    What each part of the contract makes testable:

    | Clause | Test |
    | --- | --- |
    | done called exactly once per started read | count calls, including after cancel |
    | failure to start means no callback, buffer untouched | fill the buffer with a pattern, check it after `BUSY` |
    | buffer owned by the driver until done | an ASan test that frees the buffer early must fail |
    | stop waits for the in-flight read | after `sensor_async_stop` returns, fire the fake ISR and check that nothing runs |
    | done must not call stop | an assert in the driver catches the self-deadlock |

??? note "Exercise 4: blocking and non-blocking variants"
    ```c
    #include <assert.h>
    #include <stdatomic.h>
    #include <stdbool.h>
    #include <stddef.h>
    #include <stdint.h>

    enum temp_result { TEMP_OK, TEMP_BAD_ARGUMENT, TEMP_NOT_READY, TEMP_TIMEOUT };

    struct temp_port {
        uint32_t (*now_ms)(void *context);
        void (*wait_ms)(void *context, uint32_t limit_ms);  /* sleeps until an event or the limit */
        void *context;
    };

    struct temp_sensor {
        const struct temp_port *port;
        int16_t latest;
        atomic_bool ready;          /* set by the ISR after it writes latest */
    };

    /* Called by the conversion-complete interrupt. */
    void temp_sensor_isr(struct temp_sensor *sensor, int16_t value)
    {
        sensor->latest = value;
        atomic_store_explicit(&sensor->ready, true, memory_order_release);
    }

    /* Bounded: no loops, no waiting. Safe from an ISR or a task. */
    enum temp_result temp_try_read(struct temp_sensor *sensor, int16_t *temperature)
    {
        if (sensor == NULL || temperature == NULL) {
            return TEMP_BAD_ARGUMENT;
        }
        if (!atomic_load_explicit(&sensor->ready, memory_order_acquire)) {
            return TEMP_NOT_READY;
        }
        *temperature = sensor->latest;
        atomic_store_explicit(&sensor->ready, false, memory_order_relaxed);
        return TEMP_OK;
    }

    /* May block for up to timeout_ms. Task context only: never from an ISR. */
    enum temp_result temp_read_blocking(struct temp_sensor *sensor, int16_t *temperature,
                                        uint32_t timeout_ms)
    {
        const struct temp_port *port;
        uint32_t start;

        if (sensor == NULL || sensor->port == NULL) {
            return TEMP_BAD_ARGUMENT;
        }
        port = sensor->port;
        start = port->now_ms(port->context);
        for (;;) {
            enum temp_result result = temp_try_read(sensor, temperature);
            uint32_t elapsed = port->now_ms(port->context) - start;     /* wrap-safe */

            if (result != TEMP_NOT_READY) {
                return result;
            }
            if (elapsed >= timeout_ms) {
                return TEMP_TIMEOUT;
            }
            port->wait_ms(port->context, timeout_ms - elapsed);
        }
    }

    /* ---- host test: a fake clock, and an "interrupt" that fires during a wait ---- */
    struct fake {
        uint32_t now;
        unsigned int waits;
        unsigned int fire_on_wait;      /* 0: never */
        struct temp_sensor *sensor;
    };

    static uint32_t fake_now(void *context) { return ((struct fake *)context)->now; }

    static void fake_wait(void *context, uint32_t limit_ms)
    {
        struct fake *fake = context;

        fake->waits++;
        if (fake->waits == fake->fire_on_wait) {
            fake->now += 3u;
            temp_sensor_isr(fake->sensor, 215);
        } else {
            fake->now += limit_ms;          /* nothing happened: the whole limit passes */
        }
    }

    int main(void)
    {
        struct fake fake = { .now = UINT32_MAX - 1u };      /* start just before wrap-around */
        const struct temp_port port = { fake_now, fake_wait, &fake };
        struct temp_sensor sensor = { .port = &port };
        int16_t value = 0;

        fake.sensor = &sensor;
        assert(temp_try_read(&sensor, &value) == TEMP_NOT_READY);

        fake.fire_on_wait = 1u;
        assert(temp_read_blocking(&sensor, &value, 100u) == TEMP_OK && value == 215);

        fake.fire_on_wait = 0u;
        value = 0;
        assert(temp_read_blocking(&sensor, &value, 100u) == TEMP_TIMEOUT && value == 0);
        return 0;
    }
    ```

    `temp_try_read` is bounded: one atomic load and one copy, no loop. It is therefore
    safe in an ISR. `temp_read_blocking` is built on it, so the read logic exists only
    once, and the blocking part is only "wait and retry with a deadline". On an RTOS,
    `wait_ms` is a semaphore take with a timeout, and the ISR gives the semaphore. The
    test starts the fake clock two ticks before it wraps, which checks that
    `now - start` handles wrap-around. It also checks that a timeout leaves the output
    unwritten.

??? note "Exercise 5: a concrete dependency replaced by a port"
    Before, the conversion could only run on the board:

    <!-- c-check: skip -- target-only "before" code; ADC1 and HAL_GetTick come from the vendor HAL -->

    ```c
    int16_t sensor_sample(void)
    {
        uint32_t start = HAL_GetTick();

        while ((ADC1->SR & ADC_SR_EOC) == 0u) {
            if (HAL_GetTick() - start >= 10u) {
                return INT16_MIN;               /* magic value for "timeout" */
            }
        }
        return (int16_t)((int32_t)ADC1->DR * 2000 / 4095 - 500);
    }
    ```

    After, it uses the page's `struct sensor_io`, and the host test provides the
    hardware:

    ```c
    #include "sensor.h"

    #include <assert.h>
    #include <stddef.h>
    #include <stdint.h>

    struct sensor_io {
        int (*read_raw)(void *context, uint16_t *value);    /* 0: value valid; else not ready */
        uint32_t (*now_ticks)(void *context);
        void *context;
    };

    #define SAMPLE_TIMEOUT_TICKS 10u
    #define RAW_MAX 4095u

    /* Converts a 12-bit reading to tenths of a degree: 0 -> -50.0, 4095 -> +150.0. */
    enum sensor_result sensor_sample(const struct sensor_io *io, int16_t *temperature)
    {
        uint16_t raw;
        uint32_t start;

        if (io == NULL || io->read_raw == NULL || io->now_ticks == NULL || temperature == NULL) {
            return SENSOR_BAD_ARGUMENT;
        }
        start = io->now_ticks(io->context);
        while (io->read_raw(io->context, &raw) != 0) {
            if (io->now_ticks(io->context) - start >= SAMPLE_TIMEOUT_TICKS) {
                return SENSOR_NOT_READY;
            }
        }
        if (raw > RAW_MAX) {
            return SENSOR_IO_ERROR;         /* impossible for a 12-bit ADC: a wiring or bus fault */
        }
        *temperature = (int16_t)((int32_t)raw * 2000 / (int32_t)RAW_MAX - 500);
        return SENSOR_OK;
    }

    /* ---- host fake: scripted readings and a clock that advances on every query ---- */
    struct fake_adc {
        unsigned int busy_reads;    /* how many reads report "not ready" first */
        uint16_t raw;
        uint32_t ticks;
    };

    static int fake_read_raw(void *context, uint16_t *value)
    {
        struct fake_adc *adc = context;

        if (adc->busy_reads > 0u) {
            adc->busy_reads--;
            return 1;
        }
        *value = adc->raw;
        return 0;
    }

    static uint32_t fake_now(void *context)
    {
        return ((struct fake_adc *)context)->ticks++;
    }

    int main(void)
    {
        struct fake_adc adc = { 2u, 2048u, 0u };
        const struct sensor_io io = { fake_read_raw, fake_now, &adc };
        int16_t temperature = 1234;

        assert(sensor_sample(&io, &temperature) == SENSOR_OK && temperature == 500);   /* 50.0 */
        adc = (struct fake_adc){ 0u, 0u, 0u };
        assert(sensor_sample(&io, &temperature) == SENSOR_OK && temperature == -500);
        adc = (struct fake_adc){ 1000u, 0u, 0u };                        /* never ready */
        assert(sensor_sample(&io, &temperature) == SENSOR_NOT_READY && temperature == -500);
        adc = (struct fake_adc){ 0u, 0xFFFFu, 0u };                      /* stuck bus */
        assert(sensor_sample(&io, &temperature) == SENSOR_IO_ERROR && temperature == -500);
        return 0;
    }
    ```

    Besides the port, this version changes two other things. The magic `INT16_MIN` became a
    status, and the output is left unwritten on failure. The fake controls both the
    readings and the passage of time, so the timeout path runs in microseconds and gives
    the same result every run. The target adapter is now the only place that knows `ADC1`:
    its `read_raw` tests `ADC_SR_EOC` and reads `DR`, and its `now_ticks` wraps
    `HAL_GetTick`.

??? note "Exercise 6: reviewing an existing header"
    A header of the kind found in older driver code:

    ```c
    /* i2c_legacy.h */
    #ifndef I2C_H
    #define I2C_H

    #include <stdint.h>

    int i2c_init(int bus, int speed);
    int i2c_write(int bus, uint8_t addr, uint8_t *data, int len);
    int i2c_read_async(int bus, uint8_t addr, uint8_t *buf, int len, void (*done)(int));
    char *i2c_error_text(int bus);

    #endif
    ```

    | Declaration | What it does not say |
    | --- | --- |
    | all | which execution contexts may call it; whether two tasks may use one bus; whether calls block, and for how long |
    | all | what the `int` return means: 0 or 1 for success? negative errno? Is there a timeout status? |
    | `i2c_init` | units of `speed` (Hz? kHz? an enum index?); what a second call does; whether a de-init exists |
    | `i2c_write` | `data` is not `const`: does the driver modify it? `len` is signed: what does a negative value do? May `data` be NULL when `len` is 0? Is `addr` 7-bit or 8-bit (shifted)? |
    | `i2c_write` | on a NACK halfway through, how many bytes were sent? |
    | `i2c_read_async` | who owns `buf`, and until when; which context runs `done`; what `done`'s `int` means; no context pointer, so the callback needs a global; how to cancel; what shutdown does to a pending read |
    | `i2c_error_text` | who owns the returned string; is it static, per bus, overwritten by the next error; is it thread-safe; why is it not `const char *`? |
    | header | include guard `I2C_H` is generic enough to collide; no version or size information for an ABI boundary |

    Each row is either a contract comment or a type change: `const uint8_t *`,
    `size_t len`, a status enum, a callback with `void *context`, and
    `const char *` for the error text. The asynchronous read needs a full contract, as in
    exercise 3.

## Common Mistakes

- Exposing private structures in public headers without need.
- Returning a handle that can be used before initialization completes.
- Reading optional versioned fields before checking size.
- Allowing callers to retain borrowed pointers beyond their lifetime.
- Leaving output state undefined on failure.
- Using one API for incompatible blocking and interrupt-context contracts.
- Exposing compiler or libc-specific layout as a stable ABI accidentally.
- Destroying a context while callbacks, DMA, or tasks still reference it.
- Treating a version field as a complete ABI strategy.
- Using void pointers where an opaque typed handle would preserve safety.

## Debugging Checklist

1. Write the lifecycle states and allowed transitions.
2. Check every pointer, length, capacity, and output rule at the boundary.
3. Log handle creation, state changes, and destruction.
4. Validate version and size before reading optional data.
5. Test repeated initialization, partial initialization, shutdown, and stale handles.
6. Run host tests with fake ports and injected failures.
7. Inspect ABI layout and symbol visibility for binary interfaces.
8. Exercise callbacks and asynchronous operations during teardown.

## Related Topics

- [Modular Design And APIs overview](./index.md)
- [Translation Units And Headers](./translation-units-and-headers.md)
- [Ownership And Resource Lifetimes](./ownership-and-resource-lifetimes.md)
- [Error Handling](./error-handling.md)
- [Semantics And Memory](../semantics-and-memory/index.md)
- [Compilation, Linking, And ABI](../compilation-linking-and-abi/index.md)
- [C Programming](../index.md)

## References

- [ISO/IEC 9899 standards and drafts](https://open-std.org/jtc1/sc22/wg14/www/standards.html)
- [C11 public draft N1570](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf)
- [Clang attribute reference](https://clang.llvm.org/docs/AttributeReference.html)
- [GCC visibility options](https://gcc.gnu.org/onlinedocs/gcc/Code-Gen-Options.html)
