# NAME

filterto - perhaps redirect mail to another address

# SYNOPSIS

in **.qmail**: **\| filterto** *address* *prog* \[ *arg ...* \] where
address is an email address, and prog is one or more arguments
specifying a program to run for each message.

# DESCRIPTION

**filterto** feeds each new mail message to *program* with the given
arguments. If *prog* exits 0, **filterto** forwards the standard output
from *prog* to *address*, and then exits 99, so further commands in
**.qmail** are ignored.

If *program* exits 111, **filterto** exits 111, so delivery will be
retried later.

If *program* exits anything else (or does not exist), **filterto** exits
0, so the rest of **.qmail** will be processed as usual.

Note that it is not safe for *program* to fork a child that reads the
message in the background.

**WARNING:** If you create a **.qmail** file to enable **filterto**,
make sure to also add a line specifying delivery to your normal mailbox.

If running as non-root, **filterto** uses environment set according to
files in \$HOME/.defaultqueue directory. You can skip
\$HOME/.defaultqueue if **SKIP_LOCAL_ENVIRONMENT** is set. If
**QUEUE_BASE** environment variable is not set, it additionally uses
environment set according to files in /etc/indimail/control/defaultqueue
directory (for any uid).

# SEE ALSO
[bouncesaying(1)](https://github.com/mbhangui/indimail-mta/wiki/bouncesaying.1),
[condredirect(1)](https://github.com/mbhangui/indimail-mta/wiki/condredirect.1),
[except(1)](https://github.com/mbhangui/indimail-mta/wiki/except.1),
[dot-qmail(5)](https://github.com/mbhangui/indimail-mta/wiki/dot-qmail.5),
[qmail-command(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-command.8),
[qmail-queue(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-queue.8),
