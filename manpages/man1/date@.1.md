# NAME

date@ - prints the date on a remote host.

# SYNOPSIS

**date@** \[ *host* \]

# DESCRIPTION

**date@** connects to TCP port 13 (Daytime) on *host* and prints any
data it receives. It removes CR (\\015) and converts unprintable
characters to a visible format.

If *host* is not supplied, **date@** connects to the local host.

Some computers respond to port 13 with a human-readable date. For
example, they may be running

> tcpserver -RHl0 0 13 date

using tcpserver.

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
[finger@(1)](https://github.com/mbhangui/indimail-mta/wiki/1.finger@),
[http@(1)](https://github.com/mbhangui/indimail-mta/wiki/1.http@),
[tcpcat(1)](https://github.com/mbhangui/indimail-mta/wiki/1.tcpcat),
[mconnect(1)](https://github.com/mbhangui/indimail-mta/wiki/1.mconnect),
[tcp-environ(5)](https://github.com/mbhangui/indimail-mta/wiki/5.tcp-environ),
http://cr.yp.to/ucspi-tcp.html
