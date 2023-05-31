# NAME

rrforward - round-robin message delivery

# SYNOPSIS

in **.qmail**: **\|rrforward** *.qmailrr\[-extension\]* *address ...*

# DESCRIPTION

**rrforward** forwards each message to one address choosed from
specified list of addresses. When local address extension part match
*extension*, it read a sequence number from the *.qmailrr-extension*
file. Then **rrforward** forwards message to the next *address* in
sequence and update the sequence number in *.qmailrr-extension* file. If
*extension* is empty, sequence number is read from *.qmailrr* file.

If running as non-root, **rrforward** uses environment set according to
files in \$HOME/.defaultqueue directory. You can skip
\$HOME/.defaultqueue if **SKIP_LOCAL_ENVIRONMENT** is set. If
**QUEUE_BASE** environment variable is not set, it additionally uses
environment set according to files in /etc/indimail/control/defaultqueue
directory (for any uid).

# EXIT CODES

0 if local address part does not match *extension*; 99 if the delivery
is completely successful; nonzero if any delivery instruction failed.
Exit code 111 indicates temporary failure.

# SEE ALSO
[dot-qmail(5)](https://github.com/mbhangui/indimail-mta/wiki/dot-qmail.5),
[qmail-command(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-command.8),
[qmail-queue(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-queue.8),
