---
status: draft
reviewed: false
domain: c
difficulty: intermediate
last_reviewed: null
---

# Standard Library Overview

The ISO C library is organized into headers that declare types, macros, functions, and objects. The standard defines contracts, not one implementation strategy. A hosted implementation must provide the required facilities for its selected edition; a freestanding implementation has a smaller minimum set and may omit or replace many runtime services.

## Learning Objectives

- Map common headers to their responsibilities.
- Distinguish ISO C facilities from POSIX and implementation extensions.
- Understand hosted and freestanding library requirements.
- Check feature, version, and implementation availability.
- Treat library preconditions and postconditions as part of API design.
- Evaluate a library call for embedded cost and execution context.

## Header Map

| Header | Main facilities | Embedded questions |
| --- | --- | --- |
| stddef.h | size_t, ptrdiff_t, NULL, offsetof | Are size and pointer-difference types used correctly? |
| stdint.h | fixed-width integer types and limits | Does the target provide the requested exact width? |
| inttypes.h | integer format and conversion macros | Are diagnostics and serialization widths explicit? |
| limits.h | implementation limits | What are CHAR_BIT and integer ranges? |
| stdbool.h | bool, true, false before C23 | Is the selected language mode consistent? |
| stdlib.h | allocation, conversion, exit, search, sort | Is allocation bounded and allowed in this context? |
| string.h | byte and string operations | Are bounds, overlap, and termination valid? |
| stdio.h | streams and formatted I/O | Does this pull in locks, heap, or syscalls? |
| errno.h | error indicator macros | Is errno available and context-safe on this libc? |
| assert.h | diagnostic assertions | What happens when assertions are disabled? |
| math.h | floating-point functions | Is libm present and is the cost acceptable? |
| time.h | calendar and processor time | What clock and resolution does the target provide? |
| ctype.h | character classification and case conversion | Is locale state configured and input unsigned-char safe? |
| stdatomic.h | atomic types and operations | Which lock-free and memory-order guarantees exist? |
| threads.h | C11 thread API | Does the target provide a C threads runtime? |
| signal.h | ISO signal interface | Which signals and contexts are meaningful on the target? |
| setjmp.h | non-local control transfer | Is cleanup and asynchronous use safe? |

The exact set and behavior depend on the selected C edition and implementation. Check the target’s headers and documentation instead of assuming a desktop libc is representative.

## Hosted And Freestanding

Hosted implementations provide a defined program startup and the full standard library. Freestanding implementations are allowed a smaller environment, including a limited set of headers and functions. The implementation may provide additional facilities, but application code must not assume hosted services exist in early boot or bare-metal firmware.

A freestanding project often supplies:

- startup and reset code;
- a minimal memcpy, memset, and integer runtime;
- system-call stubs or retargeting hooks;
- a linker script and section initialization;
- a selected allocator or no allocator;
- UART or semihosting diagnostics;
- board and interrupt support.

The C language remains C even when main, files, processes, and a normal exit path do not exist.

## Version And Feature Selection

Select the language edition explicitly:

~~~sh
cc -std=c17 -Wall -Wextra -Wpedantic -c module.c
~~~

Do not use a header’s presence as the only compatibility test. Check:

- compiler language mode;
- libc version;
- target feature macros;
- optional type or function definitions;
- link libraries and startup objects;
- ABI and syscall support.

Use a portability header for project policy:

~~~c
#ifndef PROJECT_C_FEATURES_H
#define PROJECT_C_FEATURES_H

#if defined(__STDC_VERSION__) && __STDC_VERSION__ >= 201112L
#define PROJECT_HAS_C11 1
#else
#define PROJECT_HAS_C11 0
#endif

#endif
~~~

Compiler predefined macros describe the implementation, not a guarantee that every related library feature is present.

## Library Contracts

Read each facility’s contract for:

- valid argument ranges and null rules;
- object lifetime and required storage;
- return values and error indicators;
- allocation and release behavior;
- thread safety and reentrancy;
- locale or global state;
- blocking and cancellation;
- signal or interrupt restrictions;
- undefined behavior on violations.

A function can be standard and still be wrong for an ISR, bootloader, safety path, or hard real-time loop.

## Hosted-Only Assumptions

Common assumptions that must be challenged in firmware include:

- stderr exists and is connected to a console;
- file streams are available;
- malloc never fails;
- time returns wall-clock time;
- environment variables exist;
- locale data is initialized;
- threads.h maps to the project RTOS;
- signals interrupt execution in a useful way;
- exit performs a meaningful shutdown;
- floating-point and formatted I/O are cheap.

Wrap such facilities behind project interfaces when multiple environments are supported.

## Portability Layers

A useful structure is:

~~~c
#include <stddef.h>

struct diagnostic_port {
    int (*write)(void *context, const char *data, size_t length);
    void *context;
};

int diagnostic_write(const struct diagnostic_port *port,
                     const char *data, size_t length);
~~~

The policy module depends on diagnostic_port. The host, RTOS, and bare-metal adapters decide whether the implementation uses write, fwrite, a queue, or a UART.

Do not put POSIX or vendor types in a portable layer unless that layer is explicitly platform-specific.

## Exercises

1. Categorize every header used by a small firmware module as ISO C, POSIX, RTOS, vendor, or project-local.
2. Build a freestanding-style test configuration with a restricted library and identify missing assumptions.
3. Create a portability header for C version, fixed-width types, atomics, and compiler diagnostics.
4. Measure the linked-image change from adding formatted I/O, floating-point math, and dynamic allocation.
5. Write a project wrapper for diagnostic output and provide host and target adapters.
6. Review a library call for null, bounds, lifetime, blocking, allocation, and error behavior.

### Model Answers

Try each exercise before opening its answer. Where an exercise asks you to build
something, the answer shows one good solution, not the only one.

??? note "Exercise 1: categorize the headers of a firmware module"
    Example: a sensor task on a Cortex-M running FreeRTOS.

    | Header | Category | Consequence |
    | --- | --- | --- |
    | `<stdint.h>`, `<stddef.h>` | ISO C, freestanding | available everywhere |
    | `<string.h>`, `<stdio.h>` | ISO C, hosted only in C17 | a libc must be linked |
    | `<unistd.h>` | POSIX | present in newlib, but the calls need project stubs |
    | `FreeRTOS.h`, `queue.h` | RTOS | keep in the RTOS adapter |
    | `stm32f4xx_hal.h` | vendor | keep in the board adapter |
    | `sensor.h` | project-local | may include only the first two rows |

    `gcc -MM sensor.c` lists the project headers a file really includes, also the indirect
    ones; `-M` adds the system headers.

??? note "Exercise 2: a freestanding-style test configuration"
    Compile the module as freestanding, then list what it still expects from outside:

    ```sh
    gcc -std=c17 -ffreestanding -Os -c module.c -o module.o
    nm -u module.o          # every undefined symbol is an assumption
    ```

    Compare the list with an allowlist in CI. Two kinds of entries need attention:

    - **Hosted calls** (`snprintf`, `malloc`, `__errno_location`): move them behind a port,
      or accept a libc dependency on purpose.
    - **`memcpy`, `memmove`, `memset`, `memcmp`**: GCC may generate these calls even with
      `-ffreestanding`, for example for a structure assignment. The project must supply them.

    `-ffreestanding` does not hide hosted headers: `#include <stdio.h>` still compiles on the
    host. The problem appears only in the symbol list or at link time with `-nostdlib`.

??? note "Exercise 3: a portability header"
    ```c
    /* project_port.h */
    #ifndef PROJECT_PORT_H
    #define PROJECT_PORT_H

    #if !defined(__STDC_VERSION__) || __STDC_VERSION__ < 201112L
    #error "C11 or later is required"
    #endif

    #include <limits.h>
    #include <stdint.h>

    _Static_assert(CHAR_BIT == 8, "8-bit bytes are required");

    #ifndef UINT32_MAX
    #error "uint32_t is required"
    #endif

    #ifdef __STDC_NO_ATOMICS__
    #define PROJECT_HAS_ATOMICS 0
    #else
    #define PROJECT_HAS_ATOMICS 1
    #include <stdatomic.h>
    #endif

    #if defined(__GNUC__)
    #define PROJECT_PRINTF(format, first) __attribute__((format(printf, format, first)))
    #else
    #define PROJECT_PRINTF(format, first)
    #endif

    #endif
    ```

    Hard requirements stop the build; optional features become a 0/1 macro. Always defining
    the macro lets `-Wundef` find misspelled names in `#if`. Exact-width types are optional in
    ISO C, so `UINT32_MAX` tests whether `uint32_t` exists.

??? note "Exercise 4: linked-image cost of printf, math, and malloc"
    Build one program per facility, with the same flags, and compare with an empty `main`:

    ```sh
    gcc -std=c17 -Os -ffunction-sections -Wl,--gc-sections -static x.c -o x -lm
    size x
    ```

    Growth of `text` over the empty program (GCC 11, static glibc 2.35, x86-64):

    | Added call | Growth in bytes |
    | --- | --- |
    | `snprintf("%d")` | 288 |
    | `snprintf("%.2f")` | 320 |
    | `malloc` + `free` | 72 |
    | `sinf` | 2192 |

    The first three numbers are misleading. The empty program is already 768,983 bytes,
    because glibc's own startup and error paths pull in the same code: `vfprintf` (23 KB),
    its floating-point part (13 KB), and `malloc` (35 KB). A small embedded libc does not do
    this, so there the first call pays the full price. Measure with the target's libc, and
    check in the map file **why** each object was linked.

??? note "Exercise 5: a diagnostic wrapper with host and target adapters"
    ```c
    #include <assert.h>
    #include <stddef.h>
    #include <stdio.h>
    #include <string.h>

    struct diagnostic_port {
        int (*write)(void *context, const char *data, size_t length);  /* 0 = all accepted */
        void *context;
    };

    int diagnostic_write(const struct diagnostic_port *port, const char *data, size_t length)
    {
        if (port == NULL || port->write == NULL || (data == NULL && length != 0u)) {
            return -1;
        }
        return length == 0u ? 0 : port->write(port->context, data, length);
    }

    /* Host adapter: context is a FILE *. */
    static int host_write(void *context, const char *data, size_t length)
    {
        return fwrite(data, 1u, length, context) == length ? 0 : -1;
    }

    /* Target adapter: a buffer that the UART interrupt drains. Never blocks. */
    struct tx_buffer {
        char data[16];
        size_t used;
    };

    static int target_write(void *context, const char *data, size_t length)
    {
        struct tx_buffer *tx = context;

        if (length > sizeof tx->data - tx->used) {
            return -1;                          /* all or nothing */
        }
        memcpy(tx->data + tx->used, data, length);  /* real target: mask the UART IRQ here */
        tx->used += length;
        return 0;
    }

    int main(void)
    {
        struct tx_buffer tx = { .used = 0u };
        struct diagnostic_port host = { host_write, stderr };
        struct diagnostic_port target = { target_write, &tx };

        assert(diagnostic_write(&host, "boot\n", 5u) == 0);
        assert(diagnostic_write(&target, "boot\n", 5u) == 0);
        assert(diagnostic_write(&target, "far too long", 12u) == -1);
        assert(tx.used == 5u && memcmp(tx.data, "boot\n", 5u) == 0);
        assert(diagnostic_write(NULL, "x", 1u) == -1);
        return 0;
    }
    ```

    The policy (argument checks, all-or-nothing) lives in the wrapper's contract; `FILE` and
    the UART appear only in the adapters.

??? note "Exercise 6: reviewing one library call"
    The call: `FILE *f = fopen(path, "rb");`

    | Aspect | Finding |
    | --- | --- |
    | Null | `path` must not be null: undefined behavior, not an error return |
    | Bounds | `path` must be terminated; `FOPEN_MAX` and `FILENAME_MAX` are the limits |
    | Lifetime | the caller owns `f` and must call `fclose` exactly once |
    | Blocking | may block on the storage or network filesystem |
    | Allocation | usually allocates the `FILE` and later its buffer |
    | Error | returns null; POSIX sets `errno`, ISO C does not promise it |

    Conclusion: fine during startup on a hosted system, not allowed in an ISR or a real-time
    loop.

## Common Mistakes

- Calling a POSIX function and describing it as ISO C.
- Assuming a header’s presence proves all functions are implemented.
- Using hosted I/O or exit in freestanding startup code.
- Ignoring the selected C version and feature macros.
- Treating standard library functions as ISR-safe by default.
- Forgetting that locale and global library state affect behavior.
- Assuming libc implementation details are ABI-portable.
- Linking a large facility without measuring flash, RAM, stack, and latency.

## Debugging Checklist

1. Identify the standard or implementation that defines the symbol.
2. Inspect the selected language mode and include search paths.
3. Check target headers and link map for the actual implementation.
4. Read preconditions, error, allocation, and context rules.
5. Measure code size, static RAM, stack, heap, and timing.
6. Test unavailable, failing, interrupted, and boundary cases.
7. Replace nonportable calls with an injected port where needed.
8. Record the library and toolchain versions in the build manifest.

## Related Topics

- [Standard Library And Ecosystem overview](./index.md)
- [Embedded libc Implementations](./embedded-libc.md)
- [POSIX And System Interfaces](./posix-and-system-interfaces.md)
- [Compilation, Linking, And ABI](../compilation-linking-and-abi/index.md)
- [Language Fundamentals](../language-fundamentals/index.md)
- [C Programming](../index.md)

## References

- [ISO/IEC 9899 standards and drafts](https://open-std.org/jtc1/sc22/wg14/www/standards.html)
- [C11 public draft N1570](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf)
- [GCC C dialect options](https://gcc.gnu.org/onlinedocs/gcc/C-Dialect-Options.html)
- [POSIX.1-2024 base definitions](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap01.html)
