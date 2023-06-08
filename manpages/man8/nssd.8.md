# NAME

/etc/indimail/sbin/nssd - NSS daemon for IndiMail

# SYNOPSIS

**nssd** \[-**f** *config*\] \[ -**d** *level*\] \| \[-*V*\]

# DESCRIPTION

There are various functions to lookup users and groups in a local
environment. Traditionally, this is done by using files (e.g.,
/etc/passwd, /etc/hosts, etc), but other nameservices (like the Network
Information Service (NIS) and the Domain Name Service (DNS)) are
popular, and have been hacked into the C library, usually with a fixed
search order. The Name Service Switch (NSS) provides a cleaner solution
to extend the lookup to other databases. In Unix-like operating systems,
the Name Service Switch (NSS) allows Unix configuration databases to be
provided by different sources, including local files (for example:
/etc/passwd, /etc/shadow, /etc/group, /etc/hosts), LDAP, and other
sources.

**nssd** provides **IndiMail's** database as an alternate Unix
configuration database for /etc/passwd, /etc/shadow and /etc/group. The
actual implementation of nssd is implemented by having **nssd**
listening on a UNIX domain socket **/tmp/nssd.sock** and a library which
extends the functions getpwnam(3), getpwuid(3), getpwent(3),
getspnam(3), getspent(3), getgrnam(3), getgrgid(3), getgrent(3). These
functions are implemented as a shared library in
**/usr/lib/libnss_nssd.so**. All of these functions connect to the
**nssd** daemon to lookup users and groups in **IndiMail's** MySQL
database. In fact one can use any MySQL database by modifying the
relevant SQL query string in the **nssd** configuration file
**/etc/indimail/etc/nssd.conf**.

To enable the *nssd* library, the following entries should be made in
/etc/nsswitch.conf

passwd:  
files nssd

shadow:  
files nssd

group:  
files nssd

**nssd** uses **syslog(3)** to log all messages. You can improve the NSS
performance by starting **nscd(8)** name service cache daemon.

# OPTIONS

**-V**  
Display Version Numbers

**-f** *config*  
nssd config file path

**-d** *level*  
Set debug level. Higher the level, more the verbosity of messages which
get logged. Set *level* to *debug* to log everything. Set *level* to
*alert* to log all alert messags and above. *level* determines the
importance of the message. The levels are, in order of decreasing
importance:

    Level	Description
    -----------	------------------------------------
    LOG_EMERG	| system is unusable
    LOG_ALERT	| action must be taken immediately
    LOG_CRIT	| critical conditions
    LOG_ERR	| error conditions
    LOG_WARNING	| warning conditions
    LOG_NOTICE	| normal, but significant, condition
    LOG_INFO	| informational message
    LOG_DEBUG	| debug-level message

# SEE ALSO
IndiMail(7)
[nssd.conf(5)](https://github.com/mbhangui/indimail-mta/wiki/nssd.conf.5),
nscd(8)
nscd(5)
nsswitch.conf(5)
getpwnam(3)
getpwuid(3)
getpwent(3)
getspnam(3)
getspent(3)
getgrnam(3)
getgrgid(3)
getgrent(3).
