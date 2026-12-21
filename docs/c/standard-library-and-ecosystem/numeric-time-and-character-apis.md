---
status: draft
reviewed: false
domain: c
difficulty: intermediate
last_reviewed: null
---

# Numeric, Time, And Character APIs

Numeric, time, and character APIs look portable because their names are familiar, but their cost and behavior depend on representation, locale, floating-point hardware, clock source, and libc configuration. Embedded code must choose the right domain before selecting a convenience function.

## Learning Objectives

- Use math, time, character, and conversion functions with correct contracts.
- Distinguish wall-clock time, calendar time, processor time, and monotonic ticks.
- Handle floating-point range, rounding, exceptions, and code size.
- Use ctype functions with valid argument values.
- Understand locale and multibyte behavior.
- Choose fixed-point or integer arithmetic when the target requires it.

## Integer Conversion APIs

strtol-family functions provide range and end-pointer reporting:

~~~c
#include <errno.h>
#include <limits.h>
#include <stdlib.h>

int parse_port(const char *text, unsigned short *port)
{
    char *end;
    long value;

    if (text == NULL || port == NULL) {
        return -1;
    }

    errno = 0;
    value = strtol(text, &end, 10);
    if (errno == ERANGE || end == text || *end != '\0'
        || value < 0 || value > USHRT_MAX) {
        return -2;
    }

    *port = (unsigned short)value;
    return 0;
}
~~~

The end pointer identifies unconsumed input. Check errno and the destination range. atoi-style functions do not provide the same error detail and are poor choices for untrusted input.

For fixed-format protocols, a dedicated bounded parser can be smaller and more deterministic than a general locale-aware conversion.

## math.h

math functions operate in floating-point domains:

~~~c
#include <math.h>

float safe_norm(float x, float y)
{
    return sqrtf(x * x + y * y);
}
~~~

Before using libm on a microcontroller, check:

- hardware floating-point support and ABI;
- software-runtime size and timing;
- precision and rounding requirements;
- behavior for NaN, infinity, signed zero, and subnormal values;
- whether errno or floating exceptions are used;
- worst-case latency and interrupt restrictions.

Use float-specific functions when the data is float to avoid unnecessary double promotion, but verify the compiler and library behavior.

## fenv And Floating Exceptions

fenv.h exposes floating environment controls on implementations that support them:

<!-- c-check: expect-warning -->

~~~c
#include <fenv.h>

#pragma STDC FENV_ACCESS ON

int check_rounding_mode(void)
{
    return fegetround();
}
~~~

The pragma and functions are implementation-sensitive, may inhibit optimization, and may not be supported or useful on small targets. Do not assume floating exceptions behave like integer traps or hardware faults.

For safety-critical numerical code, define range, saturation, rounding, and exceptional-value policy explicitly. A floating-point result of infinity or NaN should not silently enter a hardware control path.

## Fixed-Point Arithmetic

Fixed point can make range and cost explicit:

~~~c
#include <stdbool.h>
#include <stdint.h>

int32_t q15_multiply(int16_t left, int16_t right)
{
    int32_t product = (int32_t)left * right;
    return product >> 15;
}
~~~

Document scaling, signed range, rounding, saturation, and overflow behavior. The right shift policy for negative values and the chosen representation are part of the implementation contract; add tests around negative and maximum values.

Use wider intermediates and checked saturation when a signal can exceed its nominal range.

## time.h And Clock Domains

time.h contains calendar and processor-time interfaces, not a universal real-time monotonic clock. An embedded project may instead use a hardware counter or RTOS tick:

~~~c
#include <stdbool.h>
#include <stdint.h>

bool timeout_expired(uint32_t now, uint32_t start, uint32_t timeout)
{
    return (uint32_t)(now - start) >= timeout;
}
~~~

Define the clock’s frequency, width, wrap period, reset behavior, and whether it is monotonic. Do not compare wall-clock timestamps for deadlines when the clock can be adjusted.

Calendar time can require timezone and locale data. Processor time measures implementation-defined CPU usage and is not necessarily elapsed wall time.

## Clock Resolution And Conversion

Converting ticks to milliseconds can overflow or lose precision:

~~~c
#include <stdbool.h>
#include <stddef.h>
#include <stdint.h>

bool ticks_to_ms(uint32_t ticks, uint32_t frequency, uint32_t *milliseconds)
{
    if (milliseconds == NULL || frequency == 0u) {
        return false;
    }

    uint64_t scaled = (uint64_t)ticks * 1000u;
    if (scaled / frequency > UINT32_MAX) {
        return false;
    }

    *milliseconds = (uint32_t)(scaled / frequency);
    return true;
}
~~~

Check whether the target provides uint64_t efficiently. For long-running systems, define rounding and accumulated error rather than repeatedly truncating a conversion.

## Character Classification

ctype functions require either EOF or a value representable as unsigned char:

~~~c
#include <ctype.h>

int is_decimal_byte(unsigned char value)
{
    return isdigit(value) != 0;
}
~~~

Passing a negative signed char is undefined behavior on implementations where it is not EOF. Cast input bytes to unsigned char before classification:

~~~c
#include <ctype.h>

int is_space_byte(char value)
{
    return isspace((unsigned char)value) != 0;
}
~~~

Classification can depend on the active locale. Protocol parsers should often use explicit ASCII comparisons instead of locale-sensitive ctype behavior.

## Wide And Multibyte Characters

wchar.h and uchar.h support wide and multibyte character operations where implemented. The width and encoding of wchar_t are implementation-defined. UTF-8 byte sequences are not the same thing as a C string length in characters.

Choose an encoding at the interface boundary. For embedded protocols, an explicit byte encoding and bounded decoder are usually easier to audit than locale-dependent conversion.

## Locale

Locale affects character classification, case conversion, numeric parsing, and formatting:

~~~c
#include <locale.h>

void use_c_locale(void)
{
    setlocale(LC_ALL, "C");
}
~~~

setlocale changes process-wide state in many implementations and may not be appropriate in a concurrent or embedded environment. Do not let hidden locale state affect protocol parsing or persistent formats.

## Complex Arithmetic

complex.h can provide complex numeric types and operations, but it may add library footprint and compiler/runtime requirements:

~~~c
#include <complex.h>

double magnitude(double complex value)
{
    return cabs(value);
}
~~~

Use it when the mathematical model requires complex values and the target can support the cost. Otherwise represent real and imaginary components explicitly with documented scaling and overflow policy.

## Exercises

1. Parse bounded decimal input with strtol and test empty, trailing, negative, overflow, and maximum values.
2. Compare a monotonic tick deadline with a wall-clock deadline and explain which is appropriate for a timeout.
3. Implement saturating fixed-point multiplication and test both signs and extrema.
4. Measure math library size and timing for sqrtf, sinf, and a fixed-point alternative.
5. Test ctype calls with bytes above ASCII and negative signed-char values.
6. Define an encoding and locale policy for a command parser.
7. Test tick-to-time conversion for overflow, rounding, and counter wrap.

### Model Answers

Try each exercise before opening its answer. Where an exercise asks you to build
something, the answer shows one good solution, not the only one.

??? note "Exercise 1: bounded decimal input with strtol"
    ```c
    #include <assert.h>
    #include <errno.h>
    #include <stdint.h>
    #include <stdlib.h>

    /* Accepts only decimal digits: no whitespace, no sign, no trailing text. */
    static int parse_u16(const char *text, uint16_t *value)
    {
        char *end;
        long parsed;

        if (text == NULL || value == NULL || text[0] < '0' || text[0] > '9') {
            return -1;
        }
        errno = 0;
        parsed = strtol(text, &end, 10);
        if (*end != '\0' || errno == ERANGE || parsed > UINT16_MAX) {
            return -1;
        }
        *value = (uint16_t)parsed;
        return 0;
    }

    int main(void)
    {
        static const char *const bad[] = {
            "", " 1", "+1", "-1", "12x", "12 ", "0x10", "65536", "99999999999999999999"
        };
        uint16_t v = 7u;

        for (size_t i = 0u; i < sizeof bad / sizeof bad[0]; i++) {
            assert(parse_u16(bad[i], &v) == -1 && v == 7u);
        }
        assert(parse_u16("0", &v) == 0 && v == 0u);
        assert(parse_u16("65535", &v) == 0 && v == 65535u);
        return 0;
    }
    ```

    The first-character check is needed because `strtol` skips leading whitespace and accepts
    a sign. On overflow `strtol` returns `LONG_MAX`, which the range check rejects here
    anyway; when the destination is as wide as `long`, only `errno == ERANGE` shows it.

??? note "Exercise 2: monotonic tick versus wall clock for a timeout"
    Use the monotonic tick. A timeout asks "how much time has passed?", and only a clock that
    nobody adjusts can answer that.

    | Event during a 5 s timeout | Wall clock | Monotonic tick |
    | --- | --- | --- |
    | NTP sets the time 1 hour back | waits about 1 hour more | 5 s |
    | NTP sets the time 1 hour forward | expires at once | 5 s |
    | Counter wraps | not relevant | correct with `now - start >= timeout` in unsigned arithmetic |
    | Device sleeps | time continues | depends: the counter may stop |

    On Linux this means `CLOCK_MONOTONIC`, or `CLOCK_BOOTTIME` if sleep must count. Wall-clock
    time is right for "at 03:00 every day", certificates, and log timestamps.

??? note "Exercise 3: saturating Q15 multiplication"
    ```c
    #include <assert.h>
    #include <stdint.h>

    /* Q15 x Q15 -> Q15, rounded to nearest, saturated. */
    static int16_t q15_mul_sat(int16_t a, int16_t b)
    {
        int32_t product = (int32_t)a * b;                   /* Q30, always fits */
        int32_t result = (product + (1 << 14)) >> 15;       /* arithmetic shift on GCC/Clang */

        return result > INT16_MAX ? INT16_MAX : (int16_t)result;
    }

    int main(void)
    {
        assert(q15_mul_sat(16384, 16384) == 8192);              /*  0.5 *  0.5 =  0.25 */
        assert(q15_mul_sat(-16384, 16384) == -8192);
        assert(q15_mul_sat(INT16_MIN, INT16_MIN) == INT16_MAX); /* -1 * -1: saturates */
        assert(q15_mul_sat(INT16_MIN, INT16_MAX) == -INT16_MAX);
        assert(q15_mul_sat(INT16_MAX, INT16_MAX) == 32766);
        assert(q15_mul_sat(1, 1) == 0 && q15_mul_sat(-1, 1) == 0);
        return 0;
    }
    ```

    Only `-1.0 * -1.0` can exceed the range, because +1.0 does not exist in Q15; no lower
    bound check is needed. Right-shifting a negative value is implementation-defined, so the
    negative tests also check the compiler's behavior.

??? note "Exercise 4: cost of sqrtf, sinf, and fixed point"
    The fixed-point sine uses a 257-entry table (514 bytes) with linear interpolation:

    ```c
    #include <stdint.h>

    extern const int16_t sine_table[257];       /* 32767 * sin(2 * pi * i / 256) */

    int16_t q15_sin(uint16_t phase)             /* 65536 = one full turn */
    {
        unsigned int i = phase >> 8;
        int32_t fraction = phase & 0xFF;

        return (int16_t)(sine_table[i]
                         + (sine_table[i + 1u] - sine_table[i]) * fraction / 256);
    }
    ```

    Host results (GCC 11 `-O2`, glibc 2.35, Core i5-3570K; loop overhead subtracted):

    | Function | Time per call | Size | Maximum error |
    | --- | --- | --- | --- |
    | `sqrtf` | 1.7 ns | one instruction plus an `errno` path | correctly rounded |
    | `sinf` | 3.0 ns | adds about 2.2 KB to a static image | about 1 ulp |
    | `q15_sin` | 1.6 ns | small code, 514-byte table | 1.1e-4 |

    With a hardware FPU, fixed point gains little. On a core **without** an FPU, `sinf` runs in
    software and the order changes clearly. Measure there with the cycle counter
    (`DWT->CYCCNT` on Cortex-M3 and later) and record the worst case, not the average.

??? note "Exercise 5: ctype with bytes above ASCII"
    ```c
    #include <assert.h>
    #include <ctype.h>
    #include <stdio.h>

    int main(void)
    {
        signed char raw = -1;                   /* the byte 0xFF, read through signed char */

        assert(raw == EOF);                     /* data that looks like end of file (glibc) */
        assert((unsigned char)raw == 0xFFu);    /* the cast keeps them apart */

        for (int byte = 0x80; byte <= 0xFF; byte++) {
            assert(isalpha(byte) == 0);         /* valid argument; "C" locale, glibc */
            assert(isdigit(byte) == 0);
        }
        /* isalpha((signed char)0xE1) would pass -31: undefined behavior, so not tested. */
        return 0;
    }
    ```

    glibc's tables also accept indexes from -128, so the missing cast **seems** to work there.
    Other libraries read outside the table. A passing host test therefore proves nothing about
    the uncast call; use `-Wchar-subscripts` and code review to find it.

??? note "Exercise 6: encoding and locale policy for a command parser"
    - **Encoding:** commands are bytes 0x20 to 0x7E, ended by `\n`. Any other byte rejects the
      whole line. String arguments may contain UTF-8, passed through without interpretation.
    - **Locale:** none. The parser does not call `ctype.h`, `strtod`, or `setlocale`, so a
      locale set elsewhere cannot change it.
    - **Case:** command words are lowercase; there is no case folding.
    - **Numbers:** decimal integers only. The decimal separator of `strtod` depends on the
      locale: with `de_DE`, `1.5` parses as `1`.
    - **Limits:** 80 bytes per line; a longer line is discarded up to the next `\n`.

    ```c
    #include <stdbool.h>

    static bool is_command_byte(unsigned char c)
    {
        return c >= 0x20u && c <= 0x7Eu;
    }

    static bool is_ascii_digit(unsigned char c)
    {
        return c >= '0' && c <= '9';            /* C guarantees that digits are contiguous */
    }
    ```

??? note "Exercise 7: tick conversion, rounding, and wrap"
    ```c
    #include <assert.h>
    #include <stdbool.h>
    #include <stddef.h>
    #include <stdint.h>

    static bool ticks_to_ms(uint32_t ticks, uint32_t frequency, uint32_t *ms)
    {
        if (ms == NULL || frequency == 0u) {
            return false;
        }
        uint64_t scaled = (uint64_t)ticks * 1000u / frequency;
        if (scaled > UINT32_MAX) {
            return false;
        }
        *ms = (uint32_t)scaled;
        return true;
    }

    int main(void)
    {
        uint32_t ms;

        assert(ticks_to_ms(UINT32_MAX, 1000u, &ms) && ms == UINT32_MAX);
        assert(!ticks_to_ms(UINT32_MAX, 999u, &ms));        /* result too large */
        assert(!ticks_to_ms(1u, 0u, &ms));
        assert(ticks_to_ms(32767u, 32768u, &ms) && ms == 999u);     /* rounds down */

        /* Converting small steps loses time: 32768 one-tick steps are 1 s, not 0. */
        uint32_t sum = 0u;
        for (int i = 0; i < 32768; i++) {
            assert(ticks_to_ms(1u, 32768u, &ms));
            sum += ms;
        }
        assert(sum == 0u);

        /* Wrap: subtract in ticks first, then convert. */
        uint32_t start = UINT32_MAX - 499u, now = 500u;
        assert(ticks_to_ms(now - start, 1000u, &ms) && ms == 1000u);
        return 0;
    }
    ```

    The two rules: accumulate in ticks and convert only for display, and never subtract two
    **converted** values, because milliseconds do not wrap where the counter does.

## Common Mistakes

- Using atoi when range and syntax errors matter.
- Treating time_t as a fixed-width wire format.
- Using wall-clock time for monotonic deadlines.
- Ignoring floating-point ABI and software-runtime cost.
- Letting NaN or infinity reach control logic.
- Shifting fixed-point negative values without a documented policy.
- Passing signed char directly to ctype functions.
- Relying on locale for protocol behavior.
- Assuming wchar_t or multibyte encodings have a portable width.
- Converting time units without checking overflow and accumulated error.

## Debugging Checklist

1. Identify numeric range, scaling, rounding, and exceptional-value policy.
2. Check the clock source, monotonicity, frequency, width, and wrap.
3. Inspect compiler options and linked libm or conversion routines.
4. Test ctype inputs through unsigned-char conversion.
5. Record locale and encoding state.
6. Compare target timing and code size with the mathematical requirement.
7. Add boundary tests for parser, tick, and fixed-point conversions.
8. Inspect floating-point status and exception behavior where relevant.

## Related Topics

- [Standard Library And Ecosystem overview](./index.md)
- [Types, Values, And Objects](../language-fundamentals/types-values-and-objects.md)
- [Expressions And Operators](../language-fundamentals/expressions-and-operators.md)
- [Embedded libc Implementations](./embedded-libc.md)
- [Embedded C And Hardware](../embedded-c-and-hardware/index.md)
- [C Programming](../index.md)

## References

- [ISO/IEC 9899 standards and drafts](https://open-std.org/jtc1/sc22/wg14/www/standards.html)
- [C11 public draft N1570](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf)
- [cppreference C math library](https://en.cppreference.com/w/c/numeric/math)
- [POSIX time interfaces](https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/time.h.html)
- [CERT C character handling rules](https://wiki.sei.cmu.edu/confluence/display/c)
