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
to files in $HOME/.defaultqueue directory. If QUEUE_BASE environment
variable is not set, it additionally uses environment set according to
files in /etc/indimail/control/defaultqueue directory (for any uid).

**WARNING:** If you create a **.qmail** file to enable **condredirect**,
make sure to also add a line specifying delivery to your normal mailbox.

# SEE ALSO
[bouncesaying(1)](https://github.com/mbhangui/indimail-mta/wiki/1.bouncesaying),
[filterto(1)](https://github.com/mbhangui/indimail-mta/wiki/1.filterto),
[except(1)](https://github.com/mbhangui/indimail-mta/wiki/1.except),
[dot-qmail(5)](https://github.com/mbhangui/indimail-mta/wiki/5.dot-qmail),
[qmail-srs(5)](https://github.com/mbhangui/indimail-mta/wiki/5.qmail-srs),
[qmail-command(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-command),
[qmail-queue(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-queue),
