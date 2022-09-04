# NAME

cdbmake - write cdb by reading series of encoded records on input

cdbdump - read cdb in stdin and print database in **cdbmake** format.

# SYNOPSIS

**cdbmake** *f* *ftmp*

**cdbdump**

# DESCRIPTION

**cdbmake** reads a series of encoded records from its standard input
and writes a constant database to *f*.

**cdbmake** ensures that *f* is updated atomically, so programs reading
*f* never have to wait for **cdbmake** to finish. It does this by first
writing the database to *ftmp* and then moving *ftmp* on top of *f*. If
*ftmp* already exists, it is destroyed. The directories containing
*ftmp* and *f* must be writable to **cdbmake**; they must also be on the
same filesystem.

**cdbdump** reads a constant database from its standard input and prints
the database contents, in **cdbmake(1)** format, on standard output.

# SEE ALSO
[cdbdump(1)](https://github.com/mbhangui/indimail-mta/wiki/1.cdbdump)
