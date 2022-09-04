# NAME

condtmaildir - feed message to program and perhaps store message

# SYNOPSIS

in **.qmail**: **\|condtmaildir** *dir* *program* \[ *arg ...* \] where
*dir* is a Maildir-format directory and *program* is one or more
arguments specifying a program to run for each message.

# DESCRIPTION

**condtmaildir** feeds each new mail message to *program* with the given
arguments. If *program* exits 0, **condtmaildir** writes the email
message to *dir*, and then exits 99, so further commands in **.qmail**
are ignored.

If *program* exits 111, **condtmaildir** exits 111, so delivery will be
retried later.

If *program* exits anything else (or does not exist), **condtmaildir**
exits 0, so the rest of **.qmail** will be processed as usual.

If it encounters a permanent error in handling a message,
**condtomaildir** exits 100. If it encounters a temporary error in
handling a message, **condtomaildir** exits 111.

If **condtomaildir** encounters a permanent error attempting to run
prog, it exits 100. If **condtomaildir** encounters a temporary error in
attempting to run prog, it exits 111.

Note that it is not safe for *program* to fork a child that reads the
message in the background.

**WARNING:** If you create a **.qmail** file to enable **condtmaildir**,
make sure to also add a line specifying delivery to your normal mailbox.

# SEE ALSO
[bouncesaying(1)](https://github.com/mbhangui/indimail-mta/wiki/1.bouncesaying),
[condredirect(1)](https://github.com/mbhangui/indimail-mta/wiki/1.condredirect),
[filterto(1)](https://github.com/mbhangui/indimail-mta/wiki/1.filterto),
[except(1)](https://github.com/mbhangui/indimail-mta/wiki/1.except),
[dot-qmail(5)](https://github.com/mbhangui/indimail-mta/wiki/5.dot-qmail),
[qmail-command(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-command),
[qmail-queue(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-queue),
