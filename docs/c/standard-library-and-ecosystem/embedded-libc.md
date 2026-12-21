---
status: draft
reviewed: false
domain: c
difficulty: intermediate
last_reviewed: null
---

# Embedded libc Implementations

An embedded libc supplies some or all of the C library in a runtime with limited memory, no filesystem, custom startup, and target-specific I/O. Choosing a libc is a system decision involving compiler ABI, linker scripts, syscall retargeting, reentrancy, allocation, code size, licensing, and support.

## Learning Objectives

- Compare the roles of newlib, picolibc, musl, glibc, and vendor libraries.
- Understand syscall stubs and retargeting.
- Recognize reentrancy and libc-lock requirements.
- Measure printf, scanf, math, locale, and malloc footprint.
- Choose semihosting, UART, host syscalls, or no I/O deliberately.
- Verify startup, heap, stack, and thread integration.

## Implementation Families

| Implementation | Typical environment | Design concern |
| --- | --- | --- |
| glibc | GNU/Linux hosted processes | Broad features, dynamic integration, larger runtime |
| musl | Linux and static/minimal systems | Small, standards-focused, static-linking suitability |
| newlib | Cross-compiled and embedded systems | Retargeting, reentrancy, heap and syscall hooks |
| newlib-nano | Reduced newlib configuration | Footprint tradeoffs and feature limitations |
| picolibc | Resource-constrained embedded targets | Size, modern toolchains, configurable stdio and allocation |
| Vendor libc | MCU SDK or proprietary toolchain | ABI, support, feature and documentation boundaries |

The table is a starting point, not a benchmark. Check the exact build, target, version, and configuration.

## Syscall Retargeting

An embedded libc may call project-provided low-level functions for I/O and process behavior:

~~~c
#include <stddef.h>
#include <sys/types.h>

int uart_putc(unsigned char byte);

ssize_t _write(int file, const void *buffer, size_t length)
{
    const unsigned char *bytes = buffer;
    (void)file;

    for (size_t i = 0u; i < length; ++i) {
        if (uart_putc(bytes[i]) != 0) {
            return -1;
        }
    }

    return (ssize_t)length;
}
~~~

Names and signatures vary by toolchain. Some environments use write, _write, __write, fputc hooks, or a board-specific port. Verify the linker map to see which symbol the libc actually references.

Retargeting also needs policies for read, close, lseek, fstat, isatty, exit, abort, sbrk, and time where the selected library expects them. Returning plausible success from an unsupported stub can be worse than returning a clear error.

## Heap Integration

A libc allocator needs a defined memory source:

~~~c
#include <stddef.h>
#include <stdint.h>

extern unsigned char __heap_start__;
extern unsigned char __heap_end__;

static unsigned char *heap_cursor = &__heap_start__;

void *simple_sbrk(ptrdiff_t increment)
{
    unsigned char *next = heap_cursor + increment;
    if (next < &__heap_start__ || next > &__heap_end__) {
        return (void *)-1;
    }

    unsigned char *previous = heap_cursor;
    heap_cursor = next;
    return previous;
}
~~~

This is illustrative only. A real allocator needs alignment, overflow checks, concurrency protection, stack collision detection, and a linker-defined contract. Do not implement sbrk by pointer arithmetic across unrelated objects without the implementation’s supported model.

Many embedded products avoid a general libc heap and provide a project allocator, pool, or arena instead.

## Reentrancy And Locks

Library calls can share global state such as errno, locale, stdio buffers, malloc metadata, and random state. A libc may provide a reentrancy structure or require hooks for allocator locking.

Newlib, for example, documents reentrant variants and malloc lock hooks. The project must integrate those with task context and interrupt restrictions. A library that is reentrant is not automatically safe from an ISR or free of blocking.

Check:

- whether errno is per-thread;
- whether stdio streams are locked;
- whether malloc is protected;
- whether locale is global;
- whether the library uses TLS;
- whether calls can invoke syscalls;
- whether callbacks or hooks re-enter the library.

## printf Footprint

Formatted I/O is configurable but can be expensive:

- integer formatting;
- floating-point formatting;
- scanning;
- locale and wide-character support;
- stream buffering;
- locking;
- heap allocation;
- syscall retargeting.

Measure variants rather than guessing:

~~~sh
arm-none-eabi-size firmware.elf
arm-none-eabi-nm -S --size-sort firmware.elf | tail
arm-none-eabi-objdump -h firmware.elf
~~~

A project logger with fixed-format event records may provide better bounded behavior than general printf. If printf is retained for diagnostics, disable unused features and keep it out of time-critical paths.

## Semihosting

Semihosting routes target I/O through a debugger. It is useful during early development but usually has unbounded latency and may fault or block when no debugger is attached.

Never leave semihosting on a production real-time or field-recovery path without an explicit product requirement and watchdog policy. Provide a compile-time or link-time way to remove it.

## Startup And Termination

The libc may expect startup code to:

- initialize stack and vector state;
- copy initialized data;
- clear bss;
- initialize constructors or runtime tables where applicable;
- set up heap and reentrancy;
- call main or the freestanding entry;
- route exit and abort behavior.

A microcontroller reset handler may never return from main. Define what a returned main means, whether interrupts and clocks are configured, and how fatal termination records evidence.

## Selecting A libc

Evaluate:

- required C edition and headers;
- compiler and ABI compatibility;
- code and data footprint;
- heap behavior and locking;
- reentrancy and TLS;
- floating-point and locale support;
- filesystem and syscall assumptions;
- diagnostics and debugger integration;
- licensing and maintenance;
- tests on the exact target and optimization profile.

Do not switch libc only because a hello-world image is smaller. Measure the functions used by the product and verify corner-case behavior.

## Exercises

1. Inspect a target map and identify libc objects pulled in by printf, malloc, and math.
2. Trace one write call from application source to UART or host output.
3. Implement and test explicit unsupported-syscall failures.
4. Compare newlib, newlib-nano, or picolibc configurations on a representative image.
5. Test libc calls from multiple tasks and document required locks or reentrancy setup.
6. Run with and without semihosting and record latency and failure behavior.
7. Verify startup data, bss, heap, TLS, and termination integration.

### Model Answers

Try each exercise before opening its answer. Where an exercise asks you to build
something, the answer shows one good solution, not the only one.

??? note "Exercise 1: libc objects in the map file"
    ```sh
    arm-none-eabi-gcc ... -Wl,-Map=firmware.map,--cref -o firmware.elf
    grep -A1 'libc.*(.*printf.*)\|libc.*(.*malloc.*)\|libm' firmware.map
    ```

    The start of the map ("Archive member included to satisfy reference by file (symbol)")
    names each object and who asked for it. From a static host build (glibc):

    ```text
    libc.a(vfprintf-internal.o)
                                  libc.a(fxprintf.o) (__vfprintf_internal)
    libc.a(printf_fp.o)
                                  libc.a(vfprintf-internal.o) (__printf_fp)
    ```

    So `printf_fp.o` came in because of `vfprintf`, not because the application prints a
    float. Follow the chain up to the first **project** object: that call is the one to
    remove. `--cref` lists every other user of the symbol, in case there are more.

??? note "Exercise 2: tracing one write call"
    On the target: `printf` → stdio buffer → `_write_r` → `_write` (project stub) →
    `uart_putc`. A breakpoint in `_write` and a backtrace confirm it. The same on the host,
    with output redirected to a pipe:

    ```text
    $ gdb -batch -ex 'set breakpoint pending on' -ex 'break write' -ex run -ex bt ./hello | cat
    #0  __GI___libc_write (fd=1, ..., nbytes=5)
    #1  _IO_new_file_write
    ...
    #6  _IO_cleanup ()
    #8  __GI_exit
    ```

    `main` is not in the backtrace. Output to a pipe is fully buffered, so `printf` only
    filled the buffer, and `exit` wrote it. This explains lost firmware output: a target that
    never calls `exit` and resets loses whatever is still in the buffer. Use `fflush`, or
    `setvbuf(stdout, NULL, _IONBF, 0)` at the cost of more `_write` calls.

??? note "Exercise 3: syscall stubs that fail explicitly"
    ```c
    #define _DEFAULT_SOURCE                     /* S_IFCHR with -std=c17 on glibc */
    #include <assert.h>
    #include <errno.h>
    #include <sys/stat.h>
    #include <sys/types.h>

    /* The console (1, 2) is a character device; nothing else exists. */
    int _fstat(int file, struct stat *status)
    {
        if (file != 1 && file != 2) {
            errno = EBADF;
            return -1;
        }
        *status = (struct stat){ .st_mode = S_IFCHR };
        return 0;
    }

    int _isatty(int file)
    {
        if (file == 1 || file == 2) {
            return 1;
        }
        errno = EBADF;
        return 0;                               /* isatty reports failure as 0, not -1 */
    }

    int _open(const char *path, int flags, int mode)
    {
        (void)path;
        (void)flags;
        (void)mode;
        errno = ENOSYS;
        return -1;
    }

    off_t _lseek(int file, off_t offset, int whence)
    {
        (void)offset;
        (void)whence;
        errno = (file == 1 || file == 2) ? ESPIPE : EBADF;
        return -1;
    }

    int main(void)
    {
        struct stat status;

        errno = 0;
        assert(_open("/config", 0, 0) == -1 && errno == ENOSYS);
        assert(_lseek(1, 0, 0) == -1 && errno == ESPIPE);
        assert(_fstat(1, &status) == 0 && S_ISCHR(status.st_mode));
        assert(_fstat(7, &status) == -1 && errno == EBADF);
        assert(_isatty(7) == 0 && errno == EBADF);
        return 0;
    }
    ```

    Every stub sets `errno`; otherwise the caller reports an old, unrelated error. If `_open`
    returned 0 instead, `fopen` would seem to work and the configuration would be "read" from
    nowhere. For calls that must never happen, leave the stub out: the link error is the best
    report.

??? note "Exercise 4: comparing libc configurations"
    Build the **product** image with each configuration and change nothing else:

    | Configuration | Flags (GNU Arm toolchain) | Watch for |
    | --- | --- | --- |
    | newlib | (default) | full formatting, larger reentrancy structure |
    | newlib-nano | `--specs=nano.specs` | `%f` prints nothing unless linked with `-u _printf_float`; `%lld` may be missing |
    | picolibc | `--specs=picolibc.specs` | different stdio implementation; the formatter variant is selectable |

    Record for each: `size` (`text`, `data`, `bss`), the peak stack of the logging task, heap
    use after startup, and the result of the same functional tests. The tests matter most: a
    smaller image that prints `%lld` or `%f` wrongly is not a saving.

    No numbers are given here, because they are useful only for your image, toolchain version,
    and flags.

??? note "Exercise 5: libc calls from several tasks"
    Test: two tasks run `malloc`/`free`, `snprintf`, and a call that sets `errno` in a loop,
    with preemption enabled. Each checks that its own `errno` and its own buffer contents
    survive. Setup needed for newlib with FreeRTOS:

    | Shared state | Requirement |
    | --- | --- |
    | `errno`, `strtok` state | a `struct _reent` per task: `configUSE_NEWLIB_REENTRANT` = 1 |
    | Heap | `__malloc_lock` and `__malloc_unlock`; the default versions may do nothing |
    | `FILE` streams | the libc's own locks, or only one task that prints |
    | Locale | set once before the scheduler starts, or never |

    The malloc lock must be **recursive**, because the library can take it again while holding
    it. Suspending the scheduler fulfills this:

    <!-- c-check: skip -- needs the newlib and FreeRTOS headers -->
    ```c
    #include <reent.h>
    #include "FreeRTOS.h"
    #include "task.h"

    void __malloc_lock(struct _reent *reent)
    {
        (void)reent;
        configASSERT(!xPortIsInsideInterrupt());    /* no malloc in an ISR */
        vTaskSuspendAll();                          /* calls nest */
    }

    void __malloc_unlock(struct _reent *reent)
    {
        (void)reent;
        (void)xTaskResumeAll();
    }
    ```

    A passing stress test shows only that no fault occurred. Also check in the map file that
    your `__malloc_lock` was linked, not the library's version.

??? note "Exercise 6: with and without semihosting"
    Measure one `printf("x\n")` with the cycle counter (`DWT->CYCCNT`) in each configuration:

    | Configuration | Expected behavior |
    | --- | --- |
    | Semihosting, debugger attached | works, but the core **halts** for each call; typically milliseconds |
    | Semihosting, no debugger | `BKPT 0xAB` is not handled: HardFault on Cortex-M, so the device seems dead |
    | UART, blocking | about 87 µs per character at 115200 baud |
    | UART, queued | a short copy; the time does not depend on the baud rate |

    The second row is the classic "works only with the debugger" failure. Prevent it in the
    release build: link without `rdimon.specs`, and check that no semihosting code remains
    with `arm-none-eabi-objdump -d firmware.elf | grep 'bkpt.*0x00ab'`.

??? note "Exercise 7: a startup self-test"
    ```c
    #include <stdbool.h>
    #include <stddef.h>
    #include <stdint.h>
    #include <stdlib.h>

    static volatile uint32_t data_probe = 0x12345678u;      /* .data: copied from flash */
    static volatile uint32_t bss_probe;                     /* .bss: cleared */
    static _Thread_local volatile uint32_t tls_probe = 0xA5u;

    /* Call first in main. Returns 0, or the number of the failed check. */
    int startup_self_test(void)
    {
        void *block;
        bool aligned;

        if (data_probe != 0x12345678u) {
            return 1;
        }
        if (bss_probe != 0u) {
            return 2;
        }
        block = malloc(16u);
        aligned = (uintptr_t)block % _Alignof(max_align_t) == 0u;
        if (block == NULL || !aligned) {
            free(block);
            return 3;
        }
        free(block);
        return tls_probe == 0xA5u ? 0 : 4;
    }

    int main(void)
    {
        return startup_self_test();
    }
    ```

    - Run it after a **warm reset** too. After power-on, RAM may be zero by chance and hide a
      missing `.bss` loop.
    - Leave out the heap or TLS check if the product does not use them. On an RTOS, repeat the
      TLS check in two tasks.
    - **Termination:** make `main` return once in a test build and check that the device ends in
      the defined place (fault record and reset), not in random code after the startup call.

## Common Mistakes

- Assuming a hosted libc and embedded libc have the same facilities and costs.
- Providing syscall stubs that claim success without implementing behavior.
- Ignoring allocator alignment, bounds, or concurrency.
- Calling non-reentrant libc functions from multiple tasks.
- Using printf or semihosting in real-time or fault paths.
- Assuming errno and stdio are ISR-safe.
- Measuring only a trivial program instead of the product image.
- Forgetting libc startup and termination requirements.
- Mixing incompatible compiler, libc, startup, and linker configurations.
- Treating newlib or picolibc defaults as universal target behavior.

## Debugging Checklist

1. Identify the exact libc, version, configuration, compiler, and ABI.
2. Inspect undefined and resolved symbols in the map and ELF.
3. Trace retargeted I/O and allocator calls.
4. Check reentrancy, TLS, locks, and interrupt context.
5. Measure code, data, stack, heap, and worst-case latency.
6. Test missing debugger, absent filesystem, allocation failure, and syscall errors.
7. Verify startup and fatal termination paths.
8. Record the configuration used to produce the measured image.

## Related Topics

- [Standard Library And Ecosystem overview](./index.md)
- [Standard Library Overview](./standard-library-overview.md)
- [I/O, Diagnostics, And Errors](./io-diagnostics-and-errors.md)
- [Memory Layout And Allocation](../semantics-and-memory/memory-layout-and-allocation.md)
- [Compilation, Linking, And ABI](../compilation-linking-and-abi/index.md)
- [Embedded C And Hardware](../embedded-c-and-hardware/index.md)
- [C Programming](../index.md)

## References

- [newlib C library documentation](https://sourceware.org/newlib/libc.html)
- [newlib documentation index](https://sourceware.org/newlib/docs.html)
- [picolibc project documentation](https://github.com/picolibc/picolibc)
- [musl libc](https://musl.libc.org/)
- [GNU C Library manual](https://sourceware.org/glibc/manual/)
