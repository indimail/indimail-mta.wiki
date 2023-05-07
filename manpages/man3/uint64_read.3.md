# NAME

uint64_read - read an unsigned little-endian 64-bit integer

# SYNTAX

**\#include \<uint64.h\>**

uint64 **uint64_read**(const char *s*\[4\]);

# DESCRIPTION

uint64 is a 64-bit unsigned integer type.

uint64_read portably reads a uint64 as stored on a little-endian
architecture from *s* and returns it.

# SEE ALSO
[uint64_unpack(3)](https://github.com/mbhangui/indimail-mta/wiki/uint64_unpack.3),
[uint64_unpack_big(3)](https://github.com/mbhangui/indimail-mta/wiki/uint64_unpack_big.3),
