# NAME

qmail-qmqpd - receive mail via QMQP

# SYNOPSIS

**qmail-qmqpd**

# DESCRIPTION

**qmail-qmqpd** receives mail messages via the Quick Mail Queueing
Protocol (QMQP) and invokes **qmail-queue** to deposit them into the
outgoing queue. **qmail-qmqpd** must be supplied several environment
variables; see **tcp-environ(5)**.

**qmail-qmqpd** will relay messages to any destination. It should be
invoked only for connections from preauthorized users.

# SEE ALSO
[tcp-env(1)](https://github.com/mbhangui/indimail-mta/wiki/1.tcp-env),
[tcpserver(1)](https://github.com/mbhangui/indimail-mta/wiki/1.tcpserver),
[tcp-environ(5)](https://github.com/mbhangui/indimail-mta/wiki/5.tcp-environ),
[qmail-qmqpc(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-qmqpc),
qmail-queue(8).
qmail-nullqueue(8).
qmail-direct(8).
[qmail-multi(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-multi),
