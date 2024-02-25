# NAME

error_str - names for syscall error codes

# SYNTAX

**\#include \<error.h\>**

char \***error_str**(*e*);

int *e*;

# DESCRIPTION

**error_str** returns a printable string describing syscall error code
*e*. Normally *e* is **errno**.

# SEE ALSO
[qerror(3)](https://github.com/indimail/indimail-mta/wiki/qerror.3)
