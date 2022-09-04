# NAME

recipient-cdb - prepare recipients for qmail-smtpd

# SYNOPSIS

**recipient-cdb**

# DESCRIPTION

**recipient-cdb** does a chdir to /etc/indimail/users and reads the
addresses provided in *recipients*, converts them into lowercase, and
writes them into *recipients.cdb* in a binary format suited for quick
access by **qmail-smtpd**. Each line in *recipients* should be a local
email address.

If there is a problem with *recipients*, **recipient-cdb** complains and
leaves *recipients.cdb* alone.

**recipient-cdb** ensures that *recipients.cdb* is updated atomically,
so **qmail-smtpd** never has to wait for **recipient-cdb** to finish.
However, **recipient-cdb** makes no attempt to protect against two
simultaneous updates of *recipients.cdb*.

The binary *recipients.cdb* is compatible with **setforward** generated
'fastforward' cdbs and it's format is portable across machines.

# SEE ALSO
[qmail-smtpd(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-smtpd.8),
[setforward(1)](https://github.com/mbhangui/indimail-mta/wiki/setforward.1),
[fastforward(1)](https://github.com/mbhangui/indimail-mta/wiki/fastforward.1),
