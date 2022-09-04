# NAME

qmail-newmrh - prepare morercpthosts for qmail-smtpd

# SYNOPSIS

**qmail-newmrh**

# DESCRIPTION

**qmail-newmrh** does a chdir to /etc/indimail/control and reads the
instructions in **/etc/indimail/control/morercpthosts** and writes them
into **/etc/indimail/control/morercpthosts.cdb** in a binary format
suited for quick access by **qmail-smtpd**.

If there is a problem with **/etc/indimail/control/morercpthosts**,
**qmail-newmrh** complains and leaves
**/etc/indimail/control/morercpthosts.cdb** alone.

**qmail-newmrh** ensures that
**/etc/indimail/control/morercpthosts.cdb** is updated atomically, so
**qmail-smtpd** never has to wait for **qmail-newmrh** to finish.
However, **qmail-newmrh** makes no attempt to protect against two
simultaneous updates of **/etc/indimail/control/morercpthosts.cdb**.

The binary **/etc/indimail/control/morercpthosts.cdb** format is
portable across machines.

# SEE ALSO
[qmail-cdb(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-cdb),
[qmail-smtpd(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-smtpd),
