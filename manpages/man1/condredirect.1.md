# NAME

condredirect - perhaps redirect mail to another address

# SYNOPSIS

in **.qmail**: **\|condredirect** *newaddress* *program* \[ *arg ...* \]

# DESCRIPTION

**condredirect** feeds each new mail message to *program* with the given
arguments. If *program* exits 0, **condredirect** forwards the mail
message to *newaddress*, and then exits 99, so further commands in
**.qmail** are ignored.

If *program* exits 111, **condredirect** exits 111, so delivery will be
retried later.

If *program* exits anything else (or does not exist), **condredirect**
exits 0, so the rest of **.qmail** will be processed as usual.

Note that it is not safe for *program* to fork a child that reads the
message in the background.

If running as non-root, **condredirect** uses environment set according
to files in \$HOME/.defaultqueue directory. You can skip
\$HOME/.defaultqueue if **SKIP_LOCAL_ENVIRONMENT** is set. If
**QUEUE_BASE** environment variable is not set, it additionally uses
environment set according to files in /etc/indimail/control/defaultqueue
directory (for any uid).

**WARNING:** If you create a **.qmail** file to enable **condredirect**,
make sure to also add a line specifying delivery to your normal mailbox.

**condredirect** rewrites the sender using Sender Rewriting Scheme if
*SRS*** has been configured. See** **indimail-srs(5)** for information
on how to do this.

# SEE ALSO
[bouncesaying(1)](https://github.com/mbhangui/indimail-mta/wiki/bouncesaying.1),
[filterto(1)](https://github.com/mbhangui/indimail-mta/wiki/filterto.1),
[except(1)](https://github.com/mbhangui/indimail-mta/wiki/except.1),
[dot-qmail(5)](https://github.com/mbhangui/indimail-mta/wiki/dot-qmail.5),
[indimail-srs(5)](https://github.com/mbhangui/indimail-mta/wiki/indimail-srs.5),
[qmail-command(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-command.8),
[qmail-queue(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-queue.8),
