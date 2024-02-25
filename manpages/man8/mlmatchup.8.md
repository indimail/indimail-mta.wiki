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
[multilog(8)](https://github.com/indimail/indimail-mta/wiki/multilog.8),
[matchup(1)](https://github.com/indimail/indimail-mta/wiki/matchup.1),
[xqp(1)](https://github.com/indimail/indimail-mta/wiki/xqp.1),
[xrecipient(1)](https://github.com/indimail/indimail-mta/wiki/xrecipient.1),
[xsender(1)](https://github.com/indimail/indimail-mta/wiki/xsender.1),
accustamp(1)
[qmail-log(5)](https://github.com/indimail/indimail-mta/wiki/qmail-log.5),
[splogger(8)](https://github.com/indimail/indimail-mta/wiki/splogger.8),
