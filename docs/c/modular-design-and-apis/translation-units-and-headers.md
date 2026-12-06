---
status: draft
reviewed: false
domain: c
difficulty: intermediate
last_reviewed: null
---

# Translation Units And Headers

A translation unit is the source presented to the compiler after preprocessing. A header is a mechanism for sharing declarations and compile-time definitions; it is not a separately linked module. Good header discipline keeps declarations consistent, dependencies visible, and rebuilds manageable.

## Learning Objectives

- Explain the relationship between source files, headers, translation units, and object files.
- Distinguish declarations, definitions, tentative definitions, and inline definitions.
- Write self-sufficient headers with include guards.
- Control external and internal linkage.
- Prevent dependency cycles and accidental public coupling.
- Inspect preprocessed output and include dependencies.

## Translation Unit Model

Each source file is compiled after its included headers and conditional compilation have been processed:

~~~sh
cc -std=c17 -E driver.c > driver.i
cc -std=c17 -c driver.c -o driver.o
~~~

The compiler checks driver.c and the declarations visible in its translation unit. The linker later combines driver.o with other object files and libraries. A header included in five source files contributes declarations to five translation units; it does not create five copies of a function definition by itself.

A build can therefore fail in several distinct places:

| Stage | Typical failure |
| --- | --- |
| Preprocessing | Missing header, macro branch, include path |
| Compilation | Syntax, type, constraint, or warning failure |
| Assembly | Unsupported instruction or assembler syntax |
| Linking | Missing symbol, duplicate definition, ABI mismatch |
| Startup/runtime | Wrong section initialization or platform contract |

Diagnose the stage before changing source.

## Declarations And Definitions

A declaration describes an entity:

~~~c
/* sensor.h */
#ifndef SENSOR_H
#define SENSOR_H

#include <stdint.h>

uint16_t sensor_read(void);

#endif
~~~

A definition supplies storage or a body:

~~~c
/* sensor.c */
#include "sensor.h"

uint16_t sensor_read(void)
{
    return 0u;
}
~~~

An external object needs one definition and any number of compatible declarations:

~~~c
/* status.h */
#ifndef STATUS_H
#define STATUS_H

#include <stdint.h>

extern uint32_t system_status;

#endif
~~~

~~~c
/* status.c */
#include "status.h"

uint32_t system_status;
~~~

Do not put a non-static object definition in a public header. Each translation unit that includes it may define a separate symbol or create a multiple-definition failure, depending on compiler mode and linker behavior.

## Include Guards

A guard prevents repeated inclusion within one translation unit:

~~~c
#ifndef SENSOR_H
#define SENSOR_H

/* declarations */

#endif
~~~

The guard macro should be unique to the project and path. A project-wide prefix reduces collisions with vendor and system headers.

Pragma once is supported by common compilers but is not an ISO C directive. Use it only when the project’s toolchain policy accepts it. Include guards remain useful for portable headers and generated code.

Include guards do not prevent two different headers from defining the same public name, and they do not solve dependency cycles.

## Self-Sufficient Headers

A header should compile when included first in an otherwise empty translation unit:

~~~c
/* sensor.h */
#ifndef SENSOR_H
#define SENSOR_H

#include <stddef.h>
#include <stdint.h>

struct sensor;

int sensor_read(struct sensor *sensor,
                uint8_t *destination,
                size_t destination_capacity);

#endif
~~~

Test this directly:

~~~c
#include "sensor.h"

int header_smoke_test(void)
{
    return 0;
}
~~~

Include the headers that provide the types used by the declarations. Do not rely on another header happening to be included first.

## Public And Private Headers

Public headers should contain only what callers need:

- stable public types;
- constants that are part of the contract;
- opaque declarations;
- function declarations;
- required standard or platform includes.

Private headers can share implementation details within a subsystem, but keep their inclusion graph narrow. A private header should not leak target registers into portable application code.

Use source-file static functions and objects for details needed by only one translation unit:

~~~c
#include <stddef.h>

struct config {
    unsigned int version;
};

static int validate_config(const struct config *config)
{
    return config != NULL && config->version != 0u;
}
~~~

## Dependency Direction

Header dependencies should form a deliberate graph:

- foundational types and small utility headers at the bottom;
- domain interfaces above them;
- platform adapters and applications above the interfaces.

Do not make a low-level driver include an application header to obtain a callback type. Move the callback type into the interface layer or use an opaque context.

Forward declarations break some cycles:

~~~c
struct logger;

void driver_set_logger(struct logger *logger);
~~~

A forward declaration is sufficient for a pointer, but not for an embedded object, sizeof, member access, or by-value parameter.

## Inline And Static Definitions

A static inline function in a header gives each translation unit its own internal definition:

~~~c
#ifndef LIMITS_H
#define LIMITS_H

static inline unsigned min_unsigned(unsigned left, unsigned right)
{
    return left < right ? left : right;
}

#endif
~~~

This avoids external duplicate symbols. The function still has a language and compiler linkage contract; do not use inline to hide a large dependency or a function whose address/linkage must be shared.

Macros, typedefs, enum constants, and static inline functions in headers all affect compile time and namespace usage. Keep the public surface intentional.

## Configuration Headers

A generated configuration header should expose validated choices:

~~~c
#ifndef PROJECT_CONFIG_H
#define PROJECT_CONFIG_H

#define PROJECT_BOARD_REV 2
#define PROJECT_FEATURE_DMA 1
#define PROJECT_MAX_CHANNELS 4u

#if PROJECT_MAX_CHANNELS == 0u
#error "PROJECT_MAX_CHANNELS must be nonzero"
#endif

#endif
~~~

Keep generated configuration separate from hand-written public headers. Record the compiler flags, include directories, feature definitions, and board identity used to generate it.

Do not silently provide a default for a safety-critical or hardware-specific choice. Fail at compile time when no safe default exists.

## Include Order

A useful convention is:

1. the source file’s own header;
2. project headers;
3. platform headers;
4. standard library headers.

The exact policy may differ, but including the own header first catches missing self-sufficiency and declaration mismatches:

<!-- c-check: skip -- include-order illustration; board_gpio.h is a hypothetical board header -->

~~~c
#include "sensor.h"

#include "board_gpio.h"

#include <stddef.h>
#include <stdint.h>
~~~

Use tooling to enforce order and identify unused or transitive includes. Removing an include should not break a header that failed to include its own dependency.

## Exercises

1. Create a two-file module with a public header, private helper, external object, and unit test.
2. Compile every public header as the first include in a smoke-test translation unit.
3. Put a global definition in a header, observe the linker result, then correct it with extern.
4. Draw the include graph of a subsystem and identify cycles and unnecessary dependencies.
5. Generate a configuration header for two boards and make unsupported combinations fail at compile time.
6. Compare preprocessed output before and after removing a transitive include.

### Model Answers

Try each exercise before opening its answer. Where an exercise asks you to build
something, the answer shows one good solution, not the only one.

??? note "Exercise 1: a two-file module with a unit test"
    ```c
    /* avg_filter.h */
    #ifndef AVG_FILTER_H
    #define AVG_FILTER_H

    #include <stdint.h>

    #define AVG_FILTER_WINDOW 4u

    /* Complete so callers can allocate it; the members are private by convention. */
    struct avg_filter {
        uint16_t samples[AVG_FILTER_WINDOW];
        uint32_t sum;
        uint8_t next;
        uint8_t count;
    };

    /* Samples rejected as outside the 12-bit ADC range, by all filters. Read-only for callers. */
    extern uint32_t avg_filter_rejected;

    void avg_filter_init(struct avg_filter *filter);
    uint16_t avg_filter_add(struct avg_filter *filter, uint16_t sample);

    #endif
    ```

    ```c
    /* avg_filter.c */
    #include "avg_filter.h"         /* own header first */

    #include <string.h>

    uint32_t avg_filter_rejected;   /* the one definition */

    static int sample_is_valid(uint16_t sample)     /* private helper: internal linkage */
    {
        return sample <= 4095u;
    }

    void avg_filter_init(struct avg_filter *filter)
    {
        memset(filter, 0, sizeof *filter);
    }

    uint16_t avg_filter_add(struct avg_filter *filter, uint16_t sample)
    {
        if (!sample_is_valid(sample)) {
            avg_filter_rejected++;
        } else {
            if (filter->count == AVG_FILTER_WINDOW) {
                filter->sum -= filter->samples[filter->next];
            } else {
                filter->count++;
            }
            filter->samples[filter->next] = sample;
            filter->sum += sample;
            filter->next = (uint8_t)((filter->next + 1u) % AVG_FILTER_WINDOW);
        }
        return filter->count == 0u ? 0u : (uint16_t)(filter->sum / filter->count);
    }
    ```

    ```c
    /* avg_filter_test.c */
    #include "avg_filter.h"

    #include <assert.h>

    int main(void)
    {
        struct avg_filter filter;

        avg_filter_init(&filter);
        assert(avg_filter_add(&filter, 100u) == 100u);          /* partial window */
        assert(avg_filter_add(&filter, 200u) == 150u);
        assert(avg_filter_add(&filter, 5000u) == 150u);         /* rejected, average unchanged */
        assert(avg_filter_rejected == 1u);
        avg_filter_add(&filter, 300u);
        avg_filter_add(&filter, 400u);
        assert(avg_filter_add(&filter, 500u) == 350u);          /* window slid: 200..500 */
        return 0;
    }
    ```

    ```text
    $ gcc -std=c17 -Wall -Wextra -Werror -fsanitize=address,undefined avg_filter.c avg_filter_test.c && ./a.out
    $ nm avg_filter.o
    0000000000000045 T avg_filter_add
    000000000000001c T avg_filter_init
    0000000000000000 B avg_filter_rejected
                     U memset
    0000000000000000 t sample_is_valid
    ```

    `nm` confirms the boundary: the API and the object are `T`/`B` (external), and the
    helper is `t` (internal), so no other file can call it or collide with its name. The
    structure is complete in the header because callers allocate it. When they should not
    see the members, use an opaque type, as in
    [APIs And Opaque Types](api-and-opaque-types.md#model-answers).

??? note "Exercise 2: a smoke test for every public header"
    ```sh
    #!/bin/sh
    # Each public header must compile alone, and twice (include guard).
    status=0
    for header in include/*.h; do
        name=${header#include/}
        if ! printf '#include "%s"\n#include "%s"\n' "$name" "$name" |
            cc -std=c17 -Wall -Wextra -Werror -Iinclude -fsyntax-only -x c -; then
            printf 'FAIL: %s\n' "$header"
            status=1
        fi
    done
    exit $status
    ```

    Two typical failures it finds (GCC 13, notes trimmed):

    ```text
    include/noguard.h:1:8: error: redefinition of 'struct point'
    FAIL: include/noguard.h
    include/ring.h:8:55: error: unknown type name 'size_t'
    include/ring.h:5:1: note: 'size_t' is defined in header '<stddef.h>'; did you forget to '#include <stddef.h>'?
    FAIL: include/ring.h
    ```

    `ring.h` compiled in the project only because every user happened to include
    `<stddef.h>` first. Generating one `.c` file per header instead of piping works the same
    and lets the build system cache the results. `-Werror` matters here: an include cycle
    shows up as a warning, not an error (see exercise 4).

??? note "Exercise 3: a global definition in a header"
    `config.h` contains `unsigned int retry_limit = 3;` and is included by `config.c`
    and `main.c`:

    ```text
    $ gcc -std=c17 -c config.c main.c && gcc config.o main.o
    /usr/bin/ld: main.o:(.data+0x0): multiple definition of `retry_limit'; config.o:(.data+0x0): first defined here
    collect2: error: ld returned 1 exit status
    $ nm config.o main.o | grep retry
    0000000000000000 D retry_limit
    0000000000000000 D retry_limit
    ```

    Removing the initializer (`unsigned int retry_limit;`) gives the same error from
    `.bss`, because GCC 10 and later default to `-fno-common`. With `-fcommon` it links
    silently and merges the two, which is how such a bug survives on older toolchains
    ([case study 14](../failure-case-studies/14-common-symbol-merge.md)). The fix:

    ```c
    /* retry_config.h */
    #ifndef RETRY_CONFIG_H
    #define RETRY_CONFIG_H

    extern unsigned int retry_limit;    /* declaration: any number of files */

    #endif
    ```

    ```c
    /* retry_config.c */
    #include "retry_config.h"

    unsigned int retry_limit = 3;       /* definition: exactly one file */
    ```

    The include guard does not help, because it works inside one translation unit, and
    each `.c` file is a separate one.

??? note "Exercise 4: an include graph with a cycle"
    A small subsystem: `logger.h` includes `sensor.h` for `struct sensor_reading`, and
    `sensor.h` includes `logger.h` and `board.h`. `gcc -H` prints the tree (system headers
    filtered out):

    ```text
    $ printf '#include "sensor.h"\n' > smoke.c
    $ gcc -std=c17 -Wall -H -fsyntax-only smoke.c 2>&1 | grep -v /usr/
    . sensor.h
    .. board.h
    .. logger.h
    ... sensor.h
    logger.h:4:34: warning: 'struct sensor_reading' declared inside parameter list will not be visible outside of this definition or declaration
    ```

    `app.c` includes `logger.h` first and compiles cleanly, so the cycle stays hidden until
    some file includes `sensor.h` first. The guard then makes the inner `sensor.h` empty,
    and `logger.h` sees the structure before its definition. `gcc -MM app.c` gives the
    same edges in Makefile form, which is easy to turn into a graph:

    ```mermaid
    flowchart LR
        app.c --> logger.h
        logger.h -- "struct sensor_reading" --> sensor.h
        sensor.h -- "cycle: nothing used" --> logger.h
        sensor.h -- "only the .c needs it" --> board.h
    ```

    The fixes:

    - `logger.h` needs only a pointer, so `struct sensor_reading;` replaces the include;
    - `sensor.h` uses nothing from `logger.h`; drop the include;
    - `board.h` (register addresses, `BOARD_ADC_CHANNELS`) is needed only by `sensor.c`;
      including it in the public header leaked the board into every caller.

    After the change, the graph is a tree with `stdint.h` at the bottom.

??? note "Exercise 5: a generated configuration header for two boards"
    The generator turns a board name into validated values. It also fails on an unknown
    board, before the compiler runs:

    ```sh
    #!/bin/sh
    # usage: gen-config.sh BOARD FEATURE_CAN > project_config.h
    set -eu
    case $1 in
    rev_a) rev=1 has_can=0 channels=4 ;;
    rev_b) rev=2 has_can=1 channels=8 ;;
    *) printf 'gen-config.sh: unknown board %s\n' "$1" >&2; exit 1 ;;
    esac
    cat <<EOF
    /* Generated by gen-config.sh $1 $2. Do not edit. */
    #ifndef PROJECT_CONFIG_H
    #define PROJECT_CONFIG_H

    #define PROJECT_BOARD_REV $rev
    #define PROJECT_HAS_CAN $has_can
    #define PROJECT_MAX_CHANNELS ${channels}u
    #define PROJECT_FEATURE_CAN $2

    #include "config_check.h"

    #endif
    EOF
    ```

    The rules live in a hand-written header, so a hand-edited or stale generated header
    is checked too:

    <!-- c-check: skip -- included only from the generated project_config.h; alone it fails by design -->

    ```c
    /* config_check.h */
    #ifndef CONFIG_CHECK_H
    #define CONFIG_CHECK_H

    #if PROJECT_BOARD_REV != 1 && PROJECT_BOARD_REV != 2
    #error "Unsupported PROJECT_BOARD_REV"
    #endif

    #if PROJECT_MAX_CHANNELS == 0u || PROJECT_MAX_CHANNELS > 8u
    #error "PROJECT_MAX_CHANNELS must be 1..8"
    #endif

    #if PROJECT_FEATURE_CAN && !PROJECT_HAS_CAN
    #error "CAN feature selected, but this board has no CAN transceiver"
    #endif

    #endif
    ```

    ```text
    $ sh gen-config.sh rev_a 1 > project_config.h && gcc -std=c17 -Wundef -Werror -c main.c
    config_check.h:14:2: error: #error "CAN feature selected, but this board has no CAN transceiver"
    ```

    `rev_a 0` and `rev_b 1` compile. Build with `-Wundef`: in `#if`, an undefined name
    (for example the typo `PROJECT_FEATURE_CNA`) silently evaluates to 0, and `-Wundef`
    turns that into a diagnostic.

??? note "Exercise 6: removing a transitive include"
    `uart.h` included `<stdio.h>` although none of its declarations need it, and
    `main.c` called `printf` without including `<stdio.h>` itself. Preprocess before and
    after deleting the include from `uart.h`:

    ```text
    $ gcc -std=c17 -E main.c > before.i     # with the include
    $ gcc -std=c17 -E main.c > after.i      # without it
    $ wc -l before.i after.i
      644 before.i
      274 after.i
    $ gcc -std=c17 -Wall -c main.c
    main.c:8:9: warning: implicit declaration of function 'printf' [-Wimplicit-function-declaration]
    main.c:2:1: note: include '<stdio.h>' or provide a declaration of 'printf'
    ```

    The diff shows eleven headers gone (`stdio.h`, `stdarg.h`, `FILE.h`, ...) and with them
    every `printf` declaration that `main.c` had been using without asking for it. GCC 13
    only warns. GCC 14 makes implicit declarations an error. Older or more lenient modes
    may assume the call returns `int`, which is wrong for any other return type. Either
    way, the fix belongs in `main.c` (`#include <stdio.h>`), not back in `uart.h`. A smaller
    `uart.h` is also cheaper to compile for every file that includes it.

## Common Mistakes

- Treating a header as a compiled module.
- Defining global storage or non-inline external functions in headers.
- Relying on transitive includes.
- Omitting include guards.
- Using a forward declaration where a complete type is required.
- Letting application headers leak into drivers.
- Hiding configuration in undocumented command-line defines.
- Including a large platform header in a portable interface.
- Including the own header last instead of first.
- Assuming pragma once is portable ISO C.

## Debugging Checklist

1. Determine whether the failure is preprocessing, compilation, assembly, linking, or startup.
2. Generate preprocessed output and inspect the declarations actually seen.
3. Compile each public header in isolation.
4. Search for definitions in headers and duplicate external symbols.
5. Inspect include paths and generated configuration headers.
6. Draw dependency direction for any include cycle.
7. Verify the source file includes its own public header first.
8. Compare compiler and linker command lines across host and target builds.

## Related Topics

- [Modular Design And APIs overview](./index.md)
- [Preprocessor And Macros](./preprocessor-and-macros.md)
- [APIs And Opaque Types](./api-and-opaque-types.md)
- [Compilation, Linking, And ABI](../compilation-linking-and-abi/index.md)
- [Language Fundamentals](../language-fundamentals/index.md)
- [C Programming](../index.md)

## References

- [ISO/IEC 9899 standards and drafts](https://open-std.org/jtc1/sc22/wg14/www/standards.html)
- [C11 public draft N1570](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf)
- [GCC preprocessor options](https://gcc.gnu.org/onlinedocs/gcc/Preprocessor-Options.html)
- [GCC header dependency generation](https://gcc.gnu.org/onlinedocs/gcc/Preprocessor-Options.html)
