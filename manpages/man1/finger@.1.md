# NAME

finger@ - gets user information from a remote host.

# SYNOPSIS

**finger@** \[ *host* \[ *user* \] \]

# DESCRIPTION

**finger@** connects to TCP port 79 (Finger) on *host*, sends *user*
(with an extra CR) to *host*, and prints any data it receives. It
removes CR and converts unprintable characters to a visible format.

Some computers respond to port 79 with information about *user*.

If *user* is not supplied, **finger@** sends a blank line to host. Some
computers respond with information about all the users who are logged
in.

If *host* is not supplied, **finger@** connects to the local host.

# SEE ALSO
[tcpserver(1)](https://github.com/mbhangui/indimail-mta/wiki/1.tcpserver),
[tcprules(1)](https://github.com/mbhangui/indimail-mta/wiki/1.tcprules),
[tcprulescheck(1)](https://github.com/mbhangui/indimail-mta/wiki/1.tcprulescheck),
[argv0(1)](https://github.com/mbhangui/indimail-mta/wiki/1.argv0),
[fixcrio(1)](https://github.com/mbhangui/indimail-mta/wiki/1.fixcrio),
[recordio(1)](https://github.com/mbhangui/indimail-mta/wiki/1.recordio),
[rblsmtpd(1)](https://github.com/mbhangui/indimail-mta/wiki/1.rblsmtpd),
[tcpclient(1)](https://github.com/mbhangui/indimail-mta/wiki/1.tcpclient),
[who@(1)](https://github.com/mbhangui/indimail-mta/wiki/1.who@),
[date@(1)](https://github.com/mbhangui/indimail-mta/wiki/1.date@),
[http@(1)](https://github.com/mbhangui/indimail-mta/wiki/1.http@),
[tcpcat(1)](https://github.com/mbhangui/indimail-mta/wiki/1.tcpcat),
[mconnect(1)](https://github.com/mbhangui/indimail-mta/wiki/1.mconnect),
[tcp-environ(5)](https://github.com/mbhangui/indimail-mta/wiki/5.tcp-environ),
http://cr.yp.to/ucspi-tcp.html
