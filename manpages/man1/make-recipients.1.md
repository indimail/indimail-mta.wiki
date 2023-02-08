# NAME

make-recipients - Make recipient addresses for RECIPIENTS extension.

# SYNOPSIS

**make-recipients**

# DESCRIPTION

**make-recipients**(1) creates recipient addresses for all local
addresses from /etc/passwd, dot-qmail-files in /var/indimail/alias,
/etc/indimail/users/assign, /etc/indimail/users/recipients and prints
them on standard output. The addresses can be reviewed and added to
*/etc/indimail/users/recipients* to rebuild
*/etc/indimail/users/recipients.cdb* database using **qmail-cdb**(8).

    $ sudo qmail-cdb -r

# SEE ALSO
[test-recipients(1)](https://github.com/mbhangui/indimail-mta/wiki/test-recipients.1),
[qmail-cdb(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-cdb.8),
