# NAME

qfrontend - frontend for executing qmail-qfilter filters

# SYNOPSIS

**qfrontend**(1) is a frontend for **qmail-qfilter**(1) that can be
called as qmail-queue by setting **QMAILQUEUE** environment variable. It
looks at control file /etc/indimail/control/qfilters for filters to be
executed in /usr/libexec/indimail/qfilters. A filter is any file which
is prefixed with **qf**-. If there are multiple scripts, they will be
executed in alphabetical order.

# SEE ALSO
[qmail-qfilter(1)](https://github.com/mbhangui/indimail-mta/wiki/qmail-qfilter.1)
