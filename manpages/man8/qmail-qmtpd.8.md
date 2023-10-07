# NAME

qmail-qmtpd - receive mail via QMTP

# SYNOPSIS

**qmail-qmtpd**

# DESCRIPTION

**qmail-qmtpd** receives mail messages via the Quick Mail Transfer
Protocol (QMTP) and invokes **qmail-queue** to deposit them into the
outgoing queue. **qmail-qmtpd** must be supplied several environment
variables; see **tcp-environ**(5).

**qmail-qmtpd** supports the *rcpthosts*, *morercpthosts*
**RELAYCLIENT**, *databytes*, and **DATABYTES** mechanisms described in
**qmail-smtpd**(8) .

If the environment variable **HIDE_HOST** is set, **qmail-qmtpd** does
not write hostnames and IP addresses in the received header.

# SEE ALSO
[tcp-env(1)](https://github.com/mbhangui/indimail-mta/wiki/tcp-env.1),
[tcp-environ(5)](https://github.com/mbhangui/indimail-mta/wiki/tcp-environ.5),
[indimail-control(5)](https://github.com/mbhangui/indimail-mta/wiki/indimail-control.5),
[qmail-queue(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-queue.8),
[qmail-smtpd(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-smtpd.8)
