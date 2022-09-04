# NAME

qmail-qmtpd - receive mail via QMTP

# SYNOPSIS

**qmail-qmtpd**

# DESCRIPTION

**qmail-qmtpd** receives mail messages via the Quick Mail Transfer
Protocol (QMTP) and invokes **qmail-queue** to deposit them into the
outgoing queue. **qmail-qmtpd** must be supplied several environment
variables; see **tcp-environ(5)**.

**qmail-qmtpd** supports the *rcpthosts*, *morercpthosts*,
**RELAYCLIENT**, *databytes*, and **DATABYTES** mechanisms described in
**qmail-smtpd(8)**.

# SEE ALSO
[tcp-env(1)](https://github.com/mbhangui/indimail-mta/wiki/1.tcp-env),
[tcp-environ(5)](https://github.com/mbhangui/indimail-mta/wiki/5.tcp-environ),
[qmail-control(5)](https://github.com/mbhangui/indimail-mta/wiki/5.qmail-control),
[qmail-queue(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-queue),
[qmail-smtpd(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-smtpd)
