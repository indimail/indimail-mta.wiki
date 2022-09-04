# NAME

qmail-nullqueue - dissapear a mail

# SYNOPSIS

**qmail-nullqueue**

# DESCRIPTION

**qmail-nullqueue** reads a mail message from descriptor 0. It then
reads envelope information from descriptor 1. It places the message for
discarding instead of future delivery by **qmail-send**.
**qmail-nullqueue** sets an alarm of 300 seconds after which it exits
with code 52. This timeout can be changed by setting the environment
variable **DEATH**. You should never be using this program unless you
know what you are doing.

# SEE ALSO
[addresses(5)](https://github.com/mbhangui/indimail-mta/wiki/5.addresses),
[envelopes(5)](https://github.com/mbhangui/indimail-mta/wiki/5.envelopes),
[qmail-header(5)](https://github.com/mbhangui/indimail-mta/wiki/5.qmail-header),
[qmail-inject(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-inject),
[qmail-control(5)](https://github.com/mbhangui/indimail-mta/wiki/5.qmail-control),
[qmail-qmqpc(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-qmqpc),
[qmail-send(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-send),
[qmail-smtpd(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-smtpd),
[qmail-internals(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-internals),
[qmail-multi(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-multi),
