---
status: draft
reviewed: false
domain: c
difficulty: intermediate
last_reviewed: null
---

# Common Embedded Libraries

Embedded projects rarely use ISO C alone. They combine a compiler runtime, vendor SDK, board-support package, RTOS, networking and storage stacks, security libraries, protocol code, and test tools. Each dependency introduces APIs, memory ownership, configuration, licensing, update, and integration risk.

## Learning Objectives

- Classify common embedded library families.
- Evaluate APIs for footprint, timing, ownership, and execution context.
- Integrate vendor HALs and CMSIS-style interfaces without leaking them upward.
- Compare RTOS, networking, TLS, USB, CAN, filesystem, serialization, and test libraries.
- Pin versions and record configuration and licensing.
- Build project wrappers and fakes around third-party dependencies.

## Vendor HALs And BSPs

A vendor HAL commonly provides:

- clock and reset setup;
- GPIO, UART, SPI, I2C, ADC, timer, and DMA access;
- interrupt registration;
- startup files and linker scripts;
- device headers and register definitions;
- board and pin configuration.

Treat the HAL as target-specific. Keep it below a project port so application and protocol modules do not depend on vendor naming, global state, or callback conventions.

Validate:

- register access width and volatile behavior;
- interrupt and DMA ownership;
- error and timeout semantics;
- reinitialization and shutdown;
- generated configuration;
- version and silicon errata coverage.

CMSIS-style interfaces can standardize Cortex-M core and peripheral access, but CMSIS itself is not a complete application architecture. Check the device pack, compiler, startup, and vendor implementation.

## RTOS APIs

An RTOS supplies tasks, queues, semaphores, mutexes, timers, event flags, memory pools, and ISR-safe variants. The API contract includes priority, scheduling, blocking, timeout units, interrupt context, and object lifetime.

Never substitute a task API for an ISR API because the names look similar. Record whether a call can block, whether a timeout is tick-based, whether priority inheritance exists, and what happens during scheduler startup and shutdown.

A project wrapper can keep application policy portable:

~~~c
struct event_queue_port {
    int (*send)(void *context, const void *event, unsigned int timeout_ticks);
    int (*send_from_isr)(void *context, const void *event);
    int (*receive)(void *context, void *event, unsigned int timeout_ticks);
    void *context;
};
~~~

The wrapper must preserve distinctions that matter, especially ISR-safe and blocking behavior.

## FreeRTOS And Zephyr

FreeRTOS is often selected for a small kernel and explicit object APIs. Zephyr provides a broader integrated platform with device model, build/configuration system, drivers, networking, storage, and kernel services. The right choice depends on product requirements, certification strategy, team expertise, ecosystem, and memory budget.

For either system, evaluate:

- task and interrupt stack sizing;
- tick or tickless timing;
- queue and synchronization semantics;
- static versus dynamic object allocation;
- heap implementation and failure hooks;
- tracing and observability;
- SMP or multicore support;
- power management;
- update and security model;
- upstream maintenance and vendor patches.

Avoid sprinkling RTOS calls across portable domain code. Centralize task, time, and synchronization adapters.

## Networking And lwIP

A TCP/IP stack such as lwIP introduces packet buffers, ownership, callbacks, thread/core locking, timers, checksum, DMA, cache, and configuration constraints. A packet buffer is not automatically safe to retain or modify after handing it to the stack.

Define:

- which context may call the stack;
- who owns pbuf-like objects at each callback;
- when data is copied versus referenced;
- how link and interface state changes;
- timeout and retransmission policy;
- buffer pool exhaustion behavior;
- security and update requirements.

Keep protocol parsing separate from transport and use fuzzing and host tests for malformed packets.

## TLS Libraries

TLS libraries such as mbed TLS or wolfSSL add cryptographic computation, entropy, certificate parsing, key storage, random generators, buffers, and callbacks. Evaluate:

- hardware crypto integration;
- entropy source quality;
- certificate and key lifetime;
- secure zeroization;
- maximum handshake memory;
- blocking and timeout behavior;
- session and renegotiation policy;
- configuration reduction;
- vulnerability response and update process.

Never replace certificate validation with a “temporary” accept-all callback in production. Keep secrets out of logs and define failure behavior for entropy or storage faults.

## USB, CAN, And Device Protocols

USB stacks require endpoint buffers, descriptor ownership, control-transfer state, and interrupt/DMA rules. CAN stacks require mailbox/filter ownership, bus-off recovery, timing configuration, and frame validation.

For every stack, document:

- buffer ownership at ingress and egress;
- maximum frame and queue sizes;
- callback context;
- error and recovery states;
- concurrency and locking;
- static memory budget;
- versioned wire formats;
- test and analyzer strategy.

Use typed project interfaces rather than letting third-party structures spread across the application.

## Filesystems

FatFs and similar embedded filesystem libraries are useful on removable or flash-backed storage but add media, block-cache, locking, power-loss, and wear assumptions. Check:

- reentrancy configuration;
- sector size and alignment;
- cache flush and sync;
- file-system corruption recovery;
- allocation and fragmentation;
- long filename and Unicode options;
- power-fail atomicity;
- read-only and recovery modes.

A filesystem API does not guarantee durable data until the medium and synchronization policy say so.

## Serialization Libraries

Serialization tools such as nanopb, CBOR, or project-specific encoders can reduce protocol defects, but generated code and schema evolution are part of the ABI:

- bound decoded sizes;
- reject unknown or oversized input according to policy;
- version fields and compatibility;
- avoid unbounded allocation;
- define endianness and canonical encoding;
- test malformed and truncated messages;
- review generated source and configuration.

For very small fixed packets, explicit encoding may be clearer and smaller than a general framework.

## Test And Mocking Frameworks

Embedded test stacks commonly combine host unit tests, fake HALs, hardware-in-the-loop, Unity/CMock-style frameworks, property tests, fuzzers, and target smoke tests.

A useful test boundary:

~~~c
#include <stddef.h>
#include <stdint.h>

struct flash_port {
    int (*read)(void *context, uint32_t address,
                void *buffer, size_t length);
    int (*write)(void *context, uint32_t address,
                 const void *buffer, size_t length);
    void *context;
};
~~~

The same service can run against a memory fake, a fault-injecting fake, and real flash. Keep fakes honest: they should model the timing, alignment, failure, and ownership facts that the production code depends on.

## Dependency Evaluation

Before adopting a library, record:

- license and redistribution obligations;
- source provenance and version pinning;
- supported compilers and targets;
- maintenance activity and vulnerability response;
- API and ABI stability;
- static RAM, flash, stack, and heap cost;
- worst-case execution time;
- concurrency and ISR rules;
- configuration surface and generated code;
- test coverage and hardware validation;
- ability to remove, replace, or fork it.

A small library with a clear contract can be safer than a larger framework even when the framework has more features.

## Integration Strategy

Wrap third-party dependencies at a project boundary:

~~~c
#include <stddef.h>
#include <stdint.h>

struct network_port {
    int (*send)(void *context, const uint8_t *data, size_t length);
    int (*receive)(void *context, uint8_t *data, size_t capacity,
                   size_t *length);
    void *context;
};
~~~

The wrapper translates error codes, ownership, timing, and types. Keep vendor headers out of portable modules where possible. Pin configuration and generated artifacts with the dependency version.

## Exercises

1. Evaluate a vendor HAL with an API, ownership, timing, and version checklist.
2. Wrap one RTOS queue API and provide a host fake.
3. Model network packet-buffer ownership across receive, parse, and transmit.
4. Build a reduced TLS configuration and measure handshake memory and time.
5. Test filesystem power-loss behavior and synchronization policy.
6. Generate a bounded serialization schema and fuzz malformed input.
7. Compare a third-party mock with a hardware-in-the-loop test for the same failure.

### Model Answers

Try each exercise before opening its answer. Where an exercise asks you to build
something, the answer shows one good solution, not the only one.

??? note "Exercise 1: evaluating a vendor HAL call"
    Example: STM32Cube `HAL_UART_Transmit(&huart, data, size, timeout)` and its DMA variant.

    | Aspect | Finding | Action in the adapter |
    | --- | --- | --- |
    | API | returns `HAL_OK`, `HAL_ERROR`, `HAL_BUSY`, or `HAL_TIMEOUT` | translate to project statuses |
    | Partial result | on timeout the number of sent bytes is not returned | treat the frame as lost |
    | Ownership | blocking call: buffer is free on return; DMA variant: only after the completion callback | hold a "busy" flag until the callback |
    | Timing | polls until done or timed out; `HAL_MAX_DELAY` waits forever | never pass `HAL_MAX_DELAY` |
    | Context | the timeout uses the HAL tick; in an ISR that blocks the tick it never expires | task context only |
    | Callbacks | one weak function for all UARTs | dispatch by handle in one place |
    | Version | behavior changes between Cube releases | pin the release, read the silicon errata |

    Result: usable below a project port. The DMA variant on a core with a data cache also needs
    a cache clean before the transfer, which the HAL does not do.

??? note "Exercise 2: wrapping an RTOS queue, with a host fake"
    ```c
    #include <assert.h>
    #include <stddef.h>
    #include <string.h>

    struct event { unsigned int id; };

    enum queue_result { QUEUE_OK, QUEUE_FULL, QUEUE_EMPTY };

    struct event_queue_port {
        enum queue_result (*send)(void *context, const struct event *event,
                                  unsigned int timeout_ms);
        enum queue_result (*send_from_isr)(void *context, const struct event *event);
        enum queue_result (*receive)(void *context, struct event *event,
                                     unsigned int timeout_ms);
        void *context;
    };

    /* ---- host fake: like the real queue, but it can never wait ---- */
    struct fake_queue {
        struct event items[2];
        size_t count;
        int in_isr;                             /* set by a test that plays the ISR */
    };

    static enum queue_result push(struct fake_queue *q, const struct event *event)
    {
        if (q->count == sizeof q->items / sizeof q->items[0]) {
            return QUEUE_FULL;
        }
        q->items[q->count++] = *event;
        return QUEUE_OK;
    }

    static enum queue_result fake_send(void *context, const struct event *event,
                                       unsigned int timeout_ms)
    {
        struct fake_queue *q = context;

        (void)timeout_ms;
        assert(!q->in_isr);                     /* as strict as the target */
        return push(q, event);
    }

    static enum queue_result fake_send_from_isr(void *context, const struct event *event)
    {
        struct fake_queue *q = context;

        assert(q->in_isr);
        return push(q, event);
    }

    static enum queue_result fake_receive(void *context, struct event *event,
                                          unsigned int timeout_ms)
    {
        struct fake_queue *q = context;

        (void)timeout_ms;
        assert(!q->in_isr);
        if (q->count == 0u) {
            return QUEUE_EMPTY;
        }
        *event = q->items[0];
        memmove(&q->items[0], &q->items[1], --q->count * sizeof q->items[0]);
        return QUEUE_OK;
    }

    int main(void)
    {
        struct fake_queue fake = { .count = 0u };
        struct event_queue_port port = { fake_send, fake_send_from_isr, fake_receive, &fake };
        struct event out;

        assert(port.send(port.context, &(struct event){ 1u }, 0u) == QUEUE_OK);
        fake.in_isr = 1;
        assert(port.send_from_isr(port.context, &(struct event){ 2u }) == QUEUE_OK);
        assert(port.send_from_isr(port.context, &(struct event){ 3u }) == QUEUE_FULL);
        fake.in_isr = 0;
        assert(port.receive(port.context, &out, 0u) == QUEUE_OK && out.id == 1u);
        assert(port.receive(port.context, &out, 0u) == QUEUE_OK && out.id == 2u);
        assert(port.receive(port.context, &out, 0u) == QUEUE_EMPTY);
        return 0;
    }
    ```

    The FreeRTOS adapter for the ISR variant:

    <!-- c-check: skip -- needs the FreeRTOS headers -->
    ```c
    static enum queue_result rtos_send_from_isr(void *context, const struct event *event)
    {
        BaseType_t woken = pdFALSE;
        BaseType_t sent = xQueueSendFromISR((QueueHandle_t)context, event, &woken);

        portYIELD_FROM_ISR(woken);              /* switch at ISR exit if a task woke up */
        return sent == pdTRUE ? QUEUE_OK : QUEUE_FULL;
    }
    ```

    The port uses milliseconds, and the adapter converts with `pdMS_TO_TICKS`. If the port
    used ticks, a change of the tick rate would silently change every timeout.

??? note "Exercise 3: packet-buffer ownership"
    At every moment a buffer has exactly one owner, and every transfer is checked:

    ```c
    #include <assert.h>
    #include <stdbool.h>
    #include <stddef.h>

    enum owner { OWNER_POOL, OWNER_RX_DMA, OWNER_PARSER, OWNER_TX_DMA };

    struct packet {
        enum owner owner;
        unsigned char data[64];
    };

    static bool packet_move(struct packet *packet, enum owner from, enum owner to)
    {
        if (packet->owner != from) {
            return false;                       /* double free or use after hand-over */
        }
        packet->owner = to;
        return true;
    }

    int main(void)
    {
        struct packet p = { .owner = OWNER_POOL };

        assert(packet_move(&p, OWNER_POOL, OWNER_RX_DMA));      /* receive armed */
        assert(packet_move(&p, OWNER_RX_DMA, OWNER_PARSER));    /* receive complete */
        assert(packet_move(&p, OWNER_PARSER, OWNER_TX_DMA));    /* reply built in place */
        assert(!packet_move(&p, OWNER_PARSER, OWNER_POOL));     /* bug: parser frees it too */
        assert(packet_move(&p, OWNER_TX_DMA, OWNER_POOL));      /* transmit complete */
        return 0;
    }
    ```

    | Step | Error path |
    | --- | --- |
    | Pool to receive | pool empty: drop the frame and count it; do not wait in the ISR |
    | Parser | malformed packet: parser to pool, exactly once |
    | Transmit | failed start: ownership stays with the caller, who frees it |

    If owners change in different contexts, the check and the change must be one atomic step.
    The same model in lwIP: the `recv` callback owns the `pbuf` and must call `pbuf_free`,
    except when it returns an error other than `ERR_ABRT`; then the stack keeps it. `pbuf_ref`
    adds a second owner.

??? note "Exercise 4: a reduced TLS configuration"
    A starting point for a client with Mbed TLS 3.x (add to the default configuration):

    <!-- c-check: skip -- configuration fragment for Mbed TLS -->
    ```c
    #undef  MBEDTLS_SSL_SRV_C                       /* client only */
    #undef  MBEDTLS_SSL_RENEGOTIATION
    #define MBEDTLS_SSL_IN_CONTENT_LEN   4096       /* default 16384 */
    #define MBEDTLS_SSL_OUT_CONTENT_LEN  2048
    #define MBEDTLS_MEMORY_BUFFER_ALLOC_C           /* static heap, for the measurement */
    #define MBEDTLS_PLATFORM_MEMORY
    #define MBEDTLS_MEMORY_DEBUG
    ```

    Also remove the key exchanges, curves, and ciphers that your server does not use. Then
    measure one handshake with the real server and its real certificate chain:

    1. **Heap:** `mbedtls_memory_buffer_alloc_max_get` after the handshake gives the peak.
    2. **Stack:** paint the task stack; public-key operations dominate.
    3. **Time:** tick difference around `mbedtls_ssl_handshake`, with hardware crypto on and off.
    4. **Negative cases:** expired certificate, wrong host name, and unknown CA must all **fail**.

    The 4 KB input buffer is safe only if the server sends smaller records, by configuration or
    through the maximum fragment length extension. Otherwise the connection fails later, on the
    first large record. Never save memory by removing certificate verification.

??? note "Exercise 5: filesystem power-loss behavior"
    Test method: a fake medium stops writing after N bytes, and the test tries **every** N. The
    rule to check: after a restart, the old or the new value is readable, never a mixture. Here
    with a two-slot update:

    ```c
    #include <assert.h>
    #include <stddef.h>
    #include <stdint.h>
    #include <string.h>

    struct slot {
        uint32_t sequence;                      /* 0: never written */
        uint32_t value;
        uint32_t check;
    };

    static struct slot medium[2];
    static size_t bytes_left;                   /* power fails when this reaches 0 */

    static void medium_write(size_t index, const struct slot *slot)
    {
        size_t n = sizeof *slot < bytes_left ? sizeof *slot : bytes_left;

        memcpy(&medium[index], slot, n);        /* possibly a torn write */
        bytes_left -= n;
    }

    static uint32_t check_of(const struct slot *s)      /* use a CRC in a product */
    {
        return (s->sequence * 2654435761u) ^ (s->value + 0x5A5A5A5Au);
    }

    static int valid(const struct slot *s)
    {
        return s->sequence != 0u && s->check == check_of(s);
    }

    static const struct slot *newest(void)
    {
        const struct slot *a = &medium[0], *b = &medium[1];

        if (valid(a) && valid(b)) {
            return a->sequence > b->sequence ? a : b;
        }
        return valid(a) ? a : valid(b) ? b : NULL;
    }

    static void save(uint32_t value)
    {
        const struct slot *current = newest();
        struct slot next = { current == NULL ? 1u : current->sequence + 1u, value, 0u };

        next.check = check_of(&next);
        medium_write(current == &medium[0] ? 1u : 0u, &next);   /* never the valid slot */
    }

    int main(void)
    {
        for (size_t cut = 0u; cut <= sizeof(struct slot); cut++) {
            memset(medium, 0, sizeof medium);
            bytes_left = SIZE_MAX;
            save(111u);
            bytes_left = cut;
            save(222u);

            assert(newest() != NULL);
            assert(newest()->value == 111u || newest()->value == 222u);
            if (cut == sizeof(struct slot)) {
                assert(newest()->value == 222u);
            }
        }
        return 0;
    }
    ```

    For a real filesystem, put the same cut into its block-write function (`disk_write` in
    FatFs). The usual sequence on Linux is: write a temporary file, `fsync` it, `rename` it over
    the old one, `fsync` the directory. FatFs has `f_sync`, but its `f_rename` does not replace
    an existing file, so two files used as slots are simpler there. Finally, cut the real power
    on hardware: a storage device may report "written" while the data is still in its cache.

??? note "Exercise 6: a bounded schema and a fuzz target"
    ```text
    // sensor.proto                          // sensor.options (nanopb)
    syntax = "proto3";                       Report.name     max_size:16
    message Report {                         Report.samples  max_count:8
      uint32 id = 1;
      string name = 2;
      repeated sint32 samples = 3;
    }
    ```

    With both limits, nanopb generates fixed arrays: no callbacks and no `malloc`, and
    `sizeof(Report)` is the memory bound. The fuzz target:

    <!-- c-check: skip -- needs nanopb and the generated sensor.pb.h -->
    ```c
    #include <assert.h>
    #include <pb_decode.h>
    #include <string.h>
    #include "sensor.pb.h"

    int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)
    {
        Report report = Report_init_zero;
        pb_istream_t stream = pb_istream_from_buffer(data, size);

        if (pb_decode(&stream, Report_fields, &report)) {
            assert(report.samples_count <= 8u);
            assert(memchr(report.name, '\0', sizeof report.name) != NULL);
        }
        return 0;
    }
    ```

    Build it with `clang -fsanitize=fuzzer,address,undefined`, and start from a few valid
    messages plus every truncated prefix of them. A truncated message can still decode
    successfully, because protobuf fields are optional and there is no length or checksum. The
    transport must therefore detect truncation.

??? note "Exercise 7: a mock versus a hardware-in-the-loop test"
    Failure: "the I2C sensor does not acknowledge its address."

    | | Mock (CMock style) | Hardware in the loop |
    | --- | --- | --- |
    | Setup | `i2c_read` returns `NACK` on call 3 | a relay disconnects the sensor's SDA line |
    | Proves | the service retries, reports, and keeps its last value | the driver really produces that status, and the bus recovers |
    | Cannot find | a driver that returns `TIMEOUT` instead, a stuck bus | rare timing cases, unless they happen to occur |
    | Speed | milliseconds, in every commit | seconds to minutes, nightly |
    | Repeatable | exactly | mostly |

    Use both: the mock for every error path of the service, the hardware test for the few
    assumptions the mock makes. If the hardware shows different behavior, change the mock
    first, so that the unit tests fail before you fix the code.

## Common Mistakes

- Letting vendor or RTOS types leak through all application interfaces.
- Calling blocking APIs from interrupts.
- Ignoring queue, packet, DMA, or filesystem ownership.
- Treating a callback as synchronous when it is deferred.
- Enabling every library feature without measuring footprint.
- Accepting insecure TLS or serialization defaults.
- Assuming a filesystem sync equals power-loss durability.
- Failing to pin versions and generated configuration.
- Ignoring licensing, vulnerability response, and update paths.
- Writing fakes that are more permissive than production hardware.

## Debugging Checklist

1. Identify the exact library version, configuration, compiler, and target.
2. Trace ownership and context at every boundary.
3. Check static RAM, heap, stack, flash, and worst-case timing.
4. Validate ISR, task, callback, and locking rules.
5. Inject allocation, queue, media, link, crypto, and hardware failures.
6. Compare fake behavior with production constraints.
7. Review generated code, schemas, linker sections, and license metadata.
8. Test upgrade, downgrade, recovery, and removal of the dependency.

## Related Topics

- [Standard Library And Ecosystem overview](./index.md)
- [Embedded libc Implementations](./embedded-libc.md)
- [POSIX And System Interfaces](./posix-and-system-interfaces.md)
- [Modular Design And APIs](../modular-design-and-apis/index.md)
- [Embedded C And Hardware](../embedded-c-and-hardware/index.md)
- [Correctness, Quality, And Security](../correctness-quality-and-security/index.md)
- [C Programming](../index.md)

## References

- [CMSIS documentation](https://arm-software.github.io/CMSIS_5/General/html/index.html)
- [FreeRTOS documentation](https://www.freertos.org/Documentation/02-Kernel/02-Kernel-features/00-Developer-docs)
- [Zephyr documentation](https://docs.zephyrproject.org/latest/)
- [lwIP documentation](https://www.nongnu.org/lwip/)
- [Mbed TLS documentation](https://mbed-tls.readthedocs.io/en/latest/)
- [FatFs documentation](https://elm-chan.org/fsw/ff/)
- [nanopb documentation](https://jpa.kapsi.fi/nanopb/)
