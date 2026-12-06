---
status: draft
reviewed: false
domain: c
difficulty: intermediate
last_reviewed: null
---

# Callbacks And Function Tables

Callbacks and function tables let a module call policy supplied by another module. They are the C equivalent of many interface, strategy, driver, and event-dispatch patterns. Their safety depends on function-pointer compatibility, context lifetime, invocation context, reentrancy, and shutdown ordering.

## Learning Objectives

- Design callbacks with explicit context pointers.
- Build function tables for ports and driver operations.
- Document invocation, blocking, and reentrancy rules.
- Keep callback context alive through asynchronous use.
- Use callbacks and tables to create testable dependencies.
- Prevent stale function pointers and teardown races.

## Callback Contracts

A callback type should include all required context:

~~~c
#include <stddef.h>
#include <stdint.h>

typedef void (*event_callback)(void *context, uint32_t event);

struct event_sink {
    event_callback callback;
    void *context;
};

static void emit_event(const struct event_sink *sink, uint32_t event)
{
    if (sink != NULL && sink->callback != NULL) {
        sink->callback(sink->context, event);
    }
}
~~~

The contract should state which thread, task, interrupt, or worker invokes the callback; whether it may block; whether it may call back into the source; and when registration becomes active.

Never cast an incompatible function pointer to fit a callback type. Add an adapter with the correct signature instead.

## Context Lifetime

The context pointer usually points to an object owned by the registering caller:

~~~c
#include <stddef.h>
#include <stdint.h>

struct application {
    unsigned int event_count;
};

static void on_event(void *context, uint32_t event)
{
    struct application *application = context;
    if (application != NULL && event != 0u) {
        ++application->event_count;
    }
}
~~~

The application object must remain alive until all callbacks have stopped. If callbacks can be queued, deregistration must wait for queued invocations or use a generation and cancellation protocol.

Do not store a pointer to a stack-local context in a long-lived driver.

## Registration And Teardown

A registration API needs a clear replacement rule:

~~~c
#include <stddef.h>
#include <stdint.h>

typedef void (*event_callback)(void *context, uint32_t event);

enum callback_result {
    CALLBACK_OK,
    CALLBACK_BUSY,
    CALLBACK_INVALID
};

struct callback_slot {
    event_callback callback;
    void *context;
    unsigned int generation;
};

enum callback_result callback_register(struct callback_slot *slot,
                                       event_callback callback,
                                       void *context)
{
    if (slot == NULL || callback == NULL) {
        return CALLBACK_INVALID;
    }
    if (slot->callback != NULL) {
        return CALLBACK_BUSY;
    }

    slot->callback = callback;
    slot->context = context;
    ++slot->generation;
    return CALLBACK_OK;
}

void callback_unregister(struct callback_slot *slot)
{
    if (slot != NULL) {
        slot->callback = NULL;
        slot->context = NULL;
        ++slot->generation;
    }
}
~~~

This simple version is safe only when registration and invocation are serialized. An asynchronous implementation must prevent a callback from reading context after unregistration and must define whether unregister waits for in-flight calls.

Clear the callback before releasing its context, but also synchronize with a callback that already copied the function and context values.

## Function Tables

A function table groups a port’s operations:

~~~c
#include <stddef.h>
#include <stdint.h>

struct clock_ops {
    uint32_t (*now_ticks)(void *context);
    void (*sleep_ticks)(void *context, uint32_t ticks);
};

struct clock_port {
    const struct clock_ops *ops;
    void *context;
};

static uint32_t clock_now(const struct clock_port *port)
{
    if (port == NULL || port->ops == NULL || port->ops->now_ticks == NULL) {
        return 0u;
    }
    return port->ops->now_ticks(port->context);
}
~~~

The table can be const when operations do not change. Validate the table at initialization and document whether a null operation is allowed.

A table is an ABI: member order, parameter types, calling convention, and lifetime matter. Version or size the table when implementations may evolve independently.

## Driver Interfaces

A driver table can separate portable policy from hardware operations:

~~~c
#include <stddef.h>
#include <stdint.h>

struct uart_driver {
    int (*configure)(void *context, unsigned int baud);
    int (*write)(void *context, const uint8_t *data, size_t length);
    int (*read)(void *context, uint8_t *data, size_t capacity,
                size_t *received);
    void *context;
};

int uart_send(const struct uart_driver *driver,
              const uint8_t *data, size_t length)
{
    if (driver == NULL || driver->write == NULL) {
        return -1;
    }
    return driver->write(driver->context, data, length);
}
~~~

The portable layer can be tested with a fake table. The hardware adapter owns registers, interrupts, DMA, and platform-specific timing.

## State Callbacks

A state machine can use a table instead of a large conditional:

~~~c
struct controller;

typedef int (*state_enter_fn)(struct controller *controller);
typedef int (*state_event_fn)(struct controller *controller, unsigned int event);

struct controller_state {
    state_enter_fn enter;
    state_event_fn event;
};

struct controller {
    const struct controller_state *state;
};
~~~

Keep state tables static and immutable when possible. Verify every function pointer before invocation and define behavior for an unknown state.

Table-driven code is not automatically safer. It moves control flow into data, so review must cover table completeness, index bounds, and function-pointer lifetime.

## Reentrancy And Invocation Context

A callback can re-enter its source directly or indirectly:

- a driver emits an event while holding an internal lock;
- the callback calls a stop or unregister function;
- an ISR schedules a task that invokes the same object;
- a logger callback triggers another event;
- a completion callback runs during shutdown.

Define whether callbacks run inside or outside locks, whether they may call public APIs, and whether events are queued or delivered synchronously. Prefer copying the callback and context under synchronization, releasing locks, then invoking outside the lock when the design permits.

## Mockable Dependencies

A function table makes a hardware dependency replaceable:

~~~c
#include <stddef.h>
#include <stdint.h>

struct storage_ops {
    int (*read)(void *context, uint32_t address,
                uint8_t *data, size_t length);
    int (*write)(void *context, uint32_t address,
                 const uint8_t *data, size_t length);
    void *context;
};

int load_record(const struct storage_ops *storage,
                uint8_t *data, size_t capacity)
{
    if (storage == NULL || storage->read == NULL
        || data == NULL || capacity < 4u) {
        return -1;
    }

    return storage->read(storage->context, 0u, data, 4u);
}
~~~

Tests can provide short reads, corrupt data, timeouts, and power-loss behavior without touching flash hardware.

## Exercises

1. Define a callback with context and test registration, replacement, and unregistration.
2. Add a generation counter to reject stale asynchronous completions.
3. Build a fake UART operation table and test short writes, timeouts, and failures.
4. Review whether callbacks execute under locks and document allowed reentrancy.
5. Version a function table with size and feature flags.
6. Create a state table and test missing, invalid, and out-of-range entries.

### Model Answers

Try each exercise before opening its answer. Where an exercise asks you to build
something, the answer shows one good solution, not the only one.

??? note "Exercise 1: register, replace, and unregister a callback"
    ```c
    #include <assert.h>
    #include <stddef.h>
    #include <stdint.h>

    typedef void (*event_callback)(void *context, uint32_t event);

    enum callback_result { CALLBACK_OK, CALLBACK_BUSY, CALLBACK_INVALID };

    struct callback_slot {
        event_callback callback;
        void *context;
    };

    /* Registers into an empty slot. Replacing requires an explicit unregister first. */
    enum callback_result callback_register(struct callback_slot *slot,
                                           event_callback callback, void *context)
    {
        if (slot == NULL || callback == NULL) {
            return CALLBACK_INVALID;
        }
        if (slot->callback != NULL) {
            return CALLBACK_BUSY;
        }
        slot->callback = callback;
        slot->context = context;
        return CALLBACK_OK;
    }

    void callback_unregister(struct callback_slot *slot)
    {
        if (slot != NULL) {
            slot->callback = NULL;
            slot->context = NULL;
        }
    }

    void callback_emit(const struct callback_slot *slot, uint32_t event)
    {
        if (slot->callback != NULL) {
            slot->callback(slot->context, event);
        }
    }

    /* ---- test ---- */
    struct listener {
        unsigned int calls;
        uint32_t last_event;
    };

    static void on_event(void *context, uint32_t event)
    {
        struct listener *listener = context;

        listener->calls++;
        listener->last_event = event;
    }

    int main(void)
    {
        struct callback_slot slot = { NULL, NULL };
        struct listener first = { 0 }, second = { 0 };

        callback_emit(&slot, 1u);                                   /* empty: nothing happens */
        assert(callback_register(&slot, NULL, &first) == CALLBACK_INVALID);
        assert(callback_register(&slot, on_event, &first) == CALLBACK_OK);
        callback_emit(&slot, 2u);
        assert(first.calls == 1u && first.last_event == 2u);

        /* Replacement without unregister is refused, and the old registration stays intact. */
        assert(callback_register(&slot, on_event, &second) == CALLBACK_BUSY);
        callback_emit(&slot, 3u);
        assert(first.calls == 2u && second.calls == 0u);

        /* Explicit replacement: the context is what routes the event, not the function. */
        callback_unregister(&slot);
        assert(callback_register(&slot, on_event, &second) == CALLBACK_OK);
        callback_emit(&slot, 4u);
        assert(first.calls == 2u && second.calls == 1u && second.last_event == 4u);

        callback_unregister(&slot);
        callback_unregister(&slot);                                 /* idempotent */
        callback_emit(&slot, 5u);
        assert(second.calls == 1u);
        return 0;
    }
    ```

    The replacement rule is the design decision: here, registering over an existing
    callback is refused, and the old registration keeps working. Silent replacement
    would let two modules overwrite each other's callback without either noticing.
    The test also shows that the *context* routes the event. Both registrations use the
    same function, and only the context decides which listener counts. Emitting on an
    empty slot and unregistering twice must both be harmless. Like the page's version, this
    is correct only when registration and emission are serialized. Exercise 4 removes that
    limit.

??? note "Exercise 2: rejecting stale completions with a generation counter"
    ```c
    #include <assert.h>
    #include <stdbool.h>
    #include <stdint.h>

    typedef void (*transfer_done)(void *context, int result);

    struct transfer {
        uint32_t generation;    /* changes on every start and every cancel */
        bool active;
        transfer_done done;
        void *context;
        unsigned int stale;     /* completions dropped, for diagnostics */
    };

    /* Returns the token that the completion must carry (stored with the hardware request). */
    uint32_t transfer_start(struct transfer *transfer, transfer_done done, void *context)
    {
        transfer->generation++;
        transfer->active = true;
        transfer->done = done;
        transfer->context = context;
        return transfer->generation;
    }

    void transfer_cancel(struct transfer *transfer)
    {
        transfer->generation++;         /* every token issued so far is now stale */
        transfer->active = false;
    }

    /* Called from the completion interrupt with the token the request was started with. */
    void transfer_complete(struct transfer *transfer, uint32_t token, int result)
    {
        if (!transfer->active || token != transfer->generation) {
            transfer->stale++;
            return;
        }
        transfer->active = false;
        transfer->done(transfer->context, result);
    }

    /* ---- test ---- */
    struct client {
        unsigned int calls;
        int result;
    };

    static void on_done(void *context, int result)
    {
        struct client *client = context;

        client->calls++;
        client->result = result;
    }

    int main(void)
    {
        struct transfer transfer = { 0 };
        struct client old_client = { 0 }, new_client = { 0 };

        uint32_t old_token = transfer_start(&transfer, on_done, &old_client);
        transfer_cancel(&transfer);                         /* e.g. a timeout */
        uint32_t new_token = transfer_start(&transfer, on_done, &new_client);

        transfer_complete(&transfer, old_token, -1);        /* the late completion arrives */
        assert(old_client.calls == 0u && new_client.calls == 0u && transfer.stale == 1u);
        assert(transfer.active);                            /* and did not end the new transfer */

        transfer_complete(&transfer, new_token, 0);
        assert(new_client.calls == 1u && new_client.result == 0);

        transfer_complete(&transfer, new_token, 0);         /* duplicate interrupt */
        assert(new_client.calls == 1u && transfer.stale == 2u);
        return 0;
    }
    ```

    The token travels with the request, for example in a DMA descriptor's user field or
    beside the request ID. A completion is accepted only if its token is the current one
    *and* a transfer is active. That rejects both cases in the test: the late completion
    of a cancelled transfer, which would otherwise end the *new* transfer with the old
    result, and a duplicate interrupt. A 32-bit counter wraps after about 4 billion starts,
    which no realistic stale completion survives. An 8-bit counter in a small descriptor
    field wraps after 256, so check that it is wide enough for how long a request can
    stay in flight.

??? note "Exercise 3: a fake UART table with short writes, timeouts, and failures"
    ```c
    #include <assert.h>
    #include <stddef.h>
    #include <stdint.h>
    #include <string.h>

    struct uart_driver {
        int (*configure)(void *context, unsigned int baud);
        /* Returns the bytes accepted (0 = FIFO full right now) or a negative error. */
        int (*write)(void *context, const uint8_t *data, size_t length);
        int (*read)(void *context, uint8_t *data, size_t capacity, size_t *received);
        void *context;
    };

    enum send_status { SEND_OK, SEND_TIMEOUT, SEND_IO_ERROR, SEND_BAD_ARGUMENT };

    #define SEND_MAX_STALLS 3u      /* consecutive zero-progress writes before giving up */

    /* Writes all bytes or reports how far it got in *sent. */
    enum send_status uart_send_all(const struct uart_driver *driver,
                                   const uint8_t *data, size_t length, size_t *sent)
    {
        unsigned int stalls = 0u;

        if (driver == NULL || driver->write == NULL || sent == NULL
            || (data == NULL && length > 0u)) {
            return SEND_BAD_ARGUMENT;
        }
        *sent = 0u;
        while (*sent < length) {
            int result = driver->write(driver->context, data + *sent, length - *sent);

            if (result < 0) {
                return SEND_IO_ERROR;
            }
            if ((size_t)result > length - *sent) {
                return SEND_IO_ERROR;           /* the driver claims more than it was given */
            }
            if (result == 0) {
                if (++stalls == SEND_MAX_STALLS) {
                    return SEND_TIMEOUT;
                }
                continue;
            }
            stalls = 0u;
            *sent += (size_t)result;
        }
        return SEND_OK;
    }

    /* ---- fake: each write returns the next scripted value and records the bytes taken ---- */
    struct fake_uart {
        const int *script;
        size_t steps;
        size_t step;
        uint8_t wire[64];
        size_t on_wire;
    };

    static int fake_write(void *context, const uint8_t *data, size_t length)
    {
        struct fake_uart *fake = context;
        int result = fake->step < fake->steps ? fake->script[fake->step++] : (int)length;

        if (result > 0) {
            memcpy(fake->wire + fake->on_wire, data, (size_t)result);
            fake->on_wire += (size_t)result;
        }
        return result;
    }

    static enum send_status run_send(const int *script, size_t steps, struct fake_uart *fake, size_t *sent)
    {
        const struct uart_driver driver = { NULL, fake_write, NULL, fake };
        static const uint8_t message[] = "0123456789";

        *fake = (struct fake_uart){ .script = script, .steps = steps };
        return uart_send_all(&driver, message, 10u, sent);
    }

    int main(void)
    {
        struct fake_uart fake;
        size_t sent;

        static const int short_writes[] = { 3, 0, 4, 1 };           /* the rest in one call */
        assert(run_send(short_writes, 4u, &fake, &sent) == SEND_OK && sent == 10u);
        assert(fake.on_wire == 10u && memcmp(fake.wire, "0123456789", 10u) == 0);

        static const int stuck[] = { 4, 0, 0, 0 };
        assert(run_send(stuck, 4u, &fake, &sent) == SEND_TIMEOUT && sent == 4u);

        static const int failing[] = { 2, -5 };
        assert(run_send(failing, 2u, &fake, &sent) == SEND_IO_ERROR && sent == 2u);

        static const int lying[] = { 11 };
        assert(run_send(lying, 1u, &fake, &sent) == SEND_IO_ERROR && sent == 0u);
        return 0;
    }
    ```

    The fake returns a scripted value per call and records what reached the "wire", so
    one test can check both the status and the bytes. Each case checks a separate rule of
    `uart_send_all`:

    | Script | Rule |
    | --- | --- |
    | `3, 0, 4, 1, (rest)` | short writes resume at the right offset; one stall is not a timeout |
    | `4, 0, 0, 0` | three stalls in a row are a timeout; `sent` reports the 4 bytes that went out |
    | `2, -5` | a driver error stops at once and keeps the partial count |
    | `11` | a driver claiming more bytes than it was given is an error, not an overrun |

    A real target turns "three stalls" into a deadline from the clock port. The fake keeps
    it as a count so the test needs no time source.

??? note "Exercise 4: callbacks under locks, and the reentrancy contract"
    The usual bug is to call the callback while holding the driver's lock:

    <!-- c-check: skip -- review excerpt of the defect; notifier fields as in the fixed version below -->

    ```c
    void notifier_emit(struct notifier *notifier, uint32_t event)
    {
        pthread_mutex_lock(&notifier->lock);
        if (notifier->callback != NULL) {
            notifier->callback(notifier->context, event);   /* lock held */
        }
        pthread_mutex_unlock(&notifier->lock);
    }
    ```

    The review findings:

    - a callback that calls `notifier_unregister` (or any function that takes the lock)
      deadlocks. With an error-checking mutex the second lock fails with
      `Resource deadlock avoided`; with a normal one it hangs;
    - a slow callback blocks every other notifier user for its duration;
    - a callback that takes a lock of its own creates a lock-order cycle with any code
      that holds that lock and calls into the notifier.

    The fix copies the callback under the lock, calls it without the lock, and counts
    running callbacks so that unregistering can wait for them:

    ```c
    #include <assert.h>
    #include <pthread.h>
    #include <stdatomic.h>
    #include <stdbool.h>
    #include <stddef.h>
    #include <stdint.h>
    #include <stdlib.h>

    typedef void (*event_callback)(void *context, uint32_t event);

    /*
     * Callbacks run in the emitting thread, with no notifier lock held. A callback may
     * call any notifier function, including notifier_unregister. notifier_unregister
     * returns only when no callback is running, so the caller may then free the context.
     * Called from inside a callback, it cannot wait for itself: the context must then
     * stay valid until that callback returns.
     */
    struct notifier {
        pthread_mutex_t lock;
        pthread_cond_t idle;
        event_callback callback;
        void *context;
        unsigned int running;               /* callbacks executing now */
    };

    static _Thread_local bool inside_callback;

    void notifier_emit(struct notifier *notifier, uint32_t event)
    {
        event_callback callback;
        void *context;

        pthread_mutex_lock(&notifier->lock);
        callback = notifier->callback;      /* copy under the lock... */
        context = notifier->context;
        if (callback != NULL) {
            notifier->running++;
        }
        pthread_mutex_unlock(&notifier->lock);
        if (callback == NULL) {
            return;
        }

        inside_callback = true;
        callback(context, event);           /* ...call without it */
        inside_callback = false;

        pthread_mutex_lock(&notifier->lock);
        if (--notifier->running == 0u) {
            pthread_cond_broadcast(&notifier->idle);
        }
        pthread_mutex_unlock(&notifier->lock);
    }

    void notifier_unregister(struct notifier *notifier)
    {
        pthread_mutex_lock(&notifier->lock);
        notifier->callback = NULL;
        notifier->context = NULL;
        while (notifier->running > 0u && !inside_callback) {
            pthread_cond_wait(&notifier->idle, &notifier->lock);
        }
        pthread_mutex_unlock(&notifier->lock);
    }

    /* ---- test 1: a callback that unregisters itself (deadlocks if called under the lock) ---- */
    static struct notifier notifier = { PTHREAD_MUTEX_INITIALIZER, PTHREAD_COND_INITIALIZER,
                                        NULL, NULL, 0u };

    static void one_shot(void *context, uint32_t event)
    {
        (void)event;
        ++*(unsigned int *)context;
        notifier_unregister(&notifier);
    }

    /* ---- test 2: unregister and free while another thread emits ---- */
    static atomic_bool stop;

    static void count(void *context, uint32_t event)
    {
        (void)event;
        ++*(unsigned int *)context;         /* freed right after unregister returns */
    }

    static void *emitter(void *arg)
    {
        (void)arg;
        while (!atomic_load(&stop)) {
            notifier_emit(&notifier, 1u);
        }
        return NULL;
    }

    int main(void)
    {
        unsigned int calls = 0u;
        pthread_t thread;

        notifier.callback = one_shot;
        notifier.context = &calls;
        notifier_emit(&notifier, 1u);
        notifier_emit(&notifier, 2u);
        assert(calls == 1u);

        for (int round = 0; round < 1000; round++) {
            unsigned int *counter = calloc(1u, sizeof *counter);

            pthread_mutex_lock(&notifier.lock);
            notifier.callback = count;
            notifier.context = counter;
            pthread_mutex_unlock(&notifier.lock);
            atomic_store(&stop, false);
            pthread_create(&thread, NULL, emitter, NULL);
            notifier_unregister(&notifier);
            free(counter);                  /* safe: no callback is running or can start */
            atomic_store(&stop, true);
            pthread_join(thread, NULL);
        }
        return 0;
    }
    ```

    Both tests pass under ASan and TSan. Without the wait loop in `notifier_unregister`,
    TSan reports `heap-use-after-free ... in count`: the emitter thread had copied the
    callback before the unregister and called it after the `free`. That is the race the
    page describes, where clearing the pointer is not enough. The contract comment at the
    top is part of the answer. It states the context, the lock state, what a callback may
    call, and the one case where unregister cannot wait.

??? note "Exercise 5: a function table versioned by size and features"
    ```c
    #include <assert.h>
    #include <stddef.h>
    #include <stdint.h>
    #include <string.h>

    /* Feature bits: what the implementation supports, independent of the table size. */
    #define STORAGE_FEATURE_ERASE 0x1u       /* erase is implemented */
    #define STORAGE_FEATURE_FLUSH 0x2u       /* writes are cached; flush is needed */

    struct storage_ops {
        uint32_t size;                      /* sizeof the implementation's table */
        uint32_t features;
        int (*read)(void *context, uint32_t address, uint8_t *data, size_t length);
        int (*write)(void *context, uint32_t address, const uint8_t *data, size_t length);
        /* version 2: */
        int (*erase)(void *context, uint32_t address, size_t length);
        int (*flush)(void *context);
    };

    #define STORAGE_OPS_V1_SIZE offsetof(struct storage_ops, erase)

    struct storage {
        struct storage_ops ops;             /* private copy, missing members zeroed */
        void *context;
    };

    /* Validates the table once, so no later call has to check the size again. */
    int storage_init(struct storage *storage, const struct storage_ops *ops, void *context)
    {
        uint32_t size;

        memset(storage, 0, sizeof *storage);
        if (ops == NULL) {
            return -1;
        }
        memcpy(&size, ops, sizeof size);
        if (size < STORAGE_OPS_V1_SIZE) {
            return -1;
        }
        memcpy(&storage->ops, ops, size < sizeof storage->ops ? size : sizeof storage->ops);
        if (storage->ops.read == NULL || storage->ops.write == NULL
            || ((storage->ops.features & STORAGE_FEATURE_ERASE) && storage->ops.erase == NULL)
            || ((storage->ops.features & STORAGE_FEATURE_FLUSH) && storage->ops.flush == NULL)) {
            return -1;                      /* a feature claimed without its function */
        }
        storage->context = context;
        return 0;
    }

    int storage_erase(struct storage *storage, uint32_t address, size_t length)
    {
        if (!(storage->ops.features & STORAGE_FEATURE_ERASE)) {
            return -2;                      /* not supported: the caller can fall back */
        }
        return storage->ops.erase(storage->context, address, length);
    }

    int storage_flush(struct storage *storage)
    {
        /* No FLUSH feature means writes are not cached: nothing to do, success. */
        return (storage->ops.features & STORAGE_FEATURE_FLUSH) ? storage->ops.flush(storage->context) : 0;
    }

    /* ---- test: an old (v1) driver and a new (v2) driver ---- */
    static int fake_read(void *c, uint32_t a, uint8_t *d, size_t n) { (void)c; (void)a; (void)d; (void)n; return 0; }
    static int fake_write(void *c, uint32_t a, const uint8_t *d, size_t n) { (void)c; (void)a; (void)d; (void)n; return 0; }
    static int fake_erase(void *c, uint32_t a, size_t n) { (void)a; (void)n; ++*(int *)c; return 0; }

    struct storage_ops_v1 {                 /* what an old driver was compiled with */
        uint32_t size;
        uint32_t features;
        int (*read)(void *, uint32_t, uint8_t *, size_t);
        int (*write)(void *, uint32_t, const uint8_t *, size_t);
    };

    int main(void)
    {
        struct storage storage;
        int erases = 0;

        const struct storage_ops_v1 old = { sizeof old, 0u, fake_read, fake_write };
        assert(storage_init(&storage, (const struct storage_ops *)&old, &erases) == 0);
        assert(storage_erase(&storage, 0u, 4096u) == -2 && storage_flush(&storage) == 0);

        const struct storage_ops current = { sizeof current, STORAGE_FEATURE_ERASE,
                                             fake_read, fake_write, fake_erase, NULL };
        assert(storage_init(&storage, &current, &erases) == 0);
        assert(storage_erase(&storage, 0u, 4096u) == 0 && erases == 1);

        const struct storage_ops lying = { sizeof lying, STORAGE_FEATURE_FLUSH,
                                           fake_read, fake_write, NULL, NULL };
        assert(storage_init(&storage, &lying, &erases) == -1);
        return 0;
    }
    ```

    Size and feature flags answer different questions:

    - **size**: which members exist in the caller's table. Checked once, at init, by
      copying into a zeroed private table. After that, a missing member is simply `NULL`,
      and an old v1 driver (a separate, smaller structure type in the test) is never read
      past its end.
    - **features**: which members the driver really implements, and what their absence
      means. A missing `erase` is "unsupported" (`-2`, the caller can fall back), and a
      missing `flush` means "writes are not cached", so the flush succeeds as a no-op.

    Init also rejects a table that claims a feature without supplying its function, so
    the hot path never checks for `NULL` again.

??? note "Exercise 6: a state table with missing, invalid, and out-of-range entries"
    ```c
    #include <assert.h>
    #include <stdbool.h>
    #include <stddef.h>

    enum state { STATE_IDLE, STATE_RUNNING, STATE_FAULT, STATE_COUNT };
    enum event { EVENT_START, EVENT_STOP, EVENT_ERROR, EVENT_COUNT };

    struct controller;
    typedef enum state (*state_event_fn)(struct controller *controller, enum event event);

    struct controller_state {
        const char *name;
        state_event_fn on_event;
    };

    struct controller {
        enum state state;
        const struct controller_state *table;
        unsigned int rejected;
    };

    static enum state idle_event(struct controller *c, enum event e)
    {
        (void)c;
        return e == EVENT_START ? STATE_RUNNING : STATE_IDLE;
    }

    static enum state running_event(struct controller *c, enum event e)
    {
        (void)c;
        return e == EVENT_STOP ? STATE_IDLE : e == EVENT_ERROR ? STATE_FAULT : STATE_RUNNING;
    }

    static enum state fault_event(struct controller *c, enum event e)
    {
        (void)c;
        return e == EVENT_STOP ? STATE_IDLE : STATE_FAULT;
    }

    /* Designated initializers: the index is the state, whatever order the lines are in.
       No size in [], so a table that stops short of the last state is smaller. */
    static const struct controller_state states[] = {
        [STATE_IDLE]    = { "idle",    idle_event },
        [STATE_RUNNING] = { "running", running_event },
        [STATE_FAULT]   = { "fault",   fault_event },
    };

    _Static_assert(sizeof states / sizeof states[0] == STATE_COUNT, "an entry for the last state");

    /* Run once at init and in a unit test: the static assert cannot see a gap in the middle. */
    bool state_table_valid(const struct controller_state *table)
    {
        for (size_t i = 0; i < STATE_COUNT; i++) {
            if (table[i].on_event == NULL || table[i].name == NULL) {
                return false;
            }
        }
        return true;
    }

    void controller_dispatch(struct controller *controller, enum event event)
    {
        enum state next;

        if ((unsigned int)controller->state >= STATE_COUNT
            || controller->table[controller->state].on_event == NULL) {
            controller->state = STATE_FAULT;        /* corrupted state: go to the safe one */
            controller->rejected++;
            return;
        }
        if ((unsigned int)event >= EVENT_COUNT) {
            controller->rejected++;                 /* unknown event: ignore, but count */
            return;
        }
        next = controller->table[controller->state].on_event(controller, event);
        if ((unsigned int)next >= STATE_COUNT) {
            next = STATE_FAULT;                     /* a handler returned garbage */
        }
        controller->state = next;
    }

    int main(void)
    {
        struct controller controller = { STATE_IDLE, states, 0u };

        assert(state_table_valid(states));
        controller_dispatch(&controller, EVENT_START);
        assert(controller.state == STATE_RUNNING);
        controller_dispatch(&controller, EVENT_ERROR);
        assert(controller.state == STATE_FAULT);

        /* missing entry: a table someone extended with a state but no handler */
        static const struct controller_state gap[STATE_COUNT] = {
            [STATE_IDLE] = { "idle", idle_event },
            [STATE_FAULT] = { "fault", fault_event },
        };
        assert(!state_table_valid(gap));
        controller = (struct controller){ STATE_RUNNING, gap, 0u };
        controller_dispatch(&controller, EVENT_STOP);
        assert(controller.state == STATE_FAULT && controller.rejected == 1u);

        /* out-of-range state and event */
        controller = (struct controller){ (enum state)STATE_COUNT, states, 0u };
        controller_dispatch(&controller, EVENT_STOP);
        assert(controller.state == STATE_FAULT && controller.rejected == 1u);
        controller_dispatch(&controller, (enum event)99);
        assert(controller.state == STATE_FAULT && controller.rejected == 2u);
        return 0;
    }
    ```

    Each kind of bad entry has its own defense:

    | Defect | Caught by |
    | --- | --- |
    | table ends before the last state | `_Static_assert` on the element count (removing the `STATE_FAULT` line: `static assertion failed: "an entry for the last state"`) |
    | gap in the middle (`[STATE_RUNNING]` missing) | `state_table_valid` at init and in a test; the array still has `STATE_COUNT` elements, so the static check passes |
    | state variable out of range (corruption, an uninitialized structure) | the range check in `controller_dispatch`, which goes to `STATE_FAULT` |
    | unknown event | ignored and counted |
    | handler returns an invalid state | clamped to `STATE_FAULT` |

    The out-of-range checks compare as `unsigned int`, so a negative value is caught by
    the same comparison. Going to the fault state, not "staying put", is the safe default:
    a corrupted state value means the controller cannot know where it is.

## Common Mistakes

- Casting incompatible callback types.
- Storing a context pointer beyond its lifetime.
- Releasing context before queued callbacks finish.
- Calling callbacks while holding locks without a reentrancy policy.
- Treating a function table as immutable without enforcing its lifetime.
- Failing to validate a null operation pointer.
- Using table indexes without bounds checks.
- Hiding blocking and execution-context behavior.
- Letting callbacks unregister or destroy their source unexpectedly.

## Debugging Checklist

1. Log callback registration, generation, context, invocation, and removal.
2. Check function-pointer compatibility at compile time.
3. Reproduce teardown with callbacks queued and in flight.
4. Inspect lock ownership when callbacks run.
5. Validate table size, version, and every required operation.
6. Use fake tables to inject short operations and failures.
7. Add a lifetime assertion or generation check to asynchronous completions.
8. Verify ISR and task stack, timing, and blocking restrictions.

## Related Topics

- [Modular Design And APIs overview](./index.md)
- [APIs And Opaque Types](./api-and-opaque-types.md)
- [Ownership And Resource Lifetimes](./ownership-and-resource-lifetimes.md)
- [Architecture Patterns](./architecture-patterns.md)
- [Semantics And Memory](../semantics-and-memory/index.md)
- [Embedded C And Hardware](../embedded-c-and-hardware/index.md)
- [C Programming](../index.md)

## References

- [ISO/IEC 9899 standards and drafts](https://open-std.org/jtc1/sc22/wg14/www/standards.html)
- [C11 public draft N1570](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf)
- [Clang function type and attribute documentation](https://clang.llvm.org/docs/AttributeReference.html)
- [CERT C callback and concurrency rules](https://wiki.sei.cmu.edu/confluence/display/c)
