# NAME

subscanf, vsubscanf - formatted input from a substdio buffer

# SYNTAX

**\#include \<stdarg.h\>**  
**\#include substdio.h**

**int subscanf(substdio \**s***,** const char \**fmt***,** ...);**  
**int vsubscanf(substdio \**s***,** const char \**fmt***,** va_list
*ap***);****

# DESCRIPTION

**subscanf** reads input from the **substdio** buffer *s*, interprets it
according to the format string *fmt*, and stores the converted values
through the pointer arguments that follow *fmt*. It is modeled on
**scanf**(3) but does not use the standard I/O library. All bytes are
obtained with **substdio_get**(3), so the underlying file descriptor is
read through the **op** function of *s*, in blocks of the size of the
buffer.

**vsubscanf** is the same as **subscanf** except that the arguments are
taken from the **va_list** *ap*. **vsubscanf** does not call **va_end**;
the caller must do so.

**subscanf** never reads more than one byte beyond the input it
consumes, and it gives that byte back to *s* with **substdio_SEEK**(s,
-1). After **subscanf** returns, the next **substdio_get** (or the next
**subscanf**) sees the first byte that was not consumed. This holds for
pipes and sockets as well as for files.

# FORMAT STRING

The format string is a sequence of directives, processed left to right.

*white space*  
Any run of white space in the format matches zero or more white-space
bytes in the input.

*ordinary byte*  
Any byte other than white space or **%** must match the next input byte
exactly.

**%**  
Introduces a conversion specification of the form

> **%** \[**\***\] \[*width*\] \[*modifier*\] *conversion*

> The optional **\*** suppresses assignment: the input is consumed and
> converted, but nothing is stored, no pointer argument is used, and the
> conversion is not counted in the return value. The optional decimal
> *width* is the maximum number of bytes the conversion will consume.

## Length modifiers

**hh**  
the argument is a pointer to **char** (integer conversions).

**h**  
**short**.

**l**  
**long** for integer conversions, **double** for floating-point
conversions.

**ll**  
**long long**.

**j**  
**intmax_t** or **uintmax_t**.

**z**  
**size_t**.

**t**  
**ptrdiff_t**.

**L**  
**long double** for floating-point conversions. It has no effect on
integer conversions.

## Conversions

Unless noted, a conversion first skips leading white space in the input.

**d**  
An optionally signed decimal integer.

**i**  
An optionally signed integer whose base is determined by its prefix:
**0x** or **0X** for hexadecimal, a leading **0** for octal, otherwise
decimal.

**u**  
An unsigned decimal integer. (A leading sign is accepted and the result
is negated modulo the type size, as with **strtoul**(3).)

**o**  
An unsigned octal integer.

**x**, **X**  
An unsigned hexadecimal integer, with or without a leading **0x**.

**p**  
A hexadecimal integer, stored through a **void \*\*** argument.

**f**, **e**, **g**, **E**, **G**  
A floating-point number: an optional sign, digits with an optional
decimal point, and an optional exponent. With no length modifier the
argument is a **float \***; with **l** it is a **double \***; with **L**
it is a **long double \***.

**s**  
A sequence of non-white-space bytes. The argument must point to an array
large enough for the bytes plus a terminating null byte, which is stored
automatically.

**c**  
Exactly *width* bytes (default 1), including white space. **c** does not
skip leading white space and does not append a null byte.

**\[***set***\]**  
A non-empty sequence of bytes taken from *set*, with a terminating null
byte stored. *set* extends to the closing **\]**. If it begins with
**^** the set is complemented. A **\]** immediately after the opening
**\[** or **\[^** is part of the set. A range *a***-***b* includes every
byte from *a* to *b*. This conversion does not skip leading white space.

**n**  
Stores, through an **int \*** (or the type selected by the length
modifier), the number of bytes consumed from the input by this call so
far. It consumes no input and is not counted in the return value.

**%%**  
Skips white space, then matches a literal **%**.

Any other conversion character causes a matching failure.

# RETURN VALUE

**subscanf** returns the number of input items successfully assigned,
which may be less than the number of conversions requested, or zero.
Suppressed conversions and **%n** are not counted.

It returns -1 if the input ended, or **substdio_get**(3) reported an
error, before the first conversion completed. If the input ends or an
error occurs after at least one conversion, the number of assignments so
far is returned.

Scanning stops at the first matching failure. The offending byte, if
any, is left in the buffer.

**subscanf** does not distinguish end of input from a read error. When
the cause matters, check *errno* (left as set by the **op** function) or
examine the buffer state after the call.

# INTEGER OVERFLOW

Integer conversions do not have undefined behavior on overflow. Values
that do not fit are clamped, in the manner of **strtoll**(3) and
**strtoull**(3), before being converted to the destination type.
Truncation to a narrower type (such as **short**) follows the usual C
conversion rules.

# EXAMPLE

    #include <unistd.h>
    #include "substdio.h"

    char inbuf[4096];
    substdio ssin = SUBSTDIO_FDBUF(read, 0, inbuf, sizeof inbuf);

    int main(void)
    {
      int a; char name[32]; double x; unsigned long long h;

      if (subscanf(&ssin, "%d %31s %lf %llx", &a, name, &x, &h) == 4) {
        /* use a, name, x, h */
      }
      return 0;
    }

# RESTRICTIONS

The buffer of *s* must be at least two bytes long. With a one-byte
buffer **substdio_get** may read directly into the caller's memory and
the lookahead byte cannot be returned.

Not supported: **%a**, **%A**, **%F**, hexadecimal floating-point
numbers, **inf** and **nan**, positional arguments (**%1\$d**), and the
**m** and **a** allocation modifiers.

Floating-point tokens longer than 511 bytes are truncated before
conversion.

A conversion into a **%s** or **\[***set***\]** argument without a
*width* does not bound the number of bytes stored. Always give a width
one smaller than the array.

# BUGS

Only one byte of pushback is available. If a conversion fails partway
through a token (for example **1e** followed by a non-digit, or **0x**
followed by a non-hexadecimal byte), the bytes of the partial token
before the offending byte are consumed and lost.

# SEE ALSO
[substdio(3)](https://github.com/indimail/indimail-mta/wiki/substdio.3),
substdio_get(3)
scanf(3)
strtod(3)
strtol(3)
