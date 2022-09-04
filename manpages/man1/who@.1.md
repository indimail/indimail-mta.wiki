# NAME

who@ - prints the list of active users on a remote host.

# SYNOPSIS

**who@** \[ *host* \]

# DESCRIPTION

**who@** connects to TCP port 11 (Systat) on *host* and prints any data
it receives. It removes CR (\\015) and converts unprintable characters
to a visible format.

If *host* is not supplied, **who@** connects to the local host.

Some computers respond to port 11 with a list of active users. For
example, they may be running

> tcpserver -RHl0 0 11 who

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
[date@(1)](https://github.com/mbhangui/indimail-mta/wiki/1.date@),
[finger@(1)](https://github.com/mbhangui/indimail-mta/wiki/1.finger@),
[http@(1)](https://github.com/mbhangui/indimail-mta/wiki/1.http@),
[tcpcat(1)](https://github.com/mbhangui/indimail-mta/wiki/1.tcpcat),
[mconnect(1)](https://github.com/mbhangui/indimail-mta/wiki/1.mconnect),
[tcp-environ(5)](https://github.com/mbhangui/indimail-mta/wiki/5.tcp-environ),
http://cr.yp.to/ucspi-tcp.html
