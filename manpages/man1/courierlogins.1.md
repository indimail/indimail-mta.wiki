# NAME

courierlogins - Display stats for POP3/IMAP logins from log files

# SYNOPSIS

/usr/libexec/indimail/courierlogins \[-r\] \[-s\] \[-l\] \[-L\] logfile

# DESCRIPTION

courierlogins displays all POP3/IMAP login logout entries in *logfile*
along with bytes received and sent.

# OPTIONS

**-r**  
Sort on bytes received from client

<!-- -->

**-s**  
Sort on bytes sent to client

<!-- -->

**-l**  
Sort on number of logins

<!-- -->

**-L**  
Sort on number of logins

# SEE ALSO
[imapd(8)](https://github.com/indimail/indimail-mta/wiki/imapd.8),
[pop3d(8)](https://github.com/indimail/indimail-mta/wiki/pop3d.8),
[imaplogin(8)](https://github.com/indimail/indimail-mta/wiki/imaplogin.8),
[pop3login(8)](https://github.com/indimail/indimail-mta/wiki/pop3login.8),
