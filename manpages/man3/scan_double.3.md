# NAME

scan_double - parse a floating point number in decimal ASCII
representation

# SYNTAX

**#include \<scan.h>**

unsigned int **scan_double**(const char \**src*,double \**dest*);

# DESCRIPTION

scan_double parses a floating point number in decimal ASCII
representation from *src* and writes the result into *dest*. It returns
the number of bytes read from *src*.

# SEE ALSO
[scan_xlong(3)](https://github.com/mbhangui/indimail-mta/wiki/3.scan_xlong),
[scan_8long(3)](https://github.com/mbhangui/indimail-mta/wiki/3.scan_8long),
fmt_ulong(3)
