# NAME

tai_unpack - convert to external TAI64 format

# SYNTAX

**\#include \<tai.h\>**

extern int **tai_unpack**(const char\* buf,struct tai\* *t*);

# DESCRIPTION

tai_unpack converts a TAI64 label from external TAI64 format in *buf* to
internal format in *t*.

# SEE ALSO
[taia_unpack(3)](https://github.com/indimail/indimail-mta/wiki/taia_unpack.3),
[tai_pack(3)](https://github.com/indimail/indimail-mta/wiki/tai_pack.3),
