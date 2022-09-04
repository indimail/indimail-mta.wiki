# NAME

tcpclient - creates an outgoing TCP IPv4 or IPv6 connection.

# SYNOPSIS

**tcpclient** \[*opts*\] *host* *port* \[*prog*\]

# DESCRIPTION

*opts* is a series of getopt-style options. *host* is one argument.
*port* is one argument. *prog* consists of one or more arguments. If
*prog* is omitted, tcpclient enters client mode where it passes data
from fd 0 to the network and data from the network to fd 1. client mode
is similar to how you would use programs like telnet(1), ssh(1), etc.

**tcpclient** attempts to connect to a TCP server. If it is successful,
it runs *prog*, with descriptor 6 reading from the network and
descriptor 7 writing to the network. It also sets up several environment
variables (see **tcp-environ**(5) ). In client mode, when *prog* is not
run, **tcpclient** will pass data from fd 0 to the network and from the
network to fd 1.

**tcpclient** can also do SSL/TLS negotiation with a remote host (-n
option). This requires a *clientcert* to be provided. One can also do
opportunistic TLS by using **-s** *starttls* option. The currently
support option for *starttls* is **smtp**. **pop3** and **imap** will be
added later.

The server's address is given by *host* and *port*. *port* may be a name
from /etc/services or a number. *host* may be 0, referring to the local
machine, or a dotted-decimal IP address or IPv6 address, or a host name;
it is fed through qualification using dns_ip4_qualify.

If the server has several IP addresses, **tcpclient** tries each address
in turn.

# OPTIONS

**General options:**

**-q**  
Quiet. Do not print error messages.

**-Q**  
(Default.) Print error messages.

**-v**  
Verbose. Print error messages and status messages.

**Connection options:**

**-T *x*+*y***  
Give up on the connection attempt after *x+*y** seconds. Default: 2+58.
When a host has several IP addresses, **tcpclient** tries to connect to
the first IP address, waits *x* seconds, tries to connect to the second
IP address, waits *x* seconds, etc.; then it retries each address that
timed out, waiting *y* seconds per address. You may omit +*y* to skip
the second try. Before version 0.88, **tcpserver**(1) will use only *x*
(default: 60).

**-i *localip***  
Use *localip* as the IP address for the local side of the connection;
quit if *localip* is not available. Normally **tcpclient** lets the
operating system choose an address.

**-p *localport***  
Use *localport* as the TCP port for the local side of the connection;
quit if *localport* is not available. Normally **tcpclient** lets the
operating system choose a port.

**-d**  
Delay sending data for a fraction of a second whenever the remote host
is responding slowly. This is currently the default, but it may not be
in the future; if you want it, set it explicitly.

**-D**  
Never delay sending data; enable TCP_NODELAY.

**-n *clientcert***  
A certificate is required for SSL/TLS servers. *clientcert* must not be
world-readable. This option overrides environment variable TLS_CERTFILE.
If this is not provided, the file /etc/indimail/certs/clientcert.pem
will be used. If the file *clientcert.pem* does not exist, tcpclient
will continue with an un-encrypted connection. If the -n option is
provided and *clientcert* doesn't exist, tcpclient will exit with an
error.

**-c *cafile***  
Specify *cafile* as the file containing CA certificates. Sometimes,
special CA certificates are needed if an intermediate certificate used
by your issuing CA expires. Note that the file given with -c is passed
to SSL_CTX_load_verify_locations and thus may contain several CA
certificates, which will be used during SSL connection negotiation to
close any gap in the certificate chain.

**-s** *startlsType*  
Specify smtp, pop3 or imap for *starttlsType*. This works differently
for **server mode** and **client mode**

**client mode - ** In this mode, **tcpclient** will initiate SSL/TLS
negotation only after issuing **STARTTLS** command to the remote server.
Currently, only **smtp** is supported.

**server mode - ** In this mode, **tcpclient** will start unencrypted
and automatically add **STARTTLS** capability for clients. It will
initiate a TLS session only when it receives **STARTTLS** command from
client.

**-m**  
Match *host* with common name in certificate (CN)

**-a *timeoutdata***  
Quit if read or write to/from *host* exceeds *timeoutdata* seconds

**Data-gathering options:**

**-h**  
(Default.) Look up the remote host name in DNS to set the environment
variable $TCPREMOTEHOST.

**-H**  
Do not look up the remote host name in DNS; remove the environment
variable $TCPREMOTEHOST.

**-l *localname***  
Do not look up the local host name in DNS; use *localname* for the
environment variable $TCPLOCALHOST. A common choice for localname is 0.

**-r**  
(Default.) Attempt to obtain $TCPREMOTEINFO from the remote host.

**-R**  
Do not attempt to obtain $TCPREMOTEINFO from the remote host.

**-t *n***  
Give up on the $TCPREMOTEINFO connection attempt after *n* seconds.
Default: 26.

# ENVIRONMENT

**TLS_CIPHER_LIST**  
Specifies the ciphers that should be used in SSL/TLS mode. See
*openssl(1)* for more information.

**CERTDIR**  
Sub-directory relative to /etc/indimail, having servercert.pem. Default
is /etc/indimail/certs.

# EXAMPLES

    1. Connect to port 25 and issue the starttls command
       tcpclient -s smtp 0 25

    2. Connect to port 110 and issue the STLS command
       tcpclient -s pop3 0 110

    3. Connect to port 25 on 127.0.0.1 like telnet
       read from fd 0 & write to network, read from network & write to fd 1
       tcpclient -n "" 127.0.0.1 25

    6. Run a script under tcpclient that connects to a SSL server on port 5555
       read from fd 6 reads from network, write to fd 7 writes to network
       tcpclient 0 5555 /usr/bin/my_script

# SEE ALSO
[tcpserver(1)](https://github.com/mbhangui/indimail-mta/wiki/1.tcpserver),
openssl(1)
[tcprules(1)](https://github.com/mbhangui/indimail-mta/wiki/1.tcprules),
[tcprulescheck(1)](https://github.com/mbhangui/indimail-mta/wiki/1.tcprulescheck),
[argv0(1)](https://github.com/mbhangui/indimail-mta/wiki/1.argv0),
[fixcrio(1)](https://github.com/mbhangui/indimail-mta/wiki/1.fixcrio),
[recordio(1)](https://github.com/mbhangui/indimail-mta/wiki/1.recordio),
[rblsmtpd(1)](https://github.com/mbhangui/indimail-mta/wiki/1.rblsmtpd),
[who@(1)](https://github.com/mbhangui/indimail-mta/wiki/1.who@),
[date@(1)](https://github.com/mbhangui/indimail-mta/wiki/1.date@),
[finger@(1)](https://github.com/mbhangui/indimail-mta/wiki/1.finger@),
[http@(1)](https://github.com/mbhangui/indimail-mta/wiki/1.http@),
[tcpcat(1)](https://github.com/mbhangui/indimail-mta/wiki/1.tcpcat),
[mconnect(1)](https://github.com/mbhangui/indimail-mta/wiki/1.mconnect),
[tcp-environ(5)](https://github.com/mbhangui/indimail-mta/wiki/5.tcp-environ),
http://cr.yp.to/ucspi-tcp.html
