---
status: draft
reviewed: false
domain: c
difficulty: intermediate
last_reviewed: null
---

# Architecture Patterns

Architecture is the arrangement of responsibilities and dependencies across modules. C does not force an object model or framework, so embedded teams can choose a style that fits timing, memory, hardware, and verification needs. The important property is that the chosen structure makes state, ownership, and change boundaries visible.

## Learning Objectives

- Separate policy, mechanism, platform, and application layers.
- Use ports and adapters to isolate hardware.
- Choose state-driven, event-driven, or table-driven structures deliberately.
- Apply dependency injection without unnecessary framework complexity.
- Recognize object-oriented patterns that fit C and those that obscure it.
- Keep compile-time configuration bounded and testable.

## Layered Architecture

A layered system often separates:

| Layer | Responsibility | Should know about |
| --- | --- | --- |
| Application policy | Product behavior and user-visible decisions | Domain services and stable interfaces |
| Domain/service | Reusable operations and state | Ports, data types, policies |
| Port/interface | Required operations and contracts | Abstract types and callbacks |
| Adapter/driver | Hardware or OS implementation | Platform APIs and device details |
| Board support | Startup, clocks, pins, interrupts, memory | Target hardware |
| Toolchain/runtime | ABI, libc, linker, startup | Compiler and platform |

Dependencies should normally point downward through interfaces. A service should not include a board register header merely to obtain a clock or GPIO operation.

A layer is useful only if it reduces change propagation. Artificial layers that merely forward every call add complexity without isolation.

## Ports And Adapters

A port defines what a module needs:

~~~c
#ifndef SENSOR_PORT_H
#define SENSOR_PORT_H

#include <stdint.h>

struct sensor_port {
    int (*read_raw)(void *context, uint16_t *value);
    uint32_t (*now_ticks)(void *context);
    void *context;
};

#endif
~~~

A target adapter supplies the operations:

<!-- c-check: skip -- target adapter excerpt; BOARD_ADC comes from the vendor device header -->

~~~c
static int board_read_raw(void *context, uint16_t *value)
{
    (void)context;
    *value = BOARD_ADC->DATA;
    return 0;
}
~~~

A host test supplies deterministic values and failures. The service layer should not care which adapter is installed.

Keep ports narrow. A table with dozens of unrelated operations is a disguised dependency on an entire platform.

## Driver And Hardware Abstraction

A driver should own hardware sequencing while exposing stable service behavior:

- validate arguments and state;
- configure registers and clocks;
- handle interrupts and DMA;
- translate hardware statuses;
- enforce access widths and barriers;
- expose bounded operations to callers;
- stop and quiesce hardware before release.

A hardware abstraction should preserve important semantics. Hiding a write-one-to-clear register behind a generic read-modify-write setter is a broken abstraction, not a clean one.

Keep register definitions at the hardware layer. Pass typed domain values upward rather than exposing volatile register structures to application policy.

## State Machines

State machines make legal transitions explicit:

~~~c
enum connection_state {
    CONNECTION_DOWN,
    CONNECTION_CONNECTING,
    CONNECTION_UP,
    CONNECTION_FAULT
};

enum connection_event {
    EVENT_START,
    EVENT_CONNECTED,
    EVENT_TIMEOUT,
    EVENT_STOP,
    EVENT_ERROR
};

enum connection_state connection_step(enum connection_state state,
                                      enum connection_event event)
{
    switch (state) {
    case CONNECTION_DOWN:
        return event == EVENT_START ? CONNECTION_CONNECTING : state;
    case CONNECTION_CONNECTING:
        if (event == EVENT_CONNECTED) {
            return CONNECTION_UP;
        }
        if (event == EVENT_TIMEOUT || event == EVENT_ERROR) {
            return CONNECTION_FAULT;
        }
        return state;
    case CONNECTION_UP:
        return event == EVENT_STOP ? CONNECTION_DOWN : state;
    case CONNECTION_FAULT:
        return event == EVENT_STOP ? CONNECTION_DOWN : state;
    }

    return CONNECTION_FAULT;
}
~~~

Separate the pure transition function from side effects where possible. That makes exhaustive transition tests easy and keeps hardware actions in an adapter or controller layer.

## Event-Driven Design

An event-driven module receives messages rather than being called for every detail:

~~~c
#include <stddef.h>
#include <stdint.h>

void process_sample(uint32_t value);
void complete_transfer(uint32_t value);
void handle_timeout(void);
void begin_shutdown(void);

enum event_type {
    EVENT_SAMPLE_READY,
    EVENT_TRANSFER_DONE,
    EVENT_TIMEOUT,
    EVENT_SHUTDOWN
};

struct event {
    enum event_type type;
    uint32_t value;
};

void service_event(const struct event *event)
{
    if (event == NULL) {
        return;
    }

    switch (event->type) {
    case EVENT_SAMPLE_READY:
        process_sample(event->value);
        break;
    case EVENT_TRANSFER_DONE:
        complete_transfer(event->value);
        break;
    case EVENT_TIMEOUT:
        handle_timeout();
        break;
    case EVENT_SHUTDOWN:
        begin_shutdown();
        break;
    }
}
~~~

Define queue capacity, event ownership, ordering, coalescing, overflow behavior, and execution context. An event queue is a resource and a backpressure boundary, not merely an array of structs.

## Table-Driven Design

A table can replace repeated conditionals:

~~~c
#include <stddef.h>
#include <stdint.h>

int handle_start(void *context, const uint8_t *data, size_t length);
int handle_stop(void *context, const uint8_t *data, size_t length);
int handle_status(void *context, const uint8_t *data, size_t length);

struct command_handler {
    unsigned int command;
    int (*handle)(void *context, const uint8_t *data, size_t length);
};

static const struct command_handler handlers[] = {
    {1u, handle_start},
    {2u, handle_stop},
    {3u, handle_status}
};

static int dispatch_command(unsigned int command, void *context,
                            const uint8_t *data, size_t length)
{
    for (size_t i = 0u; i < sizeof handlers / sizeof handlers[0]; ++i) {
        if (handlers[i].command == command) {
            return handlers[i].handle(context, data, length);
        }
    }
    return -1;
}
~~~

Validate tables at compile time where possible. Handle duplicate keys, null functions, unknown commands, and table versioning. A table can centralize policy, but it can also hide control flow from reviewers.

## Dependency Injection

Dependency injection means providing dependencies rather than constructing them inside the module:

~~~c
#include <stddef.h>

struct logger {
    void (*write)(void *context, const char *message);
    void *context;
};

struct controller {
    const struct logger *logger;
};

void controller_report(const struct controller *controller,
                       const char *message)
{
    if (controller != NULL && controller->logger != NULL
        && controller->logger->write != NULL) {
        controller->logger->write(controller->logger->context, message);
    }
}
~~~

In C, injection can be a function table, context pointer, allocator parameter, port structure, or compile-time selected implementation. Keep injected interfaces small and make the lifetime of the dependency at least as long as the consumer.

## Object-Oriented Patterns In C

Useful patterns include:

- opaque structs for encapsulation;
- function tables for polymorphic operations;
- context pointers for instance state;
- constructors and destructors for lifecycle;
- explicit interfaces for dependencies;
- composition rather than inheritance.

A common interface shape is:

~~~c
#include <stddef.h>
#include <stdint.h>

struct stream_ops {
    int (*read)(void *context, uint8_t *data, size_t capacity);
    int (*write)(void *context, const uint8_t *data, size_t length);
    void (*close)(void *context);
};

struct stream {
    const struct stream_ops *ops;
    void *context;
};
~~~

Do not imitate C++ mechanically. Function tables add indirection, expose ABI and lifetime concerns, and may be inappropriate in a tiny interrupt path. Use direct calls when the implementation is fixed and abstraction has no testing or replacement benefit.

## Compile-Time Configuration

Use compile-time configuration for structural differences:

- target memory map;
- available peripherals;
- buffer counts and sizes;
- optional protocol features;
- diagnostic level;
- safety profile.

Validate combinations:

<!-- c-check: expect-error -->

~~~c
#if defined(BOARD_SMALL) && defined(BOARD_LARGE)
#error "Select one board"
#endif

#if !defined(BOARD_SMALL) && !defined(BOARD_LARGE)
#error "No board selected"
#endif

#if defined(FEATURE_DMA) && !defined(HAS_DMA)
#error "DMA feature requires DMA hardware"
#endif
~~~

Use runtime configuration for values that can change without rebuilding. Do not multiply conditional branches across every module; centralize feature decisions and provide one tested configuration per supported product.

## Architecture Tradeoffs

Evaluate an abstraction by:

- binary size and call overhead;
- stack and static memory cost;
- worst-case latency;
- test isolation;
- dependency direction;
- fault containment;
- ABI and upgrade stability;
- debugging visibility;
- team comprehension;
- platform portability.

A senior design is not the most abstract design. It is the smallest structure that keeps important change, failure, timing, and ownership boundaries explicit.

## Exercises

1. Draw layers for a sensor product from application policy to register access.
2. Extract a hardware dependency into a port and implement a host fake.
3. Separate a state machine’s pure transitions from hardware side effects.
4. Design an event queue with explicit overflow and shutdown behavior.
5. Convert a conditional dispatch chain into a table and test duplicate or unknown keys.
6. Compare direct calls and a function table for code size and worst-case latency on the target.
7. Define compile-time configuration checks for two boards and one unsupported feature combination.

### Model Answers

Try each exercise before opening its answer. Where an exercise asks you to build
something, the answer shows one good solution, not the only one.

??? note "Exercise 1: layers of a sensor product"
    A temperature logger that samples an I2C sensor, applies alarm limits, and reports
    over a radio:

    ```mermaid
    flowchart TB
        A["Application policy<br/>alarm limits, reporting interval, what to do on failure"]
        S["Services<br/>sampling and filtering, alarm state machine, report encoder"]
        P["Ports (interfaces)<br/>sensor_port, clock_port, radio_port, storage_port"]
        D["Adapters and drivers<br/>tmp117 driver, I2C driver, radio driver, flash driver"]
        B["Board support<br/>pins, clocks, interrupt priorities, I2C bus 1 at 400 kHz"]
        R["Registers and runtime<br/>vendor headers, startup, linker script"]
        F["Host fakes<br/>scripted sensor, fake clock, recording radio"]
        A --> S --> P
        D -. implements .-> P
        F -. implements .-> P
        D --> B --> R
    ```

    How to read it:

    - **Arrows point at what a layer uses.** Nothing points up: the alarm logic never
      includes a driver header, and the driver never calls application policy.
    - **The ports belong to the services.** They are written in service terms
      ("read a temperature in hundredths of a degree") and not in hardware terms ("read
      register 0x00"). The drivers implement them, and so do the host fakes, so everything
      above the ports runs in host tests.
    - **Board support is the only layer that knows this PCB.** A new board revision
      changes it and nothing above it.
    - **Register access is at the bottom and stays there.** A `volatile` register
      structure must not appear in any header above the driver layer.

??? note "Exercise 2: a hardware dependency moved behind a port"
    [APIs exercise 5](api-and-opaque-types.md#model-answers) does this for an ADC.
    Here it is applied to a debounced button. The original read `GPIOA->IDR` and called
    `HAL_GetTick()` directly:

    ```c
    #include <assert.h>
    #include <stdbool.h>
    #include <stdint.h>

    /* The port: everything the debouncer needs from the board, and nothing more. */
    struct button_port {
        bool (*is_pressed)(void *context);
        uint32_t (*now_ms)(void *context);
        void *context;
    };

    #define DEBOUNCE_MS 20u

    struct debouncer {
        const struct button_port *port;
        bool stable;                /* the debounced state */
        bool candidate;             /* the raw state we are timing */
        uint32_t since;             /* when candidate was first seen */
    };

    /* Call periodically. Returns true once per accepted press. */
    bool debouncer_poll(struct debouncer *debouncer)
    {
        const struct button_port *port = debouncer->port;
        bool raw = port->is_pressed(port->context);
        uint32_t now = port->now_ms(port->context);

        if (raw != debouncer->candidate) {
            debouncer->candidate = raw;
            debouncer->since = now;
            return false;
        }
        if (raw != debouncer->stable && now - debouncer->since >= DEBOUNCE_MS) {
            debouncer->stable = raw;
            return raw;             /* report presses, not releases */
        }
        return false;
    }

    /* ---- host fake: a scripted input level per millisecond ---- */
    struct fake_button {
        const char *level;          /* one character per ms: '1' pressed, '0' released */
        uint32_t now;
    };

    static bool fake_is_pressed(void *context)
    {
        struct fake_button *fake = context;

        return fake->level[fake->now] == '1';
    }

    static uint32_t fake_now(void *context) { return ((struct fake_button *)context)->now; }

    static unsigned int count_presses(const char *level)
    {
        struct fake_button fake = { level, 0u };
        const struct button_port port = { fake_is_pressed, fake_now, &fake };
        struct debouncer debouncer = { &port, false, false, 0u };
        unsigned int presses = 0u;

        for (; level[fake.now] != '\0'; fake.now++) {
            presses += debouncer_poll(&debouncer);
        }
        return presses;
    }

    int main(void)
    {
        assert(count_presses("0000111111111111111111111111110000") == 1u);     /* clean press */
        assert(count_presses("0101101011111111111111111111111000") == 1u);     /* bounce, then press */
        assert(count_presses("0011111111000000000000000000000000") == 0u);     /* 8 ms glitch */
        assert(count_presses("1111111111111111111111100000000000"
                             "0000000000000000000001111111111111"
                             "1111111111111") == 2u);                          /* two presses */
        return 0;
    }
    ```

    The port has two functions because the debouncer needs two things: the input level
    and the time. The fake replays one character per millisecond. Bounce, glitches
    shorter than 20 ms, and repeated presses therefore become one-line test cases, which
    are nearly impossible to reproduce on purpose with a real button. The target adapter
    is two lines: `is_pressed` reads the GPIO bit (inverted, if the button pulls the pin
    low), and `now_ms` returns the tick counter.

??? note "Exercise 3: pure transitions, with side effects kept apart"
    ```c
    #include <assert.h>

    enum connection_state { CONNECTION_DOWN, CONNECTION_CONNECTING, CONNECTION_UP, CONNECTION_FAULT,
                            CONNECTION_STATE_COUNT };
    enum connection_event { EVENT_START, EVENT_CONNECTED, EVENT_TIMEOUT, EVENT_STOP, EVENT_ERROR,
                            EVENT_COUNT };
    enum connection_action { ACTION_NONE, ACTION_DIAL, ACTION_HANG_UP, ACTION_REPORT_FAULT };

    struct transition {
        enum connection_state next;
        enum connection_action action;
    };

    /* Pure: no I/O, no globals. The whole behavior is visible in the return value. */
    struct transition connection_step(enum connection_state state, enum connection_event event)
    {
        switch (state) {
        case CONNECTION_DOWN:
            if (event == EVENT_START) {
                return (struct transition){ CONNECTION_CONNECTING, ACTION_DIAL };
            }
            break;
        case CONNECTION_CONNECTING:
            if (event == EVENT_CONNECTED) {
                return (struct transition){ CONNECTION_UP, ACTION_NONE };
            }
            if (event == EVENT_TIMEOUT || event == EVENT_ERROR) {
                return (struct transition){ CONNECTION_FAULT, ACTION_REPORT_FAULT };
            }
            if (event == EVENT_STOP) {
                return (struct transition){ CONNECTION_DOWN, ACTION_HANG_UP };
            }
            break;
        case CONNECTION_UP:
            if (event == EVENT_STOP) {
                return (struct transition){ CONNECTION_DOWN, ACTION_HANG_UP };
            }
            if (event == EVENT_ERROR) {
                return (struct transition){ CONNECTION_FAULT, ACTION_REPORT_FAULT };
            }
            break;
        case CONNECTION_FAULT:
            if (event == EVENT_STOP) {
                return (struct transition){ CONNECTION_DOWN, ACTION_HANG_UP };
            }
            break;
        case CONNECTION_STATE_COUNT:
            return (struct transition){ CONNECTION_FAULT, ACTION_REPORT_FAULT };
        }
        return (struct transition){ state, ACTION_NONE };   /* event ignored in this state */
    }

    /* The controller: the only place that performs actions. */
    struct modem_port {
        void (*dial)(void *context);
        void (*hang_up)(void *context);
        void (*report_fault)(void *context);
        void *context;
    };

    void connection_handle(enum connection_state *state, enum connection_event event,
                           const struct modem_port *port)
    {
        struct transition t = connection_step(*state, event);

        switch (t.action) {
        case ACTION_DIAL:         port->dial(port->context);         break;
        case ACTION_HANG_UP:      port->hang_up(port->context);      break;
        case ACTION_REPORT_FAULT: port->report_fault(port->context); break;
        case ACTION_NONE:                                            break;
        }
        *state = t.next;
    }

    /* ---- exhaustive test: every state x event, against an expected table ---- */
    #define D CONNECTION_DOWN
    #define C CONNECTION_CONNECTING
    #define U CONNECTION_UP
    #define F CONNECTION_FAULT

    static const struct transition expected[CONNECTION_STATE_COUNT][EVENT_COUNT] = {
        /*        START                  CONNECTED          TIMEOUT                     STOP                   ERROR */
        [D] = { { C, ACTION_DIAL }, { D, ACTION_NONE }, { D, ACTION_NONE },          { D, ACTION_NONE },    { D, ACTION_NONE } },
        [C] = { { C, ACTION_NONE }, { U, ACTION_NONE }, { F, ACTION_REPORT_FAULT }, { D, ACTION_HANG_UP }, { F, ACTION_REPORT_FAULT } },
        [U] = { { U, ACTION_NONE }, { U, ACTION_NONE }, { U, ACTION_NONE },          { D, ACTION_HANG_UP }, { F, ACTION_REPORT_FAULT } },
        [F] = { { F, ACTION_NONE }, { F, ACTION_NONE }, { F, ACTION_NONE },          { D, ACTION_HANG_UP }, { F, ACTION_NONE } },
    };

    int main(void)
    {
        for (int s = 0; s < CONNECTION_STATE_COUNT; s++) {
            for (int e = 0; e < EVENT_COUNT; e++) {
                struct transition t = connection_step((enum connection_state)s, (enum connection_event)e);

                assert(t.next == expected[s][e].next && t.action == expected[s][e].action);
            }
        }
        return 0;
    }
    ```

    `connection_step` returns the next state *and* the action to perform. It is a pure
    function, so the test can try all 20 state and event pairs against a table in
    microseconds. `connection_handle` is the only code that touches the modem, and it
    has no decisions to test.

    Writing the expected table found a gap in the page's version: `EVENT_STOP` while
    `CONNECTION_CONNECTING` was ignored, so a connection attempt could not be stopped.
    Here it hangs up. An exhaustive table forces a decision for every cell. A
    `switch` only shows the cases somebody thought of.

??? note "Exercise 4: an event queue with explicit overflow and shutdown"
    ```c
    #include <assert.h>
    #include <pthread.h>
    #include <stdatomic.h>
    #include <stdbool.h>
    #include <stdint.h>

    struct event {
        uint8_t type;
        uint32_t value;
    };

    #define QUEUE_CAPACITY 8u       /* a power of two, so the free-running indices wrap cleanly */

    /*
     * One producer (an ISR) and one consumer (a task).
     * Overflow: the NEW event is dropped and counted; queued events are never overwritten.
     * Shutdown: stop the producer first (disable its interrupt), then queue_close().
     * The consumer drains what is left and then gets QUEUE_CLOSED.
     */
    struct event_queue {
        struct event items[QUEUE_CAPACITY];
        atomic_uint head;           /* next write; only the producer stores it */
        atomic_uint tail;           /* next read; only the consumer stores it */
        atomic_bool closed;
        atomic_uint dropped;
    };

    enum queue_result { QUEUE_OK, QUEUE_FULL, QUEUE_EMPTY, QUEUE_CLOSED };

    enum queue_result queue_post(struct event_queue *queue, struct event event)
    {
        unsigned int head = atomic_load_explicit(&queue->head, memory_order_relaxed);
        unsigned int tail = atomic_load_explicit(&queue->tail, memory_order_acquire);

        if (atomic_load_explicit(&queue->closed, memory_order_relaxed)) {
            return QUEUE_CLOSED;
        }
        if (head - tail == QUEUE_CAPACITY) {
            atomic_fetch_add_explicit(&queue->dropped, 1u, memory_order_relaxed);
            return QUEUE_FULL;
        }
        queue->items[head % QUEUE_CAPACITY] = event;
        atomic_store_explicit(&queue->head, head + 1u, memory_order_release);   /* publish */
        return QUEUE_OK;
    }

    enum queue_result queue_take(struct event_queue *queue, struct event *event)
    {
        unsigned int tail = atomic_load_explicit(&queue->tail, memory_order_relaxed);
        unsigned int head = atomic_load_explicit(&queue->head, memory_order_acquire);

        if (head == tail) {
            return atomic_load_explicit(&queue->closed, memory_order_acquire) ? QUEUE_CLOSED
                                                                              : QUEUE_EMPTY;
        }
        *event = queue->items[tail % QUEUE_CAPACITY];
        atomic_store_explicit(&queue->tail, tail + 1u, memory_order_release);   /* free the slot */
        return QUEUE_OK;
    }

    void queue_close(struct event_queue *queue)
    {
        atomic_store_explicit(&queue->closed, true, memory_order_release);
    }

    /* ---- tests ---- */
    static struct event_queue queue;

    static void *producer(void *arg)
    {
        (void)arg;
        for (uint32_t i = 0; i < 100000u; i++) {
            while (queue_post(&queue, (struct event){ 1u, i }) == QUEUE_FULL) {
            }
        }
        return NULL;
    }

    int main(void)
    {
        struct event event;
        pthread_t thread;

        /* overflow: 8 fit, the 9th and 10th are dropped and counted, order is kept */
        for (uint32_t i = 0; i < 10u; i++) {
            (void)queue_post(&queue, (struct event){ 0u, i });
        }
        assert(atomic_load(&queue.dropped) == 2u);
        for (uint32_t i = 0; i < 8u; i++) {
            assert(queue_take(&queue, &event) == QUEUE_OK && event.value == i);
        }
        assert(queue_take(&queue, &event) == QUEUE_EMPTY);

        /* two threads: every event arrives once, in order */
        pthread_create(&thread, NULL, producer, NULL);
        for (uint32_t expected = 0; expected < 100000u;) {
            if (queue_take(&queue, &event) == QUEUE_OK) {
                assert(event.value == expected);
                expected++;
            }
        }
        pthread_join(thread, NULL);

        /* shutdown: events queued before close are still delivered */
        (void)queue_post(&queue, (struct event){ 2u, 7u });
        queue_close(&queue);
        assert(queue_post(&queue, (struct event){ 2u, 8u }) == QUEUE_CLOSED);
        assert(queue_take(&queue, &event) == QUEUE_OK && event.value == 7u);
        assert(queue_take(&queue, &event) == QUEUE_CLOSED);
        return 0;
    }
    ```

    The policies are written in the comment at the top, because callers depend on
    them:

    - **Overflow drops the new event and counts it.** The producer is an ISR and cannot
      wait. Overwriting the oldest event would silently reorder history. The `dropped`
      counter makes overload visible in diagnostics. A queue of "sample ready" events
      could instead coalesce them into one, which is a different, equally explicit policy.
    - **Shutdown drains.** Events queued before `queue_close` are still delivered, then
      `QUEUE_CLOSED` tells the consumer to exit. The comment requires stopping the producer
      first. Otherwise an ISR that checked `closed` just before the close could publish
      an event after the consumer has left.

    The two-thread test sends 100,000 events through an 8-slot queue under TSan, which
    checks the acquire and release pairs on `head` and `tail`.

??? note "Exercise 5: a dispatch chain converted to a table"
    The chain it replaces:

    <!-- c-check: skip -- the "before" code; handlers as declared in the table version below -->

    ```c
    if (command == 0x01u) {
        result = handle_start(context, data, length);
    } else if (command == 0x02u) {
        result = handle_stop(context, data, length);
    } else if (command == 0x10u) {
        result = handle_status(context, data, length);
    } else {
        result = -1;
    }
    ```

    ```c
    #include <assert.h>
    #include <stdbool.h>
    #include <stddef.h>
    #include <stdint.h>

    typedef int (*command_fn)(void *context, const uint8_t *data, size_t length);

    struct command_handler {
        unsigned int command;
        command_fn handle;
    };

    #define DISPATCH_UNKNOWN (-100)         /* distinct from any handler's own error codes */

    static int handle_start(void *c, const uint8_t *d, size_t n) { (void)c; (void)d; (void)n; return 1; }
    static int handle_stop(void *c, const uint8_t *d, size_t n) { (void)c; (void)d; (void)n; return 2; }
    static int handle_status(void *c, const uint8_t *d, size_t n) { (void)c; (void)d; (void)n; return 3; }

    static const struct command_handler handlers[] = {
        { 0x01u, handle_start },
        { 0x02u, handle_stop },
        { 0x10u, handle_status },
    };

    #define HANDLER_COUNT (sizeof handlers / sizeof handlers[0])

    /* For a unit test or init: no NULL handlers, no key listed twice. */
    bool command_table_valid(const struct command_handler *table, size_t count)
    {
        for (size_t i = 0; i < count; i++) {
            if (table[i].handle == NULL) {
                return false;
            }
            for (size_t j = i + 1u; j < count; j++) {
                if (table[i].command == table[j].command) {
                    return false;   /* the second entry would never run */
                }
            }
        }
        return true;
    }

    int dispatch_command(const struct command_handler *table, size_t count, unsigned int command,
                         void *context, const uint8_t *data, size_t length)
    {
        for (size_t i = 0; i < count; i++) {
            if (table[i].command == command) {
                return table[i].handle(context, data, length);
            }
        }
        return DISPATCH_UNKNOWN;
    }

    int main(void)
    {
        static const struct command_handler duplicate[] = {
            { 0x01u, handle_start }, { 0x02u, handle_stop }, { 0x01u, handle_status },
        };
        static const struct command_handler missing[] = {
            { 0x01u, handle_start }, { 0x02u, NULL },
        };

        assert(command_table_valid(handlers, HANDLER_COUNT));
        assert(!command_table_valid(duplicate, 3u));
        assert(!command_table_valid(missing, 2u));

        assert(dispatch_command(handlers, HANDLER_COUNT, 0x02u, NULL, NULL, 0u) == 2);
        assert(dispatch_command(handlers, HANDLER_COUNT, 0x10u, NULL, NULL, 0u) == 3);
        assert(dispatch_command(handlers, HANDLER_COUNT, 0x03u, NULL, NULL, 0u) == DISPATCH_UNKNOWN);
        assert(dispatch_command(handlers, HANDLER_COUNT, 0u, NULL, NULL, 0u) == DISPATCH_UNKNOWN);
        return 0;
    }
    ```

    The table fixes some failure modes of the chain but adds others, and the test covers both:

    - **Duplicate keys:** a `switch` rejects a duplicate `case` label at compile time, but
      an `if` chain and a table accept one silently, and the second entry never runs.
      `command_table_valid` finds it, and its O(n²) loop costs nothing in a unit test.
    - **Unknown keys:** `-1` was ambiguous, because a handler can return it too.
      `DISPATCH_UNKNOWN` is a value no handler uses.
    - **NULL handlers:** impossible in a chain, possible in a table. Validated too.

    For a few dozen commands a linear scan is fine. For more, sort the table by key, check
    the order in the same test, and use a binary search.

??? note "Exercise 6: direct calls versus a function table, size and latency"
    A loop that reads a value through each kind of call:

    ```c
    #include <stdint.h>

    uint16_t adc_read(void);

    struct adc_ops {
        uint16_t (*read)(void *context);
    };

    uint32_t sum_direct(unsigned int count)
    {
        uint32_t sum = 0u;

        for (unsigned int i = 0; i < count; i++) {
            sum += adc_read();
        }
        return sum;
    }

    uint32_t sum_table(const struct adc_ops *ops, void *context, unsigned int count)
    {
        uint32_t sum = 0u;

        for (unsigned int i = 0; i < count; i++) {
            sum += ops->read(context);
        }
        return sum;
    }
    ```

    Measured on x86-64 with GCC 13 at `-Os`:

    ```text
    $ nm --size-sort -S calls.o
    0000000000000000 000000000000002a T sum_direct
    000000000000002a 000000000000003a T sum_table
    ```

    The loop bodies differ in two instructions. The table version must pass the context
    (`mov %r14,%rdi`) and calls through memory (`call *0x0(%r13)`), and the function grows
    from 42 to 58 bytes because it keeps two more values in callee-saved registers. Two
    effects matter more than these bytes:

    - **No inlining.** If `adc_read` is visible (a `static inline`, or LTO), the direct
      version can inline it and optimize across the call. The indirect call stays a call,
      unless the compiler can prove which table is used.
    - **The pointer is reloaded every iteration.** `ops->read` is read from memory on each
      pass, because the call might change it. On a microcontroller that is a flash read,
      with wait states if the table is in flash.

    On a Cortex-M4 the call itself costs about the same either way, because neither `bl`
    nor `blx` is predicted and both refill the pipeline. The table adds a load. That comes
    from the core's documented timing, **not from a measurement here**. To measure,
    use the DWT cycle counter on the target and record the worst case, not the average:

    ```c
    #include <stdint.h>

    /* Cortex-M3/M4/M7 cycle counter (DWT). Not present on Cortex-M0/M0+. */
    #define DEMCR      (*(volatile uint32_t *)0xE000EDFCu)
    #define DWT_CTRL   (*(volatile uint32_t *)0xE0001000u)
    #define DWT_CYCCNT (*(volatile uint32_t *)0xE0001004u)

    struct adc_ops {
        uint16_t (*read)(void *context);
    };

    uint32_t sum_direct(unsigned int count);
    uint32_t sum_table(const struct adc_ops *ops, void *context, unsigned int count);

    /* Worst case over many runs, with interrupts enabled as in production. */
    uint32_t worst_cycles(const struct adc_ops *ops, int use_table)
    {
        uint32_t worst = 0u;

        DEMCR |= 1u << 24;                  /* TRCENA: enable the DWT block */
        DWT_CTRL |= 1u;                     /* CYCCNTENA */
        for (int run = 0; run < 10000; run++) {
            uint32_t start = DWT_CYCCNT;

            (void)(use_table ? sum_table(ops, 0, 1u) : sum_direct(1u));
            uint32_t cycles = DWT_CYCCNT - start;
            worst = cycles > worst ? cycles : worst;
        }
        return worst;
    }
    ```

    Run it with the caches and flash accelerator in their production state and with
    interrupts enabled. For an interrupt path, use the worst case to decide. For a
    command handler that runs ten times a second, the difference does not matter, and a
    table that makes testing easier is the better choice.

??? note "Exercise 7: configuration checks for two boards and an unsupported combination"
    [Translation Units exercise 5](translation-units-and-headers.md#model-answers)
    generates a header per board. This version derives the board's capabilities in one
    header and checks the product's choices against them:

    <!-- c-check: expect-error -->

    ```c
    /* product_config.h */
    #ifndef PRODUCT_CONFIG_H
    #define PRODUCT_CONFIG_H

    /* The build selects exactly one board: -DBOARD_SMALL or -DBOARD_LARGE. */
    #if defined(BOARD_SMALL) + defined(BOARD_LARGE) != 1
    #error "Select exactly one of BOARD_SMALL and BOARD_LARGE"
    #endif

    /* What the board has: derived here, never passed on the command line. */
    #if defined(BOARD_SMALL)
    #define HAS_DMA 0
    #define RAM_BYTES 20480u
    #else
    #define HAS_DMA 1
    #define RAM_BYTES 131072u
    #endif

    /* Product choices, with defaults that are valid on every board. */
    #ifndef FEATURE_DMA
    #define FEATURE_DMA 0
    #endif
    #ifndef LOG_BUFFER_BYTES
    #define LOG_BUFFER_BYTES 1024u
    #endif

    #if FEATURE_DMA && !HAS_DMA
    #error "FEATURE_DMA=1 needs a board with DMA (BOARD_LARGE)"
    #endif

    #if LOG_BUFFER_BYTES > RAM_BYTES / 4u
    #error "LOG_BUFFER_BYTES is more than a quarter of this board's RAM"
    #endif

    #endif
    ```

    The snippet checker compiles this header with no board selected, so the first
    `#error` fires. That is correct behavior. A CI script makes the matrix explicit: every
    supported configuration must build, and every unsupported one must *fail*:

    ```sh
    #!/bin/sh
    # Every supported configuration must build; every unsupported one must not.
    check() {
        cc -std=c17 -Wall -Wundef -Werror -fsyntax-only -include product_config.h "$@" \
            -x c /dev/null
    }
    status=0
    for flags in "-DBOARD_SMALL" "-DBOARD_LARGE" "-DBOARD_LARGE -DFEATURE_DMA=1"; do
        check $flags || { echo "FAIL: $flags should build"; status=1; }
    done
    for flags in "" "-DBOARD_SMALL -DBOARD_LARGE" "-DBOARD_SMALL -DFEATURE_DMA=1" \
                 "-DBOARD_SMALL -DLOG_BUFFER_BYTES=8192u"; do
        check $flags 2>/dev/null && { echo "FAIL: '$flags' should be rejected"; status=1; }
    done
    exit $status
    ```

    ```text
    $ cc -std=c17 -fsyntax-only -include product_config.h -DBOARD_SMALL -DFEATURE_DMA=1 -x c /dev/null
    ./product_config.h:28:2: error: #error "FEATURE_DMA=1 needs a board with DMA (BOARD_LARGE)"
    ```

    The negative cases are what keep the checks alive. Without them, deleting an
    `#error` during a refactor passes CI. `defined(A) + defined(B) != 1` checks "exactly
    one" in a single line, because `defined` evaluates to 0 or 1.

## Common Mistakes

- Creating layers that only forward calls and add no boundary.
- Letting application policy depend on register definitions.
- Hiding hardware side effects behind generic operations with the wrong semantics.
- Using global state instead of explicit context and ownership.
- Building event queues without overflow or backpressure policy.
- Using table indexes without bounds and completeness checks.
- Injecting a huge platform interface instead of a narrow port.
- Adding function-pointer indirection to hard real-time paths without measuring it.
- Spreading conditional compilation across every module.
- Assuming an abstraction is good because it is reusable in theory.

## Debugging Checklist

1. Draw the dependency graph and identify cycles.
2. Trace one operation from policy to hardware and back through errors.
3. Check ownership and lifetime across each layer.
4. Measure calls, indirection, stack, and latency on the target.
5. Test every state transition and event-queue overflow path.
6. Compile every supported configuration and reject invalid combinations.
7. Replace hardware adapters with fakes for deterministic host tests.
8. Inspect whether the abstraction preserves register, DMA, cache, and timing semantics.

## Related Topics

- [Modular Design And APIs overview](./index.md)
- [APIs And Opaque Types](./api-and-opaque-types.md)
- [Callbacks And Function Tables](./callbacks-and-function-tables.md)
- [Error Handling](./error-handling.md)
- [Embedded C And Hardware](../embedded-c-and-hardware/index.md)
- [Professional Practice And Capstones](../professional-and-capstone/index.md)
- [C Programming](../index.md)

## References

- [ISO/IEC 9899 standards and drafts](https://open-std.org/jtc1/sc22/wg14/www/standards.html)
- [C11 public draft N1570](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf)
- [GCC function attributes and optimization](https://gcc.gnu.org/onlinedocs/gcc/Common-Function-Attributes.html)
- [GCC preprocessor options](https://gcc.gnu.org/onlinedocs/gcc/Preprocessor-Options.html)
