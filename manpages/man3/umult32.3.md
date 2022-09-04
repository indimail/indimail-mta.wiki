# NAME

umult32 - integer multiplication with overflow checking

# SYNTAX

**#include \<safemult.h>**

int **umult32**(uint32 a,uint32 b,uint32\* c);

# DESCRIPTION

umult32 does c=a\*b and returns 1.

In case of an integer overflow, umult32 leaves *c* alone and returns 0.

# SEE ALSO
[umult16(3)](https://github.com/mbhangui/indimail-mta/wiki/3.umult16),
[imult32(3)](https://github.com/mbhangui/indimail-mta/wiki/3.imult32),
[umult64(3)](https://github.com/mbhangui/indimail-mta/wiki/3.umult64),
