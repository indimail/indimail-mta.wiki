# NAME

rpclog - RPC based log collector

# SYNOPSYS

**rpclog** \[-f\]

# DESCRIPTION

**rpclog**(8) provides RPC based communications to clients to push log
messages. **rpclog**(8) can receive messages from multiple log message
monitors like **logsrv**(8).

# OPTIONS

**-f**  
Run in foreground. This option prevents **rpclog** to detach from the
terminal and run in the background. This option is required if you want
to run under supervise(8).

# RETURN VALUE

0 if all steps were successful, non-zero otherwise. If any of the steps
fail, a diagnostic message is printed.

# SEE ALSO
[logsrv(8)](https://github.com/mbhangui/indimail-mta/wiki/logsrv.8),
[incrmesg(1)](https://github.com/mbhangui/indimail-mta/wiki/incrmesg.1),
[logclient(1)](https://github.com/mbhangui/indimail-mta/wiki/logclient.1),
[supervise(8)](https://github.com/mbhangui/indimail-mta/wiki/supervise.8),
rpcbind(8)
