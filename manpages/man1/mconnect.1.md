# NAME

mconnect - connects to a remote SMTP server.

# SYNOPSIS

**mconnect** \[ *host* \[ *port* \] \]

# DESCRIPTION

**mconnect** connects to *port* on *host*. It sends its input to *host*,
adding a CR to each line. Meanwhile it prints anything it receives from
*host*.

If *port* is not supplied, mconnect uses port 25 (SMTP).

If *host* is not supplied, mconnect connects to the local host.

**mconnect** uses **tcpclient**(1) to connect to a SMTP server. If it is
successful, it runs mconnect-io, with descriptor 6 reading from the
network and descriptor 7 writing to the network.

# SEE ALSO
[tcpserver(1)](https://github.com/indimail/indimail-mta/wiki/tcpserver.1),
[tcprules(1)](https://github.com/indimail/indimail-mta/wiki/tcprules.1),
[tcprulescheck(1)](https://github.com/indimail/indimail-mta/wiki/tcprulescheck.1),
[argv0(1)](https://github.com/indimail/indimail-mta/wiki/argv0.1),
[fixcrio(1)](https://github.com/indimail/indimail-mta/wiki/fixcrio.1),
[recordio(1)](https://github.com/indimail/indimail-mta/wiki/recordio.1),
[rblsmtpd(1)](https://github.com/indimail/indimail-mta/wiki/rblsmtpd.1),
[tcpclient(1)](https://github.com/indimail/indimail-mta/wiki/tcpclient.1),
[who@(1)](https://github.com/indimail/indimail-mta/wiki/who@.1),
[date@(1)](https://github.com/indimail/indimail-mta/wiki/date@.1),
[finger@(1)](https://github.com/indimail/indimail-mta/wiki/finger@.1),
[http@(1)](https://github.com/indimail/indimail-mta/wiki/http@.1),
[tcpcat(1)](https://github.com/indimail/indimail-mta/wiki/tcpcat.1),
[tcp-environ(5)](https://github.com/indimail/indimail-mta/wiki/tcp-environ.5),
http://cr.yp.to/ucspi-tcp.html
