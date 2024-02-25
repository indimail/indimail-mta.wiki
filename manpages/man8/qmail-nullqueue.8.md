# NAME

qmail-nullqueue - dissapear a message

# SYNOPSIS

**qmail-nullqueue**

# DESCRIPTION

**qmail-nullqueue** reads a mail message from descriptor 0. It then
reads envelope information from descriptor 1. It places the message for
discarding instead of future delivery by **qmail-send**.
**qmail-nullqueue** sets an alarm of 86400 seconds after which it exits
with code 52. This timeout can be changed by setting the environment
variable **DEATH**. You should never be using this program unless you
know what you are doing. See the man pages for **qmail-queue**(8) and
indimail-mta-internals(7)for more details.

# SEE ALSO
[addresses(5)](https://github.com/indimail/indimail-mta/wiki/addresses.5),
[envelopes(5)](https://github.com/indimail/indimail-mta/wiki/envelopes.5),
[qmail-header(5)](https://github.com/indimail/indimail-mta/wiki/qmail-header.5),
[qmail-inject(8)](https://github.com/indimail/indimail-mta/wiki/qmail-inject.8),
[indimail-control(5)](https://github.com/indimail/indimail-mta/wiki/indimail-control.5),
[qmail-qmqpc(8)](https://github.com/indimail/indimail-mta/wiki/qmail-qmqpc.8),
[qmail-send(8)](https://github.com/indimail/indimail-mta/wiki/qmail-send.8),
[qmail-smtpd(8)](https://github.com/indimail/indimail-mta/wiki/qmail-smtpd.8),
[qmail-internals(8)](https://github.com/indimail/indimail-mta/wiki/qmail-internals.8),
[qmail-multi(8)](https://github.com/indimail/indimail-mta/wiki/qmail-multi.8),
