# NAME

logsrv - monitor log messages

# SYNOPSYS

**logsrv** \[-s\] \[-f\] \[-r *loghost*\]

**showbytes** *statusfile*

# DESCRIPTION

**logsrv**(8) binds on *logsrv* port (6340) in /etc/services. This can
be overriden by defining **PORT** environment variable. **logsrv**(8)
can receive messages from multiple log message clients like
**logclient**(1). The log message protocol is simple. The first line is
always the hostname on which the log message client runs and subsequent
lines are log messages. **logsrv**(8) receives these messages with the
hostname prefixed to each log message. If **logsrv** is run as a server,
it writes its pid to /tmp/logsrv.pid.

For each client from which log messages are received, **logsrv** creates
a status file named /usr/local/tmp/*hostname*.status. The directory can
be changed by setting **STATUSDIR** environment variable. The status
file contains the pid and the bytes accumulated from the client
represented by *hostname*. The byte position in this status file can be
displayed by **showbytes**(1).

# OPTIONS

**-s**  
Run silently. This option does not print the log messages on the screen

**-f**  
Run in foreground. This option prevents **logsrv** to detach from the
terminal and run in the background. This option is required if you want
to run under supervise(8).

**-r** *loghost*  
Apart from writing received log messages to standard out, send the
message to a remote RPC message log server **rpclog**(8) for secure
storage.

**-n** *certfile*  
A PEM certificate causes logsrv to negotiate TLS encryption with
clients.

# RETURN VALUE

0 if all steps were successful, non-zero otherwise. If any of the steps
fail, a diagnostic message is printed.

# SEE ALSO
[rpclog(8)](https://github.com/mbhangui/indimail-mta/wiki/rpclog.8),
[incrmesg(1)](https://github.com/mbhangui/indimail-mta/wiki/incrmesg.1),
[logclient(1)](https://github.com/mbhangui/indimail-mta/wiki/logclient.1),
[supervise(8)](https://github.com/mbhangui/indimail-mta/wiki/supervise.8),
