# NAME

uint16_pack_big - write an unsigned big-endian 16-bit integer

# SYNTAX

**\#include \<uint16.h\>**

uint16 *u*;

void **uint16_pack_big**(char *s*\[2\],uint16 *u*);

# DESCRIPTION

uint16 is a 16-bit unsigned integer type, normally either unsigned int
or unsigned long.

uint16_pack_big portably writes a uint16 *u* to *s* in big-endian (i.e.
network) byte order.

# SEE ALSO
[uint16_unpack_big(3)](https://github.com/indimail/indimail-mta/wiki/uint16_unpack_big.3),
[uint16_pack(3)](https://github.com/indimail/indimail-mta/wiki/uint16_pack.3),
