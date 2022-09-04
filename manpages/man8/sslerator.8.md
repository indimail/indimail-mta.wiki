# NAME

sslerator - TLS/SSL protocol wrapper

# SYNOPSIS

**sslerator** \[ *option ...* \] *prog* *arg ...*

# DESCRIPTION

The **sslerator** program is used by applications to encrypt a network
connection using SSL/TLS, without having the application deal with the
gory details of SSL/TLS. **sslerator** is used by the IndiMail proxy
IMAP and POP3 servers.

**sslerator** is not usually run directly from the commandline. An
application typically creates a network connection, then runs
**sslerator** with appropriate options to encrypt the network connection
with SSL/TLS.

# OPTIONS

**-n=***certfile*  
Use *certfile* as the certificate The certificate to use and is required
for SSL/TLS servers. *certfile* must not be world-readable. This option
overrides environment variable TLS_CERTFILE.

**-t=***timeout*  
Timeout after *timeout* seconds if no data is received

**-b=***banner*  
Use *banner* as greeting. This is overriden if -s startls stmp option is
given. This option overrides environment variable BANNER.

**-e**  
Write ssl library errors to the network. If not provided, **sslerator**
will write all ssl library errors to fd 2. This mode is disabled if
environment variable TCPREMOTEIP is defined (running under tcpserver(1))

**-s**  
Issue SMTP Greeting code on successful TLS/SSL negotiation. This code is
obtained from *prog*. *prog* could be something like qmail-smtpd from
qmail/indimail/notqmail/netqmail package.

# ENVIRONMENT VARIABLES

**sslerator** reads the following environment variables in order to
configure the SSL/TLS protocol:

**TLS_CERTFILE=***filename*  
The certificate to use. **TLS_CERTFILE** is required for SSL/TLS
servers, and is optional for SSL/TLS clients. *filename* must not be
world-readable.

**SSL_CIPHER=***cipherList*  
A set of OpenSSL cipher strings. Multiple ciphers contained in a string
should be separated by a colon.

**BANNER=***string*  
Banner to issue before starting SSL/TLS negotiation.

# SEE ALSO
[proxyimap(8)](https://github.com/mbhangui/indimail-mta/wiki/proxyimap.8),
[proxypop3(8)](https://github.com/mbhangui/indimail-mta/wiki/proxypop3.8),
[qmail-smtpd(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-smtpd.8),
