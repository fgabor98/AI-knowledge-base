---
status: draft
reviewed: false
domain: c
difficulty: intermediate
last_reviewed: null
---

# Preprocessor And Macros

The preprocessor transforms source text before the compiler applies the C type system. It is useful for include guards, conditional platform configuration, generated constants, and carefully designed compile-time interfaces. It is also capable of duplicating side effects, hiding control flow, and creating configurations that no one tests.

Prefer typed C constructs when they can express the requirement.

## Learning Objectives

- Explain preprocessing and macro expansion boundaries.
- Write safe object-like and function-like macros.
- Use stringification and token pasting deliberately.
- Build conditional compilation with explicit configuration validation.
- Understand variadic macro portability.
- Inspect macro expansion and generated configuration.
- Decide when an inline function, enum, const object, or build-system feature is better.

## Object-Like Macros

An object-like macro replaces a preprocessing token sequence:

~~~c
#define SENSOR_BUFFER_SIZE 128u
#define FEATURE_DMA 1
#define PROJECT_NAME "sensor"
~~~

Use macros for compile-time configuration, include guards, conditional symbols, and values that must participate in preprocessing. Use an enum or typed const object when the value should be visible to the compiler’s type system and debugger.

Parenthesize macro replacement expressions:

~~~c
#define TIMEOUT_MS (1000u)
#define BIT_MASK(bit) (UINT32_C(1) << (bit))
~~~

A macro has no type, scope in the C sense, or runtime storage. Its replacement can be affected by surrounding tokens and operator precedence.

## Function-Like Macro Hazards

A naive macro can change grouping:

~~~c
#define BAD_SQUARE(x) x * x
#define SQUARE(x) ((x) * (x))
~~~

BAD_SQUARE(a + b) expands into a + b * a + b. SQUARE groups the expression correctly, but it still evaluates x twice:

~~~c
#define SQUARE(x) ((x) * (x))
~~~

SQUARE(read_register()) can perform two hardware reads. Prefer a static inline function when the operation has a known type:

~~~c
#include <stdint.h>

static inline uint32_t square_u32(uint32_t value)
{
    return value * value;
}
~~~

A macro that expands to multiple statements should use a do-while wrapper:

~~~c
#define CLEAR_AND_RECORD(flag, counter) \
    do {                                 \
        (flag) = false;                 \
        ++(counter);                    \
    } while (0)
~~~

The caller must provide compatible modifiable objects, and arguments should not themselves contain side effects that are evaluated more than once.

## Stringification

The hash operator turns a macro argument into a string literal:

~~~c
#define STRINGIFY_LITERAL(value) #value

const char *board_name = STRINGIFY_LITERAL(BOARD_REV_B);
~~~

Macro arguments used with stringification are not expanded before stringification. A two-level helper expands first:

~~~c
#define STRINGIFY(value) STRINGIFY_IMPL(value)
#define STRINGIFY_IMPL(value) #value

#define BOARD_REV_B 2
const char *revision_text = STRINGIFY(BOARD_REV_B);
~~~

The result is source spelling, not a runtime conversion of an arbitrary value. Use it for diagnostics and generated labels, not for unvalidated user input.

## Token Pasting

The double-hash operator combines tokens:

~~~c
#define REGISTER_NAME(prefix, number) prefix##number

int REGISTER_NAME(channel_, 0);
~~~

Token pasting is useful for repetitive declarations, but it can hide generated names and make debugging difficult. A pasted token must form a valid preprocessing token after combination.

Use a two-level helper when an argument itself must expand before pasting:

~~~c
#define PASTE(left, right) PASTE_IMPL(left, right)
#define PASTE_IMPL(left, right) left##right
~~~

Keep generated identifiers predictable and document the naming convention.

## Conditional Compilation

Conditional compilation chooses source before C parsing:

<!-- c-check: expect-error -->

~~~c
#if defined(BOARD_REV_B)
#define STATUS_LED_PIN 7u
#elif defined(BOARD_REV_A)
#define STATUS_LED_PIN 3u
#else
#error "No supported board revision selected"
#endif
~~~

Test every supported branch. An inactive branch can contain stale declarations or syntax errors that the normal build never sees.

Prefer feature decisions that are visible in a generated configuration header:

<!-- c-check: skip -- depends on a generated project_config.h -->

~~~c
#include "project_config.h"

#if PROJECT_FEATURE_DMA
void dma_start(void);
#else
void dma_start_polling(void);
#endif
~~~

Do not use the preprocessor to create large, structurally different programs when a small runtime strategy or function table would be clearer.

## Variadic Macros

C99 variadic macros accept a variable argument tail:

~~~c
#include <stdio.h>

#define LOG_ERROR(format, ...) \
    fprintf(stderr, "error: " format "\n", __VA_ARGS__)
~~~

This form requires at least one argument after format in strictly portable C99 usage. Some compilers support omitting the tail as an extension. C23 and newer compiler modes provide additional facilities; select and document the project dialect.

A safer design is often a typed logging function with a fixed context and a format attribute supplied by the compiler where available.

## Macro Hygiene

Good macro hygiene includes:

- use project-specific uppercase names;
- parenthesize parameters and replacement expressions;
- avoid evaluating an argument more than once;
- avoid names that collide with local variables;
- use a do-while wrapper for statement macros;
- avoid returning or jumping from a macro unexpectedly;
- document required types and side effects;
- keep macros short enough to inspect after expansion.

Reserved identifiers belong to the implementation. Do not create names beginning with double underscores or underscore-uppercase forms.

## Generated Configuration

Generated headers should be reproducible inputs to the build:

~~~c
#ifndef GENERATED_CONFIG_H
#define GENERATED_CONFIG_H

#define TARGET_CPU_CORTEX_M
#define TARGET_FLASH_BYTES 524288u
#define FEATURE_TRACE 1

#if FEATURE_TRACE && !defined(TARGET_CPU_CORTEX_M)
#error "Trace support requires a supported target"
#endif

#endif
~~~

Record the generator version, source configuration, board revision, compiler mode, and command-line definitions. Avoid having the build system and source headers silently disagree about a feature.

## Macro Debugging

Useful investigation commands include:

~~~sh
cc -std=c17 -E -dD source.c > source.i
cc -std=c17 -MMD -MP -c source.c -o source.o
~~~

The first shows expanded source and macro definitions. The second emits dependency information for build systems. Equivalent options exist in other toolchains.

When a macro behaves unexpectedly, reduce it to one argument, inspect expansion, and replace it temporarily with a typed function or named intermediate variable.

## Exercises

1. Replace a side-effect-prone macro with a static inline function.
2. Write a safe statement macro and test it inside an if-else without braces.
3. Build a stringification diagnostic that prints the selected board revision.
4. Generate two configuration headers and compile both feature branches.
5. Use token pasting to define register accessors, then evaluate whether the generated names remain maintainable.
6. Compare the preprocessed output of a host build and target build.

### Model Answers

Try each exercise before opening its answer. Where an exercise asks you to build
something, the answer shows one good solution, not the only one.

??? note "Exercise 1: a macro that reads a FIFO twice"
    ```c
    #include <assert.h>
    #include <stdint.h>

    #define MAX(a, b) ((a) > (b) ? (a) : (b))

    static uint16_t fifo[] = { 700u, 300u };
    static unsigned int fifo_reads;

    static uint16_t fifo_pop(void)          /* stands in for a read-to-clear FIFO register */
    {
        return fifo[fifo_reads++];
    }

    static inline uint16_t max_u16(uint16_t a, uint16_t b)
    {
        return a > b ? a : b;
    }

    int main(void)
    {
        uint16_t peak = MAX(fifo_pop(), 500u);      /* pops 700, then pops 300 and returns it */

        assert(peak == 300u && fifo_reads == 2u);   /* wrong value, and one sample lost */

        fifo_reads = 0u;
        peak = max_u16(fifo_pop(), 500u);
        assert(peak == 700u && fifo_reads == 1u);
        return 0;
    }
    ```

    Both asserts pass, so the macro really returns the wrong value. The comparison pops
    700, and the selected branch pops again. The function evaluates its argument once and
    has a type: passing an `int` gets `conversion from 'int' to 'uint16_t' may change
    value` under `-Wconversion`, where the macro would silently compare whatever types it
    was given. At `-O1` and above, the function costs the same as the macro.

??? note "Exercise 2: a statement macro inside if-else without braces"
    Two broken forms first. With braces only, the caller's `;` ends the `if`:

    <!-- c-check: expect-error -->

    ```c
    #include <stdbool.h>

    #define CLEAR_AND_RECORD(flag, counter) { (flag) = false; ++(counter); }

    void handle(bool error, bool *pending, unsigned int *cleared, unsigned int *ok)
    {
        if (error)
            CLEAR_AND_RECORD(*pending, *cleared);
        else
            ++*ok;
    }
    ```

    ```text
    ex2.c:9:5: error: 'else' without a previous 'if'
    ```

    Without braces it compiles when there is no `else`. Then the second statement runs
    unconditionally. GCC catches this with `-Wmultistatement-macros` (in `-Wall`):
    `macro expands to multiple statements ... some parts of macro expansion are not
    guarded by this 'if' clause`. The `do { } while (0)` form fixes both:

    ```c
    #include <assert.h>
    #include <stdbool.h>

    #define CLEAR_AND_RECORD(flag, counter) \
        do {                                 \
            (flag) = false;                  \
            ++(counter);                     \
        } while (0)

    static void handle(bool error, bool *pending, unsigned int *cleared, unsigned int *ok)
    {
        if (error)
            CLEAR_AND_RECORD(*pending, *cleared);
        else
            ++*ok;
    }

    int main(void)
    {
        bool pending = true;
        unsigned int cleared = 0u, ok = 0u;

        handle(false, &pending, &cleared, &ok);
        assert(pending && cleared == 0u && ok == 1u);   /* else branch only */
        handle(true, &pending, &cleared, &ok);
        assert(!pending && cleared == 1u && ok == 1u);  /* both statements, no else */
        return 0;
    }
    ```

    The test needs both branches: the first call shows that the `else` still binds to the
    `if`, and the second shows that both statements are guarded.

??? note "Exercise 3: a diagnostic that names the board revision"
    <!-- c-check: skip -- needs -DBOARD_REV=<n> on the command line; without it, the #error fires by design -->

    ```c
    #include <stdio.h>

    #ifndef BOARD_REV
    #error "BOARD_REV is not set (build with -DBOARD_REV=<n>)"
    #endif

    #define STRINGIFY_IMPL(value) #value
    #define STRINGIFY(value) STRINGIFY_IMPL(value)

    #pragma message("building for board revision " STRINGIFY(BOARD_REV))

    static const char banner[] = "board revision " STRINGIFY(BOARD_REV);
    static const char wrong[] = "board revision " STRINGIFY_IMPL(BOARD_REV);

    int main(void)
    {
        puts(banner);
        puts(wrong);
        return 0;
    }
    ```

    ```text
    $ gcc -std=c17 -Wall -Werror -DBOARD_REV=2 board.c && ./a.out
    board.c:10:9: note: '#pragma message: building for board revision 2'
    board revision 2
    board revision BOARD_REV
    $ gcc -std=c17 board.c
    board.c:4:2: error: #error "BOARD_REV is not set (build with -DBOARD_REV=<n>)"
    ```

    The note appears in the build log, and the banner is also in the binary, where
    `strings firmware.elf | grep 'board revision'` finds it on a returned unit. The `wrong`
    line shows why two levels are needed: `#` stringifies the argument as written, before
    expansion. `#pragma message` is supported by GCC and Clang, but it is not ISO C.

??? note "Exercise 4: two configuration headers, both branches compiled"
    One generated header per configuration, in its own directory:

    ```c
    /* project_config.h */
    /* configs/polling: generated, do not edit */
    #ifndef PROJECT_CONFIG_H
    #define PROJECT_CONFIG_H

    #define PROJECT_FEATURE_DMA 0

    #endif
    ```

    ```c
    /* project_config.h */
    /* configs/dma: generated, do not edit */
    #ifndef PROJECT_CONFIG_H
    #define PROJECT_CONFIG_H

    #define PROJECT_FEATURE_DMA 1

    #endif
    ```

    A source file whose polling branch went stale in a rename:

    ```c
    /* uart_tx.c */
    #include "project_config.h"

    #include <stddef.h>
    #include <stdint.h>

    #ifndef PROJECT_FEATURE_DMA
    #error "project_config.h must define PROJECT_FEATURE_DMA as 0 or 1"
    #endif

    void dma_start(const uint8_t *data, size_t length);
    void uart_putc(uint8_t byte);            /* was uart_put() before a rename */

    void uart_send(const uint8_t *data, size_t length)
    {
    #if PROJECT_FEATURE_DMA
        dma_start(data, length);
    #else
        for (size_t i = 0; i < length; i++) {
            uart_put(data[i]);               /* the rename missed this branch */
        }
    #endif
    }
    ```

    Build every configuration in CI, not only the one the team uses:

    ```text
    $ for config in configs/dma configs/polling; do
    >     gcc -std=c17 -Wall -Wextra -Wundef -Werror -I"$config" -c uart_tx.c -o /dev/null
    > done
    uart_tx.c:20:9: error: implicit declaration of function 'uart_put'; did you mean 'uart_putc'? [-Werror=implicit-function-declaration]
    ```

    The DMA build is clean, and so is this page's snippet checker, which compiles the file
    with the DMA header. The bug exists only in the configuration nobody built.

??? note "Exercise 5: token-pasted register accessors"
    ```c
    #include <assert.h>
    #include <stdint.h>

    /* Base of the UART block. A pointer, not a constant, so a host test can redirect it. */
    static volatile uint32_t *uart_base;

    /* Defines uart_<name>_read() and uart_<name>_write() for the register at byte offset. */
    #define UART_REGISTER(name, offset)                                     \
        static inline uint32_t uart_##name##_read(void)                     \
        {                                                                   \
            return uart_base[(offset) / 4u];                                \
        }                                                                   \
        static inline void uart_##name##_write(uint32_t value)              \
        {                                                                   \
            uart_base[(offset) / 4u] = value;                               \
        }

    /* The one list of registers: grep for "UART_REGISTER(cr1" to find uart_cr1_read. */
    UART_REGISTER(cr1, 0x00u)
    UART_REGISTER(cr2, 0x04u)
    UART_REGISTER(sr,  0x08u)
    UART_REGISTER(dr,  0x0Cu)

    int main(void)
    {
        static volatile uint32_t fake[4];

        uart_base = fake;
        uart_cr1_write(0x2000u);
        uart_dr_write('A');
        assert(fake[0] == 0x2000u && fake[3] == 'A');
        assert(uart_cr1_read() == 0x2000u && uart_sr_read() == 0u);
        return 0;
    }
    ```

    The evaluation:

    - **Gained:** eight typed functions from four lines, one offset per register, and
      access through `volatile uint32_t`, so each call is one 32-bit access.
    - **Lost:** `grep uart_cr1_read` finds only call sites, never a definition. Many
      editors' "go to definition" also fails. A typo such as `uart_crl_write` gives
      `implicit declaration of function 'uart_crl_write'; did you mean 'uart_cr2_write'?`,
      which points at the caller but not at the list.
    - **Wrong by construction:** the macro gives every register both accessors. Reading
      `dr` pops the receive FIFO, and on many parts writing `sr` clears flags. The
      generated API hides those differences, which is the broken abstraction described
      in [Architecture Patterns](architecture-patterns.md#driver-and-hardware-abstraction).

    Verdict: maintainable for a small block if the register list stays in one place and
    the naming rule is written next to it. For a real peripheral, generate the header from
    the vendor's SVD file, so you can open and read the output. Write the side-effecting
    registers (`dr`, `sr`) by hand.

??? note "Exercise 6: host and target preprocessed output"
    Compare three things, in this order:

    ```sh
    # 1. predefined and configuration macros
    gcc -std=c17 -E -dM -x c /dev/null | sort > host.macros
    arm-none-eabi-gcc -std=c17 -mcpu=cortex-m4 -E -dM -x c /dev/null | sort > target.macros
    diff host.macros target.macros

    # 2. the code that survives conditional compilation
    gcc -std=c17 -E -P -Iconfigs/host timebase.c > host.i
    arm-none-eabi-gcc -std=c17 -mcpu=cortex-m4 -E -P -Iconfigs/board timebase.c > target.i
    diff host.i target.i

    # 3. which headers were read (glibc versus newlib, different config headers)
    gcc -std=c17 -H -fsyntax-only -Iconfigs/host timebase.c 2>&1 | grep -v '^Multiple'
    ```

    There is no Arm compiler on the machine used for this page. As a measured stand-in, the
    host build was compared with a 32-bit freestanding build (`gcc -m32 -ffreestanding`).
    Step 1 then shows the lines that break code:

    ```text
    < #define __LP64__ 1
    < #define __SIZEOF_LONG__ 8
    > #define __SIZEOF_LONG__ 4
    < #define __SIZEOF_POINTER__ 8
    > #define __SIZEOF_POINTER__ 4
    < #define __SIZE_MAX__ 0xffffffffffffffffUL
    > #define __SIZE_MAX__ 0xffffffffU
    < #define __STDC_HOSTED__ 1
    > #define __STDC_HOSTED__ 0
    < #define __x86_64__ 1
    > #define __i386__ 1
    ```

    A `cortex-m4` build differs in the same rows. It also defines `__ARM_ARCH` and
    `__CHAR_UNSIGNED__` (plain `char` is unsigned under the Arm ABI) and no `__linux__`.
    That comes from the ABI, not from a run here. In step 2, look for
    branches that test these macros: every `#if defined(__linux__)` or
    `#if __SIZEOF_LONG__ == 8` marks code that the host tests never see on the target.
    In step 3, check that the two builds used the configuration header you meant them to use.

## Common Mistakes

- Omitting parentheses around macro parameters.
- Evaluating macro arguments multiple times.
- Defining macros with names that collide with identifiers or library names.
- Using a multi-statement macro without a do-while wrapper.
- Assuming inactive conditional branches are tested.
- Relying on compiler-specific variadic macro comma swallowing without documenting it.
- Hiding type requirements and side effects in a macro.
- Using macros where enums, const objects, inline functions, or build-system generation are clearer.
- Debugging the original source without inspecting expanded output.

## Debugging Checklist

1. Confirm all command-line defines and generated headers.
2. Generate preprocessed output and inspect the actual expansion.
3. Test each conditional branch in CI.
4. Check macro arguments for side effects and precedence.
5. Search for collisions with reserved or project identifiers.
6. Compile with warnings for macro redefinition and missing declarations.
7. Keep generated configuration artifacts with the build record.
8. Replace complex macros with typed code during diagnosis.

## Related Topics

- [Modular Design And APIs overview](./index.md)
- [Translation Units And Headers](./translation-units-and-headers.md)
- [APIs And Opaque Types](./api-and-opaque-types.md)
- [Compilation, Linking, And ABI](../compilation-linking-and-abi/index.md)
- [Correctness, Quality, And Security](../correctness-quality-and-security/index.md)
- [C Programming](../index.md)

## References

- [ISO/IEC 9899 standards and drafts](https://open-std.org/jtc1/sc22/wg14/www/standards.html)
- [C11 public draft N1570](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf)
- [GCC preprocessor options](https://gcc.gnu.org/onlinedocs/gcc/Preprocessor-Options.html)
- [The GNU C Preprocessor manual](https://gcc.gnu.org/onlinedocs/cpp/)
