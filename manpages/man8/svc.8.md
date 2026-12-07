# NAME

svc - controls services monitored by **supervise**(8).

# SYNOPSIS

**svc** \[ **-udropchaitqUkGwWTx12** \] *services* \[ \[
**-udropchaitqUkGwWTx12** \] *services* ... \]

# DESCRIPTION

*services* consists of any number of arguments, each argument naming a
directory used by **supervise**.

**svc** applies the options to each *service* in turn. Options apply to
the *services* that follow them, up to the next option. An option
appearing after one or more *services* starts a new set of options,
which applies to the *services* after it. Use **--** to mark the end of
options if a service directory begins with a dash.

Examples:

    svc -d /service/a /service/b      stop a and b
    svc -d /service/a -u /service/b   stop a, start b
    svc -d /service/*                 stop all services

# OPTIONS

**-u**  
Up. If the *service* is not running, start it. If the *service* stops,
restart it.

<!-- -->

**-d**  
Down. If the *service* is running, send it a **TERM** signal and then a
**CONT** signal. After it stops, do not restart it. If the script
shutdown exists, run shutdown to terminate the service

<!-- -->

**-r**  
Restart. If the *service* is running, send it a term signal, then a
**CONT** signal. After it stops, start it.

<!-- -->

**-o**  
Once. If the *service* is not running, start it. Do not restart it if it
stops.

<!-- -->

**-p**  
Pause. Send the *service* a **STOP** signal.

<!-- -->

**-c**  
Continue. Send the *service* a **CONT** signal.

<!-- -->

**-h**  
Hangup. Send the *service* a **HUP** signal.

<!-- -->

**-a**  
Alarm. Send the *service* an **ALRM** signal.

<!-- -->

**-i**  
Interrupt. Send the *service* an **INT** signal.

<!-- -->

**-t**  
Terminate. Send the *service* a **TERM** signal.

<!-- -->

**-q**  
Quit. Send the *service* a **QUIT** signal.

<!-- -->

**-1 \| -U**  
Send the *service* a **SIGUSR1** signal.

<!-- -->

**-2**  
Send the *service* a **SIGUSR2** signal.

<!-- -->

**-k**  
Kill. Send the *service* a **KILL** signal.

<!-- -->

**-G**  
For all options above, the signal will be sent to the entire process
group instead of just the pid of the *service*.

<!-- -->

**-s *sleep***  
Artificially delay operation by *sleep* seconds afer operation is
carried out. Default is 1 second. This is to allow any of the above
operation to have completed before any other command to test if service
is up or down. You can specify a value of 0 to disable the delay. The
**-s** has to be specified before any of the above options. A better way
is to use the **-w** / **-W** options. *sleep* can be a floating point
number.

<!-- -->

**-w**  
Wait. **svc**(8) will wait for *service* to be up. **supervise**(8)
opens the named pipe *service*/*up* after executing *service*/*run*.
**svc** opens this named pipe in O_WRONLY mode in blocking mode, thus
making **svc** wait till the named pipe is opened by **supervise**. This
option can be used by any program to wait for a supervised service to be
up. This can also be used by **supervise** to setup inter-dependencies
between services.

<!-- -->

**-W**  
Wait. **svc**(8) will wait for *service* to be down. **supervise**(8)
opens the named pipe *service*/*dn* after sending **TERM** folowed by
**CONT** signal to *service*, when svc -d option is used. **svc** opens
this named pipe in **O_WRONLY** mode in blocking mode, thus making
**svc** wait till the named pipe is opened by **supervise**. This option
can be used by any program to wait for a supervised service to go down.

<!-- -->

**-T *timeout***  
Use *timeout* as timeout when waiting for service to be up or down
(**-w** or **-W** options). The **-T** option has to be specified before
the corresponding **-w** / **-W** option. If *timeout* is not specfied,
**svc** will wait indefinitely.

<!-- -->

**-x**  
Exit. **supervise**(8) will exit as soon as the *service* is down. If
you use this option on a stable system, you're doing something wrong;
**supervise** is designed to run forever.

# RETURN VALUE

**svc** returns

**0**  
if all operations succeeded

**1**  
if it was not able to open *service*/*supervise*/*control*

**2**  
if **supervise** for service *service* is not running

**3**  
for timeout.

The return value cannot be used reliably when **svc** is passed multiple
directories as argument for multiple services. When passing multiple
service arguments, the return value will the return value of the first
failed operation.

# SEE ALSO
[supervise(8)](https://github.com/indimail/indimail-mta/wiki/supervise.8),
[svok(8)](https://github.com/indimail/indimail-mta/wiki/svok.8),
[svps(1)](https://github.com/indimail/indimail-mta/wiki/svps.1),
[svstat(8)](https://github.com/indimail/indimail-mta/wiki/svstat.8),
[svctool(8)](https://github.com/indimail/indimail-mta/wiki/svctool.8),
[minisvc(8)](https://github.com/indimail/indimail-mta/wiki/minisvc.8),
[svscan(8)](https://github.com/indimail/indimail-mta/wiki/svscan.8),
[svscanboot(8)](https://github.com/indimail/indimail-mta/wiki/svscanboot.8),
[readproctitle(8)](https://github.com/indimail/indimail-mta/wiki/readproctitle.8),
[fghack(8)](https://github.com/indimail/indimail-mta/wiki/fghack.8),
[pgrphack(8)](https://github.com/indimail/indimail-mta/wiki/pgrphack.8),
[multilog(8)](https://github.com/indimail/indimail-mta/wiki/multilog.8),
[tai64n(8)](https://github.com/indimail/indimail-mta/wiki/tai64n.8),
[tai64nlocal(8)](https://github.com/indimail/indimail-mta/wiki/tai64nlocal.8),
[setuidgid(8)](https://github.com/indimail/indimail-mta/wiki/setuidgid.8),
[envuidgid(8)](https://github.com/indimail/indimail-mta/wiki/envuidgid.8),
[envdir(8)](https://github.com/indimail/indimail-mta/wiki/envdir.8),
[softlimit(8)](https://github.com/indimail/indimail-mta/wiki/softlimit.8),
[setlock(8)](https://github.com/indimail/indimail-mta/wiki/setlock.8),
http://cr.yp.to/daemontools.html
