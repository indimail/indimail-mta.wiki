# NAME

dotls - Generic TLS/SSL protocol wrapper for non-TLS programs

# SYNOPSIS

**dotls** \[-ntCT \] \[-s smtp\|pop3\] *prog* *arg ...*

# DESCRIPTION

The **dotls** program is used by applications to encrypt a network
connection using SSL/TLS, without having the application deal with the
gory details of SSL/TLS.

**dotls** is not usually run directly from the command line. An
application typically creates a network connection, then runs **dotls**
with appropriate options to encrypt the network connection with SSL/TLS.
**dotls** can also do opportunistic SSL/TLS (or delayed encryption) for
smtp in server mode.

**dotls** can be run under **tcpserver**(1) to provide SSL/TLS or
opportunistic TLS for qmail-smtpd, qmail-pop3d. This is known as
**server mode**.

**dotls** can be run under **tcpclient**(1) to connect to any SSL/TLS
enabled server. This is known is **client mode**. This gets enabled when
you use **-T** or the **-C** options.

**dotls** is not needed by indimail-mta, as all features offered by
**dotls** are built-in tcpserver(1) and tcpclient(1), provided by
ucspi-tcp package from indimail-mta git repo at,
https://github.com/mbhangui/indimail-mta/tree/master/ucspi-tcp-x

**dotls** intercepts client commands for the **EHLO**, **CAPA**,
**STARTTLS**, **STLS**, **QUIT** requests. For the **EHLO** and **CAPA**
requests, it offers **STARTTLS** and **STLS** capability on behalf of
*prog*. All other commands are passed unaltered to *prog*.

# OPTIONS

\-**n** *certfile*  
Use *certfile* as the certificate The certificate to use and is required
for SSL/TLS servers. *certfile* must not be world-readable. This option
overrides environment variable TLS_CERTFILE. If this is not provided,
the file /etc/indimail/certs/clientcert.pem will be used.

\-**t** *timeout*  
Timeout after *timeout* seconds if no data is received

\-**s** *startlsType*  
Specify smtp or pop3 for *starttlsType*. In this mode, **dotls** will
offer STARTTLS extension. It will initiate SSL/TLS negotation only when
it receives **STARTTLS** command from client. Currently, **smtp** and
**pop3** are supported. If this is not provided, **dotls** will directly
initiate a TLS session.

**-C**  
**client** mode. In this mode, **dotls** acts as a tls client, reading
fd 0 for input and using fd 1 for output.

**-T**  
**tcpclient** mode. In this mode, **dotls** acts as a tls client,
reading fd 6 for input and using fd 7 for output. Use this if *prog* has
been specifically written for tcpclient(1).

# ENVIRONMENT VARIABLES

**dotls** reads the following environment variables in order to
configure the SSL/TLS protocol:

**CERTDIR**  
Directory having servercert.pem. Default is /etc/indimail/certs.

**TLS_CERTFILE**  
client ssl certificate. Default is clientcert.pem

**TLS_CIPHER_LIST=***cipherList*  
A set of OpenSSL cipher strings. Multiple ciphers contained in a string
should be separated by a colon.

# EXAMPLES

    1. Add STARTTLS extension for qmail-smtpd
       tcpserver 0 25 /usr/bin/dotls -s smtp /var/qmail/bin/qmail-smtpd

    2. Provide SMTPS service on port 465 for qmail-smtpd
       tcpserver 0 465 /usr/bin/dotls /var/qmail/bin/qmail-smtpd

    3. Add STLS extension for qmail-pop3d
       tcpserver 0 110 /usr/bin/dotls -s pop3 qmail-popup host \
         checkpassword qmail-pop3d Maildir

    4. Provide POP3S service on port 993 for qmail-pop3d
       tcpserver 0 993 /usr/bin/dotls qmail-popup host checkpassword \
         qmail-pop3d Maildir

    5. Run a script under tcpclient that connects to a SSL server on port 5555
       read from fd 0 reads from network & write to fd 1 writes to network
       tcpclient 0 555 /usr/bin/dotls -C /usr/bin/myscript

    6. Run a script under tcpclient that connects to a SSL server on port 5555
       read from fd 6 reads from network & write to fd 7 writes to network
       tcpclient 0 555 /usr/bin/dotls -CT /usr/bin/myscript

# SEE ALSO
[tcpclient(1)](https://github.com/mbhangui/indimail-mta/wiki/tcpclient.1),
[tcpserver(1)](https://github.com/mbhangui/indimail-mta/wiki/tcpserver.1),
[qmail-smtpd(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-smtpd.8),
qmail-pop3d(8)
