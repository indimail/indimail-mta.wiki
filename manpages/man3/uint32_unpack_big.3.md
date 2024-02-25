# NAME

uint32_unpack_big - read an unsigned big-endian 32-bit integer

# SYNTAX

**\#include \<uint32.h\>**

uint32 *u*;

void **uint32_unpack_big**(const char *s*\[4\],uint32 \**u*);

# DESCRIPTION

uint32 is a 32-bit unsigned integer type, normally either unsigned int
or unsigned long.

uint32_unpack_big portably reads a uint32 as stored on a big-endian
architecture (i.e. in network byte order) from *s* and writes it into
*u* in the native byte order.

# SEE ALSO
[uint32_pack_big(3)](https://github.com/indimail/indimail-mta/wiki/uint32_pack_big.3),
[uint32_unpack(3)](https://github.com/indimail/indimail-mta/wiki/uint32_unpack.3),
