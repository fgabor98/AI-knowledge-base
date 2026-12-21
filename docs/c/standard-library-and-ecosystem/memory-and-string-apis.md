---
status: draft
reviewed: false
domain: c
difficulty: intermediate
last_reviewed: null
---

# Memory And String APIs

The functions in string.h operate on either raw bytes or null-terminated character sequences. Their contracts are precise and unforgiving: a correct function with an invalid length, lifetime, overlap relationship, or terminator can still produce undefined behavior.

## Learning Objectives

- Distinguish byte operations from string operations.
- Use memcpy, memmove, memset, and memcmp under their exact contracts.
- Apply strlen and string-copy functions only to valid strings.
- Design explicit capacity and truncation policies.
- Use library calls for representation copying without creating invalid typed access.
- Review library calls for overlap, bounds, and integer overflow.

## Byte Operations

Memory functions operate on arrays of unsigned-character-sized bytes:

~~~c
#include <stddef.h>
#include <stdint.h>
#include <string.h>

int copy_packet(uint8_t *destination, size_t capacity,
                const uint8_t *source, size_t length)
{
    if (destination == NULL || source == NULL || length > capacity) {
        return -1;
    }

    memcpy(destination, source, length);
    return 0;
}
~~~

The destination must contain at least length bytes, the source must contain at least length readable bytes, and the regions must not overlap. If overlap is possible, use memmove:

~~~c
#include <stddef.h>
#include <string.h>

void shift_right(unsigned char *buffer, size_t length)
{
    if (buffer != NULL && length > 1u) {
        memmove(buffer + 1u, buffer, length - 1u);
    }
}
~~~

The destination and source may overlap for memmove, but both must still be valid for the specified ranges.

## memset

memset writes the same unsigned-char value to every byte:

~~~c
#include <stddef.h>
#include <string.h>

void clear_bytes(void *memory, size_t length)
{
    if (memory != NULL) {
        memset(memory, 0, length);
    }
}
~~~

It does not set an array of int values to an arbitrary integer, and it is not a universal typed initializer. Zero bytes are useful for byte buffers; typed objects may have nonzero valid representations or semantic defaults.

Use a typed loop or initializer for values:

~~~c
#include <stddef.h>

void clear_ints(int *values, size_t count)
{
    if (values != NULL) {
        for (size_t i = 0u; i < count; ++i) {
            values[i] = 0;
        }
    }
}
~~~

## memcmp

memcmp compares object representations, not semantic values:

~~~c
#include <stddef.h>
#include <string.h>

int bytes_equal(const void *left, const void *right, size_t length)
{
    if (left == NULL || right == NULL) {
        return length == 0u && left == right;
    }
    return memcmp(left, right, length) == 0;
}
~~~

Do not use memcmp to compare structures with padding, pointers, floating values with multiple representations, or fields whose semantic equality differs from byte equality.

## Strings

A C string is a character array with a terminating null character:

~~~c
#include <stddef.h>
#include <string.h>

int copy_name(char *destination, size_t capacity, const char *source)
{
    size_t length;

    if (destination == NULL || source == NULL || capacity == 0u) {
        return -1;
    }

    length = strlen(source);
    if (length >= capacity) {
        destination[0] = '\0';
        return -2;
    }

    memcpy(destination, source, length + 1u);
    return 0;
}
~~~

strlen requires source to be a valid null-terminated string. It has no capacity parameter and cannot safely inspect untrusted or unterminated data. Validate or bound input before calling it.

For a bounded inspection, write or use a function whose contract reports termination:

~~~c
#include <stddef.h>

int bounded_length(const char *text, size_t capacity, size_t *length)
{
    if (text == NULL || length == NULL) {
        return -1;
    }

    for (size_t i = 0u; i < capacity; ++i) {
        if (text[i] == '\0') {
            *length = i;
            return 0;
        }
    }

    return -2;
}
~~~

## Formatted String Functions

snprintf writes at most capacity bytes including the terminator when capacity is nonzero:

~~~c
#include <stddef.h>
#include <stdio.h>

int format_status(char *buffer, size_t capacity, unsigned int value)
{
    int result = snprintf(buffer, capacity, "status=%u", value);
    if (result < 0) {
        return -1;
    }
    if ((size_t)result >= capacity) {
        return -2;
    }
    return 0;
}
~~~

The return value is the number of characters that would have been written excluding the terminator. A result greater than or equal to capacity indicates truncation. An encoding or implementation error may return a negative value.

Formatted output can pull in substantial code and may allocate or lock depending on libc. Use a bounded project formatter in constrained paths.

## Explicit Serialization

Do not serialize a structure by copying its size blindly:

~~~c
#include <stdint.h>

void encode_u16_be(uint8_t output[2], uint16_t value)
{
    output[0] = (uint8_t)(value >> 8);
    output[1] = (uint8_t)value;
}
~~~

Explicit encoding defines byte order and width. For a known same-implementation representation, memcpy can copy bytes, but it does not create a portable wire format.

## Annex K And Nonstandard “Safe” APIs

Some implementations provide bounds-checking interfaces such as the optional Annex K functions. Availability, behavior, and adoption vary widely. A function named safe does not replace a clear ownership, capacity, overlap, and error policy.

Project wrappers can be useful when they establish consistent truncation and diagnostics, but they should have a simple contract and tests.

## Embedded Considerations

On a target, check:

- whether the implementation uses optimized word copies and what alignment they require;
- whether copying a volatile object is permitted and what access semantics are required;
- whether buffers are in cacheable or DMA-visible memory;
- whether lengths can be attacker- or hardware-controlled;
- whether a string function can run in an interrupt or fault context;
- whether locale or floating formatting is pulled in;
- whether the operation is bounded enough for the deadline.

A standard function can be correct in ISO C and still be inappropriate for a register window, DMA buffer, or hard real-time path.

## Exercises

1. Write tests for memcpy with zero, one, full, and maximum lengths.
2. Demonstrate overlapping copy with memcpy and memmove; keep the invalid case only in a negative test.
3. Compare structures by members instead of memcmp.
4. Implement a truncation-reporting string copy that always terminates when capacity is nonzero.
5. Measure flash and stack cost for snprintf and a project-specific integer formatter.
6. Encode and decode a packet with explicit endianness and reject truncated input.

### Model Answers

Try each exercise before opening its answer. Where an exercise asks you to build
something, the answer shows one good solution, not the only one.

??? note "Exercise 1: memcpy boundary tests"
    Guard bytes around the destination show any write outside the requested range:

    ```c
    #include <assert.h>
    #include <stddef.h>
    #include <stdint.h>
    #include <string.h>

    #define CAPACITY 8u

    static int copy_packet(uint8_t *destination, size_t capacity,
                           const uint8_t *source, size_t length)
    {
        if (destination == NULL || source == NULL || length > capacity) {
            return -1;
        }
        memcpy(destination, source, length);
        return 0;
    }

    int main(void)
    {
        static const uint8_t source[CAPACITY] = { 1, 2, 3, 4, 5, 6, 7, 8 };
        static const size_t lengths[] = { 0u, 1u, CAPACITY - 1u, CAPACITY };
        uint8_t area[CAPACITY + 2u];            /* guard, destination, guard */

        for (size_t i = 0u; i < sizeof lengths / sizeof lengths[0]; i++) {
            size_t n = lengths[i];

            memset(area, 0xEE, sizeof area);
            assert(copy_packet(area + 1, CAPACITY, source, n) == 0);
            assert(memcmp(area + 1, source, n) == 0);
            assert(area[0] == 0xEE && area[n + 1u] == 0xEE);
        }
        assert(copy_packet(area + 1, CAPACITY, source, CAPACITY + 1u) == -1);
        assert(copy_packet(area + 1, CAPACITY, source, SIZE_MAX) == -1);
        return 0;
    }
    ```

    Length 0 is valid for `memcpy`, but in C17 the pointers must be valid even then. That is
    why the null check comes first.

??? note "Exercise 2: overlapping copy"
    ```c
    #include <assert.h>
    #include <string.h>

    int main(int argc, char **argv)
    {
        char text[] = "abcdef";
        size_t length = 4u + (size_t)argc;      /* 5, unknown to the compiler */

        (void)argv;
    #ifdef NEGATIVE_TEST
        memcpy(text + 1, text, length);         /* undefined: the ranges overlap */
    #else
        memmove(text + 1, text, length);
        assert(strcmp(text, "aabcde") == 0);
    #endif
        return 0;
    }
    ```

    Built with `-DNEGATIVE_TEST -fsanitize=address`, the program stops:

    ```text
    ERROR: AddressSanitizer: memcpy-param-overlap
    ```

    The negative test must expect this report. Do not check the copied bytes instead: many
    `memcpy` implementations happen to give the right result for small sizes, which is how
    the bug survives until a libc or compiler update.

??? note "Exercise 3: comparing structures by members"
    ```c
    #include <assert.h>
    #include <stdbool.h>
    #include <stdint.h>
    #include <string.h>

    struct reading {
        uint8_t channel;                        /* followed by padding on most ABIs */
        uint32_t value;
    };

    static bool reading_equal(const struct reading *a, const struct reading *b)
    {
        return a->channel == b->channel && a->value == b->value;
    }

    int main(void)
    {
        struct reading a, b;

        memset(&a, 0x00, sizeof a);
        memset(&b, 0xFF, sizeof b);             /* different padding bytes */
        a.channel = b.channel = 1u;
        a.value = b.value = 100u;

        assert(reading_equal(&a, &b));
        /* memcmp(&a, &b, sizeof a) is normally nonzero here: it also compares the padding. */
        return 0;
    }
    ```

    Clearing the structures first with `memset` is not a reliable fix: a later member store
    may change the padding bytes.

??? note "Exercise 4: a string copy that reports truncation"
    ```c
    #include <assert.h>
    #include <stddef.h>
    #include <string.h>

    enum copy_result { COPY_OK, COPY_TRUNCATED, COPY_INVALID };

    enum copy_result copy_text(char *destination, size_t capacity, const char *source)
    {
        size_t i;

        if (destination == NULL || source == NULL || capacity == 0u) {
            return COPY_INVALID;
        }
        for (i = 0u; i < capacity - 1u && source[i] != '\0'; i++) {
            destination[i] = source[i];
        }
        destination[i] = '\0';
        return source[i] == '\0' ? COPY_OK : COPY_TRUNCATED;
    }

    int main(void)
    {
        char buffer[4];

        assert(copy_text(buffer, sizeof buffer, "abc") == COPY_OK);
        assert(copy_text(buffer, sizeof buffer, "abcd") == COPY_TRUNCATED);
        assert(strcmp(buffer, "abc") == 0);
        assert(copy_text(buffer, 1u, "") == COPY_OK && buffer[0] == '\0');
        assert(copy_text(buffer, 0u, "x") == COPY_INVALID);
        return 0;
    }
    ```

    It reads at most `capacity` source bytes, so unlike `strlen` or `strlcpy` it does not run
    through a long source. `strncpy` is not a substitute: it leaves the result unterminated
    on truncation. Truncating may split a multibyte UTF-8 character.

??? note "Exercise 5: snprintf versus an integer formatter"
    ```c
    #include <stddef.h>
    #include <stdint.h>

    /* Returns the length written, or 0 if it does not fit. */
    size_t format_u32(char *out, size_t capacity, uint32_t value)
    {
        char digits[10];                        /* UINT32_MAX has 10 digits */
        size_t n = 0u;

        do {
            digits[n++] = (char)('0' + value % 10u);
            value /= 10u;
        } while (value != 0u);
        if (n >= capacity) {
            return 0u;
        }
        for (size_t i = 0u; i < n; i++) {
            out[i] = digits[n - 1u - i];
        }
        out[n] = '\0';
        return n;
    }
    ```

    Host results (GCC 11, glibc 2.35, x86-64). Code size is from `nm -S` with `-Os`. Stack was
    measured by running each call in a thread whose stack was filled with a pattern:

    | Formatter | Code | Extra stack over an empty thread |
    | --- | --- | --- |
    | `format_u32` | 143 bytes | not measurable (under the thread's own 4.6 KB) |
    | `snprintf("%u")` | `vfprintf-internal.o` (23 KB) | about 2.0 KB |
    | `snprintf("%.2f")` | the same, plus `printf_fp.o` (13 KB) | about 2.7 KB |

    On the target use the same method: paint the task stack, run the call, and count the
    overwritten bytes. The absolute numbers depend on the libc, but 2 KB is already more than
    many RTOS task stacks have.

??? note "Exercise 6: a packet with explicit endianness"
    ```c
    #include <assert.h>
    #include <stddef.h>
    #include <stdint.h>

    /* Wire format, big-endian: id (2 bytes), value (4 bytes). */
    #define PACKET_SIZE 6u

    struct packet {
        uint16_t id;
        uint32_t value;
    };

    void packet_encode(uint8_t out[PACKET_SIZE], const struct packet *p)
    {
        out[0] = (uint8_t)(p->id >> 8);
        out[1] = (uint8_t)p->id;
        out[2] = (uint8_t)(p->value >> 24);
        out[3] = (uint8_t)(p->value >> 16);
        out[4] = (uint8_t)(p->value >> 8);
        out[5] = (uint8_t)p->value;
    }

    int packet_decode(struct packet *p, const uint8_t *in, size_t length)
    {
        if (length != PACKET_SIZE) {
            return -1;                          /* truncated or trailing data; *p unchanged */
        }
        p->id = (uint16_t)((unsigned int)in[0] << 8 | in[1]);
        p->value = (uint32_t)in[2] << 24 | (uint32_t)in[3] << 16
                 | (uint32_t)in[4] << 8 | in[5];
        return 0;
    }

    int main(void)
    {
        static const uint8_t wire[PACKET_SIZE] = { 0x12, 0x34, 0xDE, 0xAD, 0xBE, 0xEF };
        struct packet p = { 0u, 0u };
        uint8_t out[PACKET_SIZE];

        for (size_t n = 0u; n < PACKET_SIZE; n++) {
            assert(packet_decode(&p, wire, n) == -1 && p.id == 0u);
        }
        assert(packet_decode(&p, wire, PACKET_SIZE) == 0);
        assert(p.id == 0x1234u && p.value == 0xDEADBEEFu);
        packet_encode(out, &p);
        for (size_t i = 0u; i < PACKET_SIZE; i++) {
            assert(out[i] == wire[i]);
        }
        return 0;
    }
    ```

    The test compares with fixed bytes, not only with a round trip: an encoder and a decoder
    that both use the wrong byte order would pass a round trip. The `uint32_t` casts matter,
    because `in[2] << 24` in `int` overflows for values of 0x80 and above.

## Common Mistakes

- Passing an invalid length to memcpy, memmove, or memset.
- Using memcpy on overlapping regions.
- Calling strlen on binary or unterminated input.
- Forgetting that snprintf capacity includes the terminator.
- Treating a negative snprintf result as ordinary truncation.
- Using memcmp for semantic structure equality.
- Assuming memset creates typed zero values.
- Serializing structures with padding and endianness assumptions.
- Copying volatile or DMA storage without a platform ownership contract.
- Believing a bounds-named API is safe without reading its exact contract.

## Debugging Checklist

1. Record source, destination, length, capacity, and overlap status.
2. Validate termination before strlen or string comparisons.
3. Check snprintf return values for error and truncation.
4. Run AddressSanitizer and fuzz boundary lengths on host builds.
5. Inspect alignment, cache, DMA ownership, and volatile semantics on target.
6. Compare semantic fields rather than raw structures.
7. Add tests for zero capacity, empty strings, maximum lengths, and overflow.
8. Check linked-image and timing impact of general-purpose formatting.

## Related Topics

- [Standard Library And Ecosystem overview](./index.md)
- [Language Fundamentals](../language-fundamentals/arrays-strings-and-buffers.md)
- [Semantics And Memory](../semantics-and-memory/index.md)
- [I/O, Diagnostics, And Errors](./io-diagnostics-and-errors.md)
- [C Programming](../index.md)
- [Case study 07: snprintf() Accumulation](../failure-case-studies/07-snprintf-accumulation.md)

## References

- [ISO/IEC 9899 standards and drafts](https://open-std.org/jtc1/sc22/wg14/www/standards.html)
- [C11 public draft N1570](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf)
- [cppreference C string and byte functions](https://en.cppreference.com/w/c/string/byte)
- [CERT C array and string rules](https://wiki.sei.cmu.edu/confluence/display/c)
