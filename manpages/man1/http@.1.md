# NAME

http@ - gets a web page from a remote host.

# SYNOPSIS

**http@** \[ *host* \[ *page* \[ *port* \] \] \]

# DESCRIPTION

**http@** connects to *port* on *host*, sends

> GET */page* HTTP/1.0

Host: host

to *host*, and prints the contents of the response, removing CR from the
end of each line.

If *port* is not supplied, **http@** uses TCP port 80 (HTTP).

If *page* is not supplied, **http@** asks for / from *host*.

If *host* is not supplied, **http@** connects to the local host.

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
[finger@(1)](https://github.com/mbhangui/indimail-mta/wiki/1.finger@),
[tcpcat(1)](https://github.com/mbhangui/indimail-mta/wiki/1.tcpcat),
[mconnect(1)](https://github.com/mbhangui/indimail-mta/wiki/1.mconnect),
[tcp-environ(5)](https://github.com/mbhangui/indimail-mta/wiki/5.tcp-environ),
http://cr.yp.to/ucspi-tcp.html
