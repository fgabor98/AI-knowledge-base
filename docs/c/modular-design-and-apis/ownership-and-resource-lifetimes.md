---
status: draft
reviewed: false
domain: c
difficulty: intermediate
last_reviewed: null
---

# Ownership And Resource Lifetimes

Ownership answers who is responsible for a resource, who may use it, who may transfer it, and who must release or quiesce it. In C, these rules are usually expressed through API design, naming, documentation, and review rather than enforced by the type system.

Resources include memory, file descriptors, mutexes, interrupt registrations, DMA mappings, clocks, power references, device handles, and callback registrations.

## Learning Objectives

- Classify owned, borrowed, shared, and transferred resources.
- Design acquisition and cleanup paths.
- Handle partial initialization and failure rollback.
- Use forward cleanup patterns correctly.
- Model asynchronous resource lifetimes.
- Apply ownership rules to host, RTOS, and hardware resources.

## Ownership Vocabulary

| Term | Meaning |
| --- | --- |
| Owner | Responsible for validity, release, and lifecycle |
| Borrower | May use temporarily but must not release |
| Transfer | Ownership moves at a defined API boundary |
| Shared | Multiple users coordinate access and final release |
| View | A pointer and bounds into storage owned elsewhere |
| Lease | Temporary use allowed until an explicit expiry or release |
| Quiesce | Stop new users and wait for in-flight users to finish |

Use names that carry the contract: create/destroy, acquire/release, lock/unlock, map/unmap, submit/complete, retain/release.

## Acquisition And Rollback

Acquire resources in a known order and release them in reverse order:

~~~c
#include <stdbool.h>
#include <stddef.h>

struct component {
    bool clock_enabled;
    bool irq_registered;
    bool worker_started;
};

int enable_clock(void);
int register_interrupt(void);
int start_worker(void);
void component_stop(struct component *component);

int component_start(struct component *component)
{
    if (component == NULL) {
        return -1;
    }

    if (enable_clock() != 0) {
        return -2;
    }
    component->clock_enabled = true;

    if (register_interrupt() != 0) {
        goto rollback;
    }
    component->irq_registered = true;

    if (start_worker() != 0) {
        goto rollback;
    }
    component->worker_started = true;
    return 0;

rollback:
    component_stop(component);
    return -3;
}
~~~

The rollback function must tolerate partial state. Make cleanup idempotent so both normal shutdown and failed startup can call it safely.

## Forward Cleanup

A single cleanup block makes error paths auditable:

~~~c
#include <stddef.h>

struct device;

struct device *device_alloc(void);
int device_configure(struct device *device);
int device_start(struct device *device);
void device_destroy(struct device *device);

int open_device(struct device **result)
{
    int status = -1;
    struct device *device = NULL;

    if (result == NULL) {
        return -2;
    }
    *result = NULL;

    device = device_alloc();
    if (device == NULL) {
        goto out;
    }

    if (device_configure(device) != 0) {
        goto out;
    }

    if (device_start(device) != 0) {
        goto out;
    }

    *result = device;
    device = NULL;
    status = 0;

out:
    if (device != NULL) {
        device_destroy(device);
    }
    return status;
}
~~~

The local owner retains responsibility until publication succeeds. After the result is published, the local pointer is cleared so cleanup does not release the transferred resource.

## Partial Initialization

Prefer explicit state flags or a state enum over guessing from pointer values:

~~~c
enum device_phase {
    DEVICE_NEW,
    DEVICE_CONFIGURED,
    DEVICE_RUNNING,
    DEVICE_STOPPED
};

struct device {
    enum device_phase phase;
    void *context;
};
~~~

A non-null context does not prove that clocks, interrupts, queues, and hardware are initialized. Cleanup should inspect each resource or a precisely defined phase.

## Memory Ownership

For an allocated object:

~~~c
#include <stdlib.h>

int buffer_create(unsigned char **result, size_t length)
{
    unsigned char *buffer;

    if (result == NULL) {
        return -1;
    }

    buffer = malloc(length);
    if (buffer == NULL) {
        *result = NULL;
        return -2;
    }

    *result = buffer;
    return 0;
}

void buffer_destroy(unsigned char **buffer)
{
    if (buffer != NULL) {
        free(*buffer);
        *buffer = NULL;
    }
}
~~~

The API makes creation, destruction, and nulling visible. It still needs a length contract and a rule for who may borrow the buffer.

Do not use free for memory from a static array, pool, arena, linker section, or DMA-specific allocator.

## File Descriptors And Locks

Hosted and embedded Linux modules often own file descriptors:

~~~c
#include <unistd.h>

int close_fd(int *fd)
{
    int result;

    if (fd == NULL || *fd < 0) {
        return 0;
    }

    result = close(*fd);
    *fd = -1;
    return result;
}
~~~

For locks, the owner must release on every path, including early returns and error handling. A lock is also a context resource: never hold it across a blocking operation unless the design permits priority inversion and reentrancy consequences.

## DMA And Hardware Handles

A DMA mapping or hardware handle has a multi-party lifetime:

1. Software allocates and prepares storage.
2. Software submits it to hardware.
3. Hardware owns the buffer while active.
4. Completion transfers ownership back.
5. Software validates status and releases or reuses it.

Do not free, overwrite, unmap, or power down a device while hardware may still access its descriptors or buffers. Shutdown must first prevent new submissions, then wait for in-flight work, then release mappings and clocks.

## Reference Counting

Reference counting can manage shared lifetimes:

~~~c
#include <stddef.h>
#include <stdlib.h>

struct shared_buffer {
    unsigned int references;
    unsigned char *data;
};

void buffer_retain(struct shared_buffer *buffer)
{
    if (buffer != NULL) {
        ++buffer->references;
    }
}

void buffer_release(struct shared_buffer **buffer)
{
    if (buffer != NULL && *buffer != NULL) {
        if (--(*buffer)->references == 0u) {
            free((*buffer)->data);
            free(*buffer);
        }
        *buffer = NULL;
    }
}
~~~

This sketch needs overflow protection, synchronization, a defined initial reference, and a matching allocator. Reference counting does not handle cycles and does not replace quiescing asynchronous users.

## Shutdown Order

A robust shutdown usually follows this order:

1. Reject new work.
2. Signal or stop producers.
3. Disable or detach interrupts.
4. Stop workers and wait for callbacks.
5. Wait for DMA or device ownership to return.
6. Flush or cancel queued work.
7. Release locks, mappings, clocks, and memory.
8. Invalidate handles and publish the stopped state.

The exact order is platform-specific, but releasing storage before all users stop is always a lifetime defect.

## Exercises

1. Draw an acquisition and rollback graph for a driver with clock, IRQ, DMA, queue, and worker resources.
2. Make cleanup idempotent and test it after every startup failure.
3. Implement an ownership-transfer API that never publishes a partially initialized object.
4. Model DMA ownership with explicit states and reject illegal transitions.
5. Review a reference-counted object for overflow, cycles, and concurrent retain/release.
6. Write a shutdown test with callbacks and interrupts arriving at each phase.

### Model Answers

Try each exercise before opening its answer. Where an exercise asks you to build
something, the answer shows one good solution, not the only one.

??? note "Exercise 1: an acquisition and rollback graph"
    The exercise lists clock, IRQ, DMA, queue, and worker, but that is not the
    acquisition order. Derive the order from what each resource uses. The IRQ handler
    pushes into the queue and reads DMA status, so it must be enabled **last**:

    ```mermaid
    flowchart LR
        C[clock on] --> Q[queue allocated] --> D[DMA channel claimed] --> W[worker started] --> I[IRQ enabled]
        Q -. fails .-> rC[clock off]
        D -. fails .-> rQ[free queue] --> rC
        W -. fails .-> rD[release DMA] --> rQ
        I -. fails .-> rW[stop worker, join] --> rD
    ```

    | Resource | Needs | Release must first ensure |
    | --- | --- | --- |
    | clock | nothing | no register access can follow (DMA stopped, IRQ off) |
    | queue | nothing | the worker and the IRQ handler can no longer touch it |
    | DMA channel | clock | the transfer is stopped and ownership of its buffer has returned |
    | worker | queue | it has exited (join), not only been asked to stop |
    | IRQ | queue, DMA, clock | it is disabled and any running handler has finished |

    Each failure edge releases exactly what was acquired before it, in reverse order.
    Normal shutdown follows the same reverse order, starting from the end.
    Exercise 2 turns the graph into a test.

??? note "Exercise 2: idempotent cleanup, tested after every startup failure"
    ```c
    #include <assert.h>
    #include <stdbool.h>
    #include <stddef.h>

    /* ---- fake resources: each acquire can be made to fail; held[] tracks what is live ---- */
    /* Listed in acquisition order. The IRQ is last, because its handler uses all the others. */
    enum resource { RES_CLOCK, RES_QUEUE, RES_DMA, RES_WORKER, RES_IRQ, RES_COUNT };

    static bool held[RES_COUNT];
    static int fail_at = -1;                /* acquire number that fails; -1: none */
    static int acquires;

    static int acquire(enum resource resource)
    {
        if (acquires++ == fail_at) {
            return -1;
        }
        assert(!held[resource]);            /* double acquire is a bug */
        held[resource] = true;
        return 0;
    }

    static void release(enum resource resource)
    {
        assert(held[resource]);             /* double release is a bug */
        held[resource] = false;
    }

    /* ---- the component ---- */
    struct driver {
        bool owns[RES_COUNT];               /* exactly what this instance acquired */
    };

    /* Idempotent: releases what is owned, in reverse order, and can be called any number of times. */
    void driver_stop(struct driver *driver)
    {
        for (int i = RES_COUNT - 1; i >= 0; i--) {
            if (driver->owns[i]) {
                release((enum resource)i);
                driver->owns[i] = false;
            }
        }
    }

    int driver_start(struct driver *driver)
    {
        for (int i = 0; i < RES_COUNT; i++) {
            if (acquire((enum resource)i) != 0) {
                driver_stop(driver);
                return -1;
            }
            driver->owns[i] = true;
        }
        return 0;
    }

    static bool nothing_held(void)
    {
        for (int i = 0; i < RES_COUNT; i++) {
            if (held[i]) {
                return false;
            }
        }
        return true;
    }

    int main(void)
    {
        /* Fail each acquisition in turn, then also run the full success path (fail_at == RES_COUNT). */
        for (fail_at = 0; fail_at <= RES_COUNT; fail_at++) {
            struct driver driver = { { false } };

            acquires = 0;
            int result = driver_start(&driver);

            assert((result == 0) == (fail_at == RES_COUNT));
            assert(result == 0 || nothing_held());      /* rollback released everything */
            driver_stop(&driver);
            assert(nothing_held());
            driver_stop(&driver);                       /* second stop: a no-op, no assert fires */
        }
        return 0;
    }
    ```

    The fake resources assert on double acquire and double release, so the test does not
    have to look for those bugs itself. The loop fails each acquisition in turn and then
    runs the success path. After every case it checks that nothing is still held, and it
    calls `driver_stop` twice. Cleanup is idempotent because `owns[]` records exactly what
    this instance acquired, and each flag is cleared when its resource is released. The
    same `driver_stop` serves both rollback and normal shutdown, so the rollback path is
    tested every time shutdown is.

??? note "Exercise 3: publishing only a complete object"
    ```c
    #include <assert.h>
    #include <stdatomic.h>
    #include <stddef.h>
    #include <stdint.h>
    #include <stdlib.h>

    struct channel {
        uint32_t id;
        size_t capacity;
        uint8_t *buffer;
    };

    #define CHANNEL_SLOTS 4u

    /* Read by an ISR or another thread; written only through channel_publish/channel_take. */
    static _Atomic(struct channel *) registry[CHANNEL_SLOTS];

    static int alloc_fail_at = -1;          /* test hook: which allocation fails */
    static int allocs;

    static void *test_calloc(size_t count, size_t size)
    {
        return allocs++ == alloc_fail_at ? NULL : calloc(count, size);
    }

    /*
     * Builds a channel and publishes it in slot. On success the registry owns it.
     * On failure nothing is published and nothing is leaked.
     */
    int channel_publish(unsigned int slot, uint32_t id, size_t capacity)
    {
        struct channel *channel = NULL;
        struct channel *expected = NULL;
        int status = -1;

        if (slot >= CHANNEL_SLOTS || capacity == 0u) {
            return -1;
        }
        channel = test_calloc(1u, sizeof *channel);
        if (channel == NULL) {
            goto out;
        }
        channel->buffer = test_calloc(capacity, 1u);
        if (channel->buffer == NULL) {
            goto out;
        }
        channel->id = id;
        channel->capacity = capacity;

        /* Publish last, with release order: a reader that sees the pointer sees every field. */
        if (!atomic_compare_exchange_strong_explicit(&registry[slot], &expected, channel,
                                                     memory_order_release, memory_order_relaxed)) {
            status = -2;                    /* slot taken: we still own channel */
            goto out;
        }
        channel = NULL;                     /* ownership transferred */
        status = 0;
    out:
        if (channel != NULL) {
            free(channel->buffer);
            free(channel);
        }
        return status;
    }

    /* Unpublishes and returns ownership to the caller, who must quiesce readers before freeing. */
    struct channel *channel_take(unsigned int slot)
    {
        return slot < CHANNEL_SLOTS ? atomic_exchange(&registry[slot], NULL) : NULL;
    }

    int main(void)
    {
        for (alloc_fail_at = 0; alloc_fail_at < 2; alloc_fail_at++) {
            allocs = 0;
            assert(channel_publish(0u, 7u, 64u) == -1);
            assert(atomic_load(&registry[0]) == NULL);         /* nothing half-built is visible */
        }
        alloc_fail_at = -1;
        assert(channel_publish(0u, 7u, 64u) == 0);
        assert(channel_publish(0u, 8u, 64u) == -2);            /* occupied: the loser is freed */

        struct channel *channel = atomic_load_explicit(&registry[0], memory_order_acquire);
        assert(channel->id == 7u && channel->capacity == 64u && channel->buffer != NULL);

        channel = channel_take(0u);
        free(channel->buffer);
        free(channel);
        return 0;                           /* LeakSanitizer: no leak on any path */
    }
    ```

    Two rules make the publish safe:

    - **Build privately, publish last.** Until the compare-exchange, only this function can
      see `channel`. Every failure path, including losing the race for the slot, frees
      what it built.
    - **Publish with release order.** A reader in another thread (or an ISR on a multicore
      part) that loads the pointer with acquire order also sees every field written before
      it. A plain store could let the reader see the pointer before `capacity` is set.

    `channel = NULL` after the publish is the transfer: from that line on, the cleanup
    block cannot free what the registry now owns. `channel_take` is the reverse
    transfer. Removing the pointer does not stop a reader that already loaded it, so the
    caller must quiesce readers before freeing (see exercise 6).

??? note "Exercise 4: DMA buffer ownership as explicit states"
    ```c
    #include <assert.h>
    #include <stddef.h>
    #include <stdint.h>

    enum dma_owner { DMA_FREE, DMA_CPU, DMA_DEVICE, DMA_DONE, DMA_OWNER_COUNT };
    enum dma_op { DMA_ACQUIRE, DMA_SUBMIT, DMA_COMPLETE, DMA_CLAIM, DMA_RELEASE, DMA_OP_COUNT };

    #define DMA_ILLEGAL (-1)

    /* The only legal transitions. Every other cell is DMA_ILLEGAL. */
    static const signed char dma_next[DMA_OWNER_COUNT][DMA_OP_COUNT] = {
        /*                ACQUIRE      SUBMIT       COMPLETE     CLAIM        RELEASE */
        [DMA_FREE]   = { DMA_CPU,     DMA_ILLEGAL, DMA_ILLEGAL, DMA_ILLEGAL, DMA_ILLEGAL },
        [DMA_CPU]    = { DMA_ILLEGAL, DMA_DEVICE,  DMA_ILLEGAL, DMA_ILLEGAL, DMA_FREE    },
        [DMA_DEVICE] = { DMA_ILLEGAL, DMA_ILLEGAL, DMA_DONE,    DMA_ILLEGAL, DMA_ILLEGAL },
        [DMA_DONE]   = { DMA_ILLEGAL, DMA_ILLEGAL, DMA_ILLEGAL, DMA_CPU,     DMA_ILLEGAL },
    };

    struct dma_buffer {
        enum dma_owner owner;
        uint8_t data[64];
        unsigned int illegal;           /* rejected transitions, for diagnostics */
    };

    void cache_clean(const void *data, size_t length);      /* before the device reads */
    void cache_invalidate(void *data, size_t length);       /* before the CPU reads */

    int dma_buffer_apply(struct dma_buffer *buffer, enum dma_op op)
    {
        if ((unsigned int)op >= DMA_OP_COUNT || (unsigned int)buffer->owner >= DMA_OWNER_COUNT
            || dma_next[buffer->owner][op] == DMA_ILLEGAL) {
            buffer->illegal++;
            return -1;
        }
        if (op == DMA_SUBMIT) {
            cache_clean(buffer->data, sizeof buffer->data);
        } else if (op == DMA_CLAIM) {
            cache_invalidate(buffer->data, sizeof buffer->data);
        }
        buffer->owner = (enum dma_owner)dma_next[buffer->owner][op];
        return 0;
    }

    /* The CPU may touch the bytes only while it owns them. */
    uint8_t *dma_buffer_data(struct dma_buffer *buffer)
    {
        return buffer->owner == DMA_CPU ? buffer->data : NULL;
    }

    /* ---- host test ---- */
    static unsigned int cleans, invalidates;
    void cache_clean(const void *data, size_t length) { (void)data; (void)length; cleans++; }
    void cache_invalidate(void *data, size_t length) { (void)data; (void)length; invalidates++; }

    int main(void)
    {
        struct dma_buffer buffer = { .owner = DMA_FREE };
        int legal = 0;

        /* The full cycle. */
        assert(dma_buffer_apply(&buffer, DMA_ACQUIRE) == 0 && dma_buffer_data(&buffer) != NULL);
        assert(dma_buffer_apply(&buffer, DMA_SUBMIT) == 0 && dma_buffer_data(&buffer) == NULL);
        assert(dma_buffer_apply(&buffer, DMA_RELEASE) == -1);      /* free while the device owns it */
        assert(dma_buffer_apply(&buffer, DMA_SUBMIT) == -1);       /* double submit */
        assert(dma_buffer_apply(&buffer, DMA_COMPLETE) == 0);
        assert(dma_buffer_apply(&buffer, DMA_COMPLETE) == -1);     /* spurious second interrupt */
        assert(dma_buffer_data(&buffer) == NULL);                  /* done, but not yet claimed */
        assert(dma_buffer_apply(&buffer, DMA_CLAIM) == 0 && dma_buffer_data(&buffer) != NULL);
        assert(dma_buffer_apply(&buffer, DMA_RELEASE) == 0);
        assert(cleans == 1u && invalidates == 1u && buffer.illegal == 3u);

        /* Every state x operation pair: exactly 5 legal, and illegal ones change nothing. */
        for (int owner = 0; owner < DMA_OWNER_COUNT; owner++) {
            for (int op = 0; op < DMA_OP_COUNT; op++) {
                buffer.owner = (enum dma_owner)owner;
                if (dma_buffer_apply(&buffer, (enum dma_op)op) == 0) {
                    legal++;
                } else {
                    assert(buffer.owner == (enum dma_owner)owner);
                }
            }
        }
        assert(legal == 5);
        buffer.owner = (enum dma_owner)7;                          /* corrupted state */
        assert(dma_buffer_apply(&buffer, DMA_ACQUIRE) == -1);
        return 0;
    }
    ```

    The table is the whole ownership model: five legal transitions, and everything else
    is rejected without a state change. The test checks this for all 20 combinations
    instead of trusting the table. Two details matter on real hardware:

    - **Cache maintenance is tied to the transfer of ownership**: clean when the device
      takes the buffer, invalidate when the CPU claims it back. It is never left to the
      caller to remember.
    - **`DMA_DONE` is separate from `DMA_CPU`.** The interrupt only records completion, and
      the task that claims the buffer does the cache invalidate and checks the transfer
      status. `dma_buffer_data` returns NULL until then, so code cannot read stale bytes
      through a convenient pointer.

    A buffer the device owns cannot be released. Shutdown must first abort the channel
    and then wait for `DMA_COMPLETE` (or an abort-done state), which is exercise 6's
    rule applied to one buffer.

??? note "Exercise 5: reviewing the reference-counted buffer"
    Findings on the page's `shared_buffer`:

    | Problem | Consequence |
    | --- | --- |
    | `++references` and `--references` are not atomic | two threads lose an update: a double free, or a leak. TSan on the page's code: `WARNING: ThreadSanitizer: data race ... in buffer_retain` |
    | no overflow check on retain | 2^32 retains wrap to 0, and the next release frees an object still in use. Refcount overflows have been exploitable kernel bugs |
    | no underflow check on release | an extra release wraps 0 to `UINT_MAX`, which hides the bug and leaks the object |
    | no defined initial count or creator | nothing says who holds the first reference |
    | retain on an object you do not hold | if another thread may be releasing the last reference, retain races with `free`. Retain is valid only from a held reference |
    | cycles | two buffers that reference each other never reach 0. Make back-pointers non-owning |
    | data is unprotected | the count guards the object's *lifetime*, not its contents. Concurrent writers still need a lock |

    A corrected version, with a two-part test: four threads retain and release
    concurrently, and the limit check is exercised directly:

    ```c
    #include <assert.h>
    #include <limits.h>
    #include <pthread.h>
    #include <stdatomic.h>
    #include <stdbool.h>
    #include <stddef.h>
    #include <stdlib.h>

    #define REFERENCES_MAX (UINT_MAX / 2u)  /* far from wrap-around; reaching it is a bug */

    struct shared_buffer {
        atomic_uint references;
        unsigned char *data;
    };

    /* Returns a buffer holding one reference, owned by the caller. */
    struct shared_buffer *buffer_create(size_t length)
    {
        struct shared_buffer *buffer = malloc(sizeof *buffer);

        if (buffer == NULL) {
            return NULL;
        }
        buffer->data = malloc(length);
        if (buffer->data == NULL) {
            free(buffer);
            return NULL;
        }
        atomic_init(&buffer->references, 1u);
        return buffer;
    }

    /* The caller must already hold a reference. Returns false, taking nothing, at the limit. */
    bool buffer_retain(struct shared_buffer *buffer)
    {
        unsigned int old = atomic_load_explicit(&buffer->references, memory_order_relaxed);

        do {
            if (old == 0u || old >= REFERENCES_MAX) {
                return false;               /* 0: already being freed, so the caller had no reference */
            }
        } while (!atomic_compare_exchange_weak_explicit(&buffer->references, &old, old + 1u,
                                                        memory_order_relaxed, memory_order_relaxed));
        return true;
    }

    void buffer_release(struct shared_buffer **buffer)
    {
        unsigned int old;

        if (buffer == NULL || *buffer == NULL) {
            return;
        }
        /* acq_rel: our writes to data happen before the free, whichever thread frees. */
        old = atomic_fetch_sub_explicit(&(*buffer)->references, 1u, memory_order_acq_rel);
        assert(old != 0u);                  /* more releases than references */
        if (old == 1u) {
            free((*buffer)->data);
            free(*buffer);
        }
        *buffer = NULL;
    }

    static void *user(void *arg)
    {
        struct shared_buffer *shared = arg;     /* main retained one reference for us */

        for (int i = 0; i < 100000; i++) {
            struct shared_buffer *local = shared;

            if (buffer_retain(local)) {
                assert(local->data[0] == 42u);  /* read only: the count guards lifetime, not data */
                buffer_release(&local);
            }
        }
        buffer_release(&shared);
        return NULL;
    }

    int main(void)
    {
        struct shared_buffer *buffer = buffer_create(16u);
        pthread_t threads[4];

        buffer->data[0] = 42u;
        for (int i = 0; i < 4; i++) {
            assert(buffer_retain(buffer));
            pthread_create(&threads[i], NULL, user, buffer);
        }
        buffer_release(&buffer);                /* main's reference; the last thread frees */
        for (int i = 0; i < 4; i++) {
            pthread_join(threads[i], NULL);
        }

        struct shared_buffer *limit = buffer_create(1u);
        atomic_store(&limit->references, REFERENCES_MAX);
        assert(!buffer_retain(limit));          /* refused instead of wrapping */
        atomic_store(&limit->references, 1u);
        buffer_release(&limit);
        return 0;
    }
    ```

    It passes under ASan and under TSan. The TSan run caught a race in the first draft of
    this test, where the threads *wrote* `data[0]`. That is the last row of the table: the
    reference count made the object live long enough but did not make the writes safe.

??? note "Exercise 6: a shutdown test with late interrupts and requests"
    ```c
    #include <assert.h>
    #include <stdbool.h>
    #include <stddef.h>
    #include <stdlib.h>

    enum { RESULT_OK, RESULT_CANCELLED };

    struct driver {
        bool accepting;
        bool irq_enabled;
        bool busy;                                  /* one transfer in flight */
        void (*done)(void *context, int result);
        void *context;
        void (*phase_hook)(struct driver *driver, int phase);  /* test only: NULL in production */
    };

    int driver_submit(struct driver *driver)
    {
        if (!driver->accepting || driver->busy) {
            return -1;
        }
        driver->busy = true;
        return 0;
    }

    void driver_isr(struct driver *driver)          /* transfer-complete interrupt */
    {
        if (!driver->irq_enabled || !driver->busy) {
            return;
        }
        driver->busy = false;
        driver->done(driver->context, RESULT_OK);
    }

    static void hook(struct driver *driver, int phase)
    {
        if (driver->phase_hook != NULL) {
            driver->phase_hook(driver, phase);
        }
    }

    void driver_shutdown(struct driver *driver)
    {
        driver->accepting = false;                  /* 1: reject new work */
        hook(driver, 1);
        driver->irq_enabled = false;                /* 2: no more completions from hardware */
        hook(driver, 2);
        if (driver->busy) {                         /* 3: cancel what is in flight */
            driver->busy = false;
            driver->done(driver->context, RESULT_CANCELLED);
        }
        hook(driver, 3);
        driver->done = NULL;                        /* 4: forget the caller's context */
        driver->context = NULL;
        hook(driver, 4);
    }

    /* ---- test: the interrupt arrives before shutdown, at each phase, or never ---- */
    struct client {
        unsigned int completions;
    };

    static int interrupt_phase;                     /* 0: before shutdown; 5: never */

    static void on_done(void *context, int result)
    {
        (void)result;
        ((struct client *)context)->completions++;
    }

    static void at_phase(struct driver *driver, int phase)
    {
        if (phase == interrupt_phase) {
            driver_isr(driver);                     /* the interrupt fires here */
        }
        assert(driver_submit(driver) == -1);        /* a late request is always refused */
    }

    int main(void)
    {
        for (interrupt_phase = 0; interrupt_phase <= 5; interrupt_phase++) {
            struct client *client = calloc(1u, sizeof *client);
            struct driver driver = { true, true, false, on_done, client, at_phase };

            assert(driver_submit(&driver) == 0);
            if (interrupt_phase == 0) {
                driver_isr(&driver);
            }
            driver_shutdown(&driver);
            assert(client->completions == 1u);      /* exactly once: completed or cancelled */
            free(client);                           /* the caller may free its context now */
            driver_isr(&driver);                    /* a late interrupt must not touch it */
        }
        return 0;
    }
    ```

    The test-only `phase_hook` simulates an interrupt that preempts shutdown between
    steps. The loop fires it before shutdown, at each of the four phases, and never. Every
    run must show exactly one completion, either real or cancelled, and no accepted request
    after shutdown has begun. After the context is freed, one more interrupt runs, so ASan
    would report any access to it. Breaking the order makes the test fail:

    ```text
    # "reject new work" moved to the end:
    ex6.c:76: at_phase: Assertion `driver_submit(driver) == -1' failed.
    # context cleared before the in-flight transfer is cancelled:
    ex6.c:90: main: Assertion `client->completions == 1u' failed.
    ```

    The hook only places the interrupt *between* steps. An interrupt *within* a step is
    prevented differently: each step's state change must be atomic with respect to the
    ISR, by masking the interrupt around it or by using atomics. A host test with a
    thread standing in for the ISR, under TSan, checks that.

## Common Mistakes

- Releasing resources in acquisition order rather than reverse order.
- Assuming a non-null pointer means complete initialization.
- Publishing an object before all required fields and dependencies are ready.
- Calling the wrong allocator’s release function.
- Freeing or reusing DMA storage before completion.
- Holding locks across blocking or callback operations.
- Treating reference counting as synchronization or cycle collection.
- Forgetting to invalidate handles after destruction.
- Allowing new work during shutdown.
- Making cleanup depend on the exact failure path.

## Debugging Checklist

1. List every resource and its owner in a table.
2. Log acquisition, transfer, quiescence, and release events.
3. Inject failure after each acquisition step.
4. Assert legal lifecycle states at public entry points.
5. Check allocator and release pairing.
6. Trace callbacks, IRQs, tasks, and DMA before freeing shared state.
7. Add generation counters or poison patterns for stale handles.
8. Test repeated shutdown and partial-start cleanup.

## Related Topics

- [Modular Design And APIs overview](./index.md)
- [APIs And Opaque Types](./api-and-opaque-types.md)
- [Error Handling](./error-handling.md)
- [Semantics And Memory](../semantics-and-memory/index.md)
- [Embedded C And Hardware](../embedded-c-and-hardware/index.md)
- [C Programming](../index.md)

## References

- [ISO/IEC 9899 standards and drafts](https://open-std.org/jtc1/sc22/wg14/www/standards.html)
- [C11 public draft N1570](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf)
- [POSIX close specification](https://pubs.opengroup.org/onlinepubs/9799919799/functions/close.html)
- [CERT C memory-management rules](https://wiki.sei.cmu.edu/confluence/display/c)
