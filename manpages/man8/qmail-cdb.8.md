# NAME

qmail-cdb - prepare data in cdb format for **qmail**.

# SYNOPSIS

**qmail-cdb** *filename*

# DESCRIPTION

**qmail-cdb** does a chdir to /etc/indimail/control and reads the
instructions in *filename* and writes them into *filename.cdb* in a
binary format suited for quick access by **qmail-smtpd** or
**spawn-filter**.

If there is a problem with *filename*, **qmail-cdb** complains and
leaves *filename.cdb* alone.

**qmail-cdb** ensures that *filename.cdb* is updated atomically, so
**qmail-smtpd** or **spawn-filter** never has to wait for **qmail-cdb**
to finish. However, **qmail-cdb** makes no attempt to protect against
two simultaneous updates of **filename.cdb**.

The binary *filename.cdb* format is portable across machines.
**qmail-cdb** renames *filename* to *filename.bak* if it succeeds.

# SEE ALSO
[qmail-newmrh(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-newmrh),
[qmail-smtpd(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-smtpd),
[spawn-filter(8)](https://github.com/mbhangui/indimail-mta/wiki/8.spawn-filter),
[qmail-multi(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-multi),
