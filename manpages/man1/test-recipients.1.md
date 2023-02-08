# NAME

test-recipients - Test Recipients in MySQL or via RECIPIENTS extension.

# SYNOPSIS

**test-recipients** -**r** \| -**s** \[ -**t** *timeout* \] *addr*

# DESCRIPTION

**test-recipients**(1) tests recipients in indimail's MySQL database or
using recipients extension. The recipients extension in indimail-mta
comes from s/qmail at https://www.fehcom.de/sqmail/sqmail.html.

The -*r* option makes **test-recipients** doing chdir to /etc/indimail
directory and opening the control file /etc/indimail/control/recipients.

The -*s* option makes **test-recipients** loads the indimail.so shared
library for submittig query to **inlookup**(8) daemon using the
**inquery**(3) function. The default timeout used to get result from
**inlookup**(8) daemon is 60 seconds and can be changed by specifying
the -**t** *timeout* argument.

**qmail-smtpd**(8) checks recipients in RCPT TO dialog when the
environment variable **CHECKRECIPIENT** is set and rejects email when
the recipient is missing. Rejecting emails during SMTP session is better
than accepting it and bouncing it later.

**test-recipient**(1) is located in /usr/libexec/indimail directory.

# NOTES

The inlookup daemon creates named pipes that can be accessed by
**qmaild** user. To test users in MySQL it is neccessary to execute it
with the privileges of the user **qmaild**

    $ sudo bash
    # setuidgid -g qmail qmaild test-recipients -s testuser01@example.com
    # setuidgid -g indimail indimail env FIFO_MODE=0666 \
      test-recipients -s testuser01@example.com

# SEE ALSO
[qmail-smtpd(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-smtpd.8),
[inlookup(8)](https://github.com/mbhangui/indimail-mta/wiki/inlookup.8),
inquery(3)
[qmail-cdb(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-cdb.8),
[make-recipients(1)](https://github.com/mbhangui/indimail-mta/wiki/make-recipients.1)
