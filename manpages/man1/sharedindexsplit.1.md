# NAME

sharedindexsplit - Splits a shared index file into multiple ones

# SYNOPSYS

**sharedindexsplit** *directory* \[ *number* \]

# OPTIONS

*directory*  
The directory where the shared index files should be created.

<!-- -->

*number*  
The number of characters to consider when splitting the index file.

# DESCRIPTION

**sharedindexsplit** takes a list of accounts from standard input and
splits them into multiple shared index files based on the first
character of the username or, if the second argument is given, on that
number of characters.

The full documentation of shared folders with courier-imap is located at
/usr/share/indimail/doc/courier-imap/README.sharedfolders.txt

# OPTIONS

*directory*  
The directory where the shared index files should be created.

<!-- -->

*number*  
The number of characters to consider when splitting the index file.

# SEE ALSO
authnumerate(1)
[sharedindexsplit(1)](https://github.com/indimail/indimail-mta/wiki/sharedindexsplit.1),
[authenumerate(1)](https://github.com/indimail/indimail-mta/wiki/authenumerate.1),
[maildirmake(1)](https://github.com/indimail/indimail-mta/wiki/maildirmake.1),
