# NAME

qnotify - respond to Message Disposition Notifications

# SYNOPSIS

in **.qmail**: **\|qnotify** \[-h\] \[-n\]

# DESCRIPTION

**qnotify**(1) reads an rfc822 email on stdin and generates a MDN as
required by RFC3798. **qnotify**(1) uses environment variable
**SENDER**, **RPLINE** or **Return-Path** header to compare the address
with Disposition header. By default, **qnotify** uses
**Disposition-Notification-To** header. You can use a different header
by setting the environment variable **DISPOSITION_HEADER**.
**qnotify**(1) also uses the environment variable **RECIPIENT** to
generate the MDN. **qnotify**(1) silently exits with zero return status
in case it does not get the required information from the environment
variables or the headers in the email.

If running as non-root, **qnotify** uses environment set according to
files in \$HOME/.defaultqueue directory. You can skip
\$HOME/.defaultqueue if **SKIP_LOCAL_ENVIRONMENT** is set. If
**QUEUE_BASE** environment variable is not set, it additionally uses
environment set according to files in /etc/indimail/control/defaultqueue
directory (for any uid).

# OPTIONS

**-n**  
Print the message rather than feeding it to **qmail-queue**.

**-h**  
enclose the headers rather than the original email

# RETURN VALUE

0 for success 1 for read errors 2 for write erros 3 for memory
allocation error 4 for file open errors 5 for failure to dup file
descriptors 6 for lseek system call error 7 for usage error

# SEE ALSO
[qreceipt(1)](https://github.com/mbhangui/indimail-mta/wiki/qreceipt.1),
[dot-qmail(5)](https://github.com/mbhangui/indimail-mta/wiki/dot-qmail.5),
[envelopes(5)](https://github.com/mbhangui/indimail-mta/wiki/envelopes.5),
