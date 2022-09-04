# NAME

mlmatchup - collect information on messages and deliveries through
multilog

# SYNTAX

**mlmatchup**

# DESCRIPTION

**mlmatchup** behaves exactly like **matchup(1)** with the difference,
that it first reads (pending delivery) lines from file descriptor 4.
This makes **mlmatchup** suitable as a procesor action for multilog.

If you use multilog to process **qmail-send** logfiles expand the run
file of qmail-send's log services like this:

       exec setuidgid qmaill multilog t ./main \


         !/usr/bin/mlmatchup ./qmailanalog

# SEE ALSO
[multilog(8)](https://github.com/mbhangui/indimail-mta/wiki/8.multilog),
[matchup(1)](https://github.com/mbhangui/indimail-mta/wiki/1.matchup),
[xqp(1)](https://github.com/mbhangui/indimail-mta/wiki/1.xqp),
[xrecipient(1)](https://github.com/mbhangui/indimail-mta/wiki/1.xrecipient),
[xsender(1)](https://github.com/mbhangui/indimail-mta/wiki/1.xsender),
accustamp(1)
[qmail-log(5)](https://github.com/mbhangui/indimail-mta/wiki/5.qmail-log),
[splogger(8)](https://github.com/mbhangui/indimail-mta/wiki/8.splogger),
