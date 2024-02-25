# NAME

svc - controls services monitored by **supervise(8).**

# SYNOPSIS

**svc** \[ **-udopchaitkx** \] *services*

# DESCRIPTION

*services* consists of any number of arguments, each argument naming a
directory used by **supervise**(8).

**svc** applies all the options to each *service* in turn.

# OPTIONS

**-u**  
Up. If the *service* is not running, start it. If the *service* stops,
restart it.

**-d**  
Down. If the *service* is running, send it a TERM signal and then a CONT
signal. After it stops, do not restart it. If the script shutdown
exists, run shutdown to terminate the service

**-r**  
Restart. If the *service* is running, send it a term signal, then a CONT
signal. After it stops, start it.

**-o**  
Once. If the *service* is not running, start it. Do not restart it if it
stops.

**-p**  
Pause. Send the *service* a STOP signal.

**-c**  
Continue. Send the *service* a CONT signal.

**-h**  
Hangup. Send the *service* a HUP signal.

**-a**  
Alarm. Send the *service* an ALRM signal.

**-i**  
Interrupt. Send the *service* an INT signal.

**-t**  
Terminate. Send the *service* a TERM signal.

**-q**  
Quit. Send the *service* a QUIT signal.

**-1**  
SIGUSR1. Send the *service* a SIGUSR1 signal.

**-2**  
SIGUSR2. Send the *service* a SIGUSR2 signal.

**-k**  
Kill. Send the *service* a KILL signal.

**-G**  
For all options above, the signal will be sent to the entire process
group instead of just the pid of the *service*.

**-x**  
Exit. **supervise**(8) will exit as soon as the *service* is down. If
you use this option on a stable system, you're doing something wrong;
**supervise**(8) is designed to run forever.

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
