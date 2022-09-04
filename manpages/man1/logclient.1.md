# NAME

logclient - Send incremental messages in log files to a log server

# SYNOPSYS

**logclient** \[-f\] *hostname* *logfile1* \[*logfile2*\] ...

# DESCRIPTION

**logclient** takes name of logfiles as command line arguments, and for
each logfile, tranmits to a central log server running **logsrv**(8),
all lines that have got incrementally added into the logfile since the
last time **logclient**(1) was run on the logfile(s). It checks every 5
seconds for any new lines that may have got incrementally added. This
interval can be changed by defining **SLEEPINTERVAL** environment
variable.

**logclient**(1) maintains the check point against the position last
read and message count for each logfile. All these numbers are
maintained in the file *logfile*.seek in /usr/tmp. This directory where
the checkpoint is maintained can be changed by setting environment
variable **SEEKDIR**.

*logfile1*, *logfile2* can be any text file.

# OPTIONS

**-f**  
Run in foreground

**-n** *certificate*  
A client certificate which should be provided in case TLS encryption is
needed

# RETURN VALUE

0 if all steps were successful, non-zero otherwise. If any of the steps
fail, a diagnostic message is printed.

# SEE ALSO
[logsrv(8)](https://github.com/mbhangui/indimail-mta/wiki/logsrv.8),
incrmesg(8)
