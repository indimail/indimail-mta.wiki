# NAME

tcpclient - creates an outgoing TLS/non-TLS TCP IPv4/IPv6 connection.

# SYNOPSIS

**tcpclient** \[*opts*\] *host* *port* \[*prog*\]

# DESCRIPTION

*opts* is a series of getopt-style options. *host* is one argument.
*port* is one argument. *prog* consists of one or more arguments. If
*prog* is omitted, tcpclient enters client mode where it passes data
from descriptor 0 to the network and data from the network to
descriptor 1. client mode is similar to how you would use programs like
telnet(1), ssh(1), etc.

**tcpclient** attempts to connect to a TCP server. If it is successful,
it runs *prog*, with descriptor 6 reading from the network and
descriptor 7 writing to the network. It also sets up several environment
variables (see **tcp-environ**(5) ). In client mode, when *prog* is not
run, **tcpclient** will pass data from descriptor 0 to the network and
from the network to descriptor 1.

**tcpclient** can also initiate a SSL/TLS session with a remote host (-n
option). This requires a *clientcert* to be provided. One can also do
opportunistic TLS by using **-s** *starttls* option. The currently
supported option for *starttls* is **smtp** and **pop3**. **imap** will
be added later.

For TLS/SSL sessions, **tcpclient** sets the environment variable
**TLS_PROVIDER** with details of the TLS connnection if passed the -z
option.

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
Timeout on the connection attempt after *x+*y** seconds. Default: 2+58.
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

**-C *certdir***  
Directory having certificates. Default is /etc/indimail/certs.

**-n *clientcert***  
Use *certfile* as the TLS/SSL certificate. If the -n option is not
provided, tcpclient will not initiate a TLS/SSL session. *certfile* can
be an empty string to use **TLS_CERTFILE** environment variable.

**-c *cafile***  
Specify *cafile* as the file containing CA certificates. Sometimes,
special CA certificates are needed if an intermediate certificate used
by your issuing CA expires. Note that the file given with -c is passed
to SSL_CTX_load_verify_locations and thus may contain several CA
certificates, which will be used during SSL connection negotiation to
close any gap in the certificate chain. If this is not provided, the
file /etc/indimail/certs/serverca.pem will be used.

\-**L** *crlfile*  
A list of Certificate Revocation Lists (CRLs). If present it should
contain the CRLs of the CAs in *cafile* and server certs that will be
checked for revocation. If this is not provided, the file close any gap
in the certificate chain. If this is not provided, the file
/etc/indimail/certs/servercrl.pem will be used.

\-**z**  
Set **TLS_PROVIDER** environment variables with details of the TLS/SSL
connection. This environment variable will be available for *prog* when
using TLS/SSL.

\-**f** *cipher_list*  
Use ciphers listed in *cipher_list*. Without this **tcpclient** uses
TLS_CIPHER_LIST environment variable if set or system configured
PROFILE=SYSTEM ciphers.

\-**M** *tls_method*  
Use *tls_method* to set client/server method / protocol. This will be
one of SSLv23, SSLv3, TLSv1, TLSv1_1, TLSv1_2, TLSv1_3 values. The
actual protocol version used will be negotiated to the highest version
mutually supported by the client and the server. The supported protocols
are SSLv3, TLSv1, TLSv1.1, TLSv1.2 and TLSv1.3. Ths option must not be
used to avoid version-specific methods since they are now deprecated.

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
Timeout if read or write to/from *host* exceeds *timeoutdata* seconds.

**Data-gathering options:**

**-h**  
(Default.) Look up the remote host name in DNS to set the environment
variable \$TCPREMOTEHOST.

**-H**  
Do not look up the remote host name in DNS; remove the environment
variable \$TCPREMOTEHOST.

**-l *localname***  
Do not look up the local host name in DNS; use *localname* for the
environment variable \$TCPLOCALHOST. A common choice for localname is 0.

**-r**  
(Default.) Attempt to obtain \$TCPREMOTEINFO from the remote host.

**-R**  
Do not attempt to obtain \$TCPREMOTEINFO from the remote host.

**-t *n***  
Timeout on the \$TCPREMOTEINFO connection attempt after *n* seconds.
Default: 26.

# ENVIRONMENT

**TLS_CERTFILE**  
client ssl certificate. This is used when an empty string is passed as
the argument to the -n option. Default is clientcert.pem

**SERVERCA**  
CA certificate. This can be overriden by the -c option. Default is
/etc/indimail/certs/serverca.pem

**SERVERCRL**  
Certificate Revocation Lists. Default is
/etc/indimail/certs/servercrl.pem

**TLS_CIPHER_LIST**  
A set of OpenSSL cipher strings. Multiple ciphers contained in a string
should be separated by a colon. This can be overriden by the -f option.

**CERTDIR**  
Sub-directory relative to /etc/indimail, having servercert.pem. Default
is /etc/indimail/certs.

# EXAMPLES

    1. Connect to port 25 and issue the starttls command
       read from descriptor 0 & write to network, read from network & write to
       descriptor 1.
       tcpclient -s smtp 0 25

    2. Connect to port 110 and issue the STLS command
       read from descriptor 0 & write to network, read from network & write to
       descriptor 1.
       tcpclient -s pop3 0 110

    3. Connect to port 25 on 127.0.0.1 like telnet
       read from descriptor 0 & write to network, read from network & write to
       descriptor 1.
       tcpclient 127.0.0.1 25

    4. Connect to port 465 on 127.0.0.1 like openssl s_client
       read from descriptor 0 & write to network, read from network & write to
       descriptor 1.
       tcpclient -n /etc/indimail/certs/clientcert.pem 127.0.0.1 25

    5. Run a script under tcpclient that connects to a SSL server on port 5555
       read from descriptor 6 reads from network, write to descriptor 7 writes
       to network. Certificate used is the value of TLS_CERTFILE env variable.
       tcpclient -n "" 0 5555 /usr/bin/my_script

# NOTES

This NOTE is valid only when **tcpclient**(1) is acting as a server.

A script *update_tmprsadh* in cron uses the following openssl commands
to pre-generate 2048 bites RSA and DH parameters. You can pass --maxbits
argument to *update_tmprsadh* to generate these with higher bits. You
can set the environment variable **SSL_BITS** to make tcpclient choose
specific bits for the RSA/DH parameters. These files are generated in
/etc/indimail/certs. *update_rmprsadh* is installed to be run by cron if
you have installed indimail from Open Build Service.

    cd /etc/indimail/certs
    /usr/bin/openssl genrsa  -out    rsa2048.pem 2048
    /usr/bin/openssl dhparam -out -2  dh2048.pem 2048

Some ciphersuites may use ephemeral Diffie-Hellman (DH) key exchange. In
these cases, the session data is negotiated using the
ephemeral/temporary DH key and the key supplied and certified by the
certificate chain is only used for signing. Anonymous ciphers (without a
permanent server key) also use ephemeral DH keys.

Using ephemeral DH key exchange yields forward secrecy as the connection
can only be decrypted when the DH key is known. By generating a
temporary DH key inside the server application that is lost when the
application is left, it becomes impossible for an attacker to decrypt
past sessions, even if they get hold of the normal (certified) key, as
this key was only used for signing.

In order to perform a DH key exchange the server must use a DH group (DH
parameters) and generate a DH key. The server will always generate a new
DH key during the negotiation.

As generating DH parameters is extremely time consuming, an application
should not generate the parameters on the fly. DH parameters can be
reused, as the actual key is newly generated during the negotiation.

Typically applications should use well known DH parameters that have
built-in support in OpenSSL. The macro SSL_set_dh_auto(3ossl) configures
OpenSSL to use the default built-in DH parameters for the SSL object.
Passing a value of 1 in the onoff parameter switches the feature on, and
passing a value of 0 switches it off. The default setting is off.

If "auto" DH parameters are switched on then the parameters will be
selected to be consistent with the size of the key associated with the
server's certificate. If there is no certificate (e.g. for PSK
ciphersuites), then it it will be consistent with the size of the
negotiated symmetric cipher key.

Applications may supply their own DH parameters instead of using the
built-in values. This approach is discouraged and applications should in
preference use the built-in parameter support described above.
Applications wishing to supply their own DH parameters should call
SSL_set0_tmp_dh_pkey(3ossl) to supply the parameters for SSL. The
parameters should be supplied in the dhpkey argument as an EVP_PKEY
containg DH parameters. Ownership of the dhpkey value is passed to the
SSL_CTX or SSL object as a result of this call, and so the caller should
not free it if the function call is succesful..

# SEE ALSO
[tcpserver(1)](https://github.com/mbhangui/indimail-mta/wiki/tcpserver.1),
[dotls(1)](https://github.com/mbhangui/indimail-mta/wiki/dotls.1),
openssl(1)
[tcprules(1)](https://github.com/mbhangui/indimail-mta/wiki/tcprules.1),
[tcprulescheck(1)](https://github.com/mbhangui/indimail-mta/wiki/tcprulescheck.1),
[argv0(1)](https://github.com/mbhangui/indimail-mta/wiki/argv0.1),
[fixcrio(1)](https://github.com/mbhangui/indimail-mta/wiki/fixcrio.1),
[recordio(1)](https://github.com/mbhangui/indimail-mta/wiki/recordio.1),
[rblsmtpd(1)](https://github.com/mbhangui/indimail-mta/wiki/rblsmtpd.1),
[who@(1)](https://github.com/mbhangui/indimail-mta/wiki/who@.1),
[date@(1)](https://github.com/mbhangui/indimail-mta/wiki/date@.1),
[finger@(1)](https://github.com/mbhangui/indimail-mta/wiki/finger@.1),
[http@(1)](https://github.com/mbhangui/indimail-mta/wiki/http@.1),
[tcpcat(1)](https://github.com/mbhangui/indimail-mta/wiki/tcpcat.1),
[mconnect(1)](https://github.com/mbhangui/indimail-mta/wiki/mconnect.1),
[tcp-environ(5)](https://github.com/mbhangui/indimail-mta/wiki/tcp-environ.5),
http://cr.yp.to/ucspi-tcp.html
