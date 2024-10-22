# NAME

supervise - starts and monitors a service.

# SYNOPSIS

**supervise** *s* \[*parent_ident*\]

# DESCRIPTION

**supervise**(8) switches to the directory named *s* and starts ./init
if it exists. In case ./init exits with non-zero status, it pauses for
60 seconds before restarting ./init. The pause is required so that
supervise doesn't loop too quickly consuming high usage of the CPU. *s*
has to be relative to the current working directory and cannot start
with the dot (**.**) or the slash (**/**) character. *parent_ident* is
passed as a command line argument by **svscan**(8) when starting
supervise log process when *s*/*log* exists. This is useful when listing
supervised log processes using the **ps**(1) command.

After ./init exits with zero exit status, **supervise** starts ./run. It
restarts ./run if ./run exits. In case ./run exits with non-zero status,
it pauses for a second after restarting ./run. The sleep avoids
supervise from looping quickly when ./run has a problem. **supervise**
expects ./run to remain in the foreground. Sometimes daemon fork
themselves into background, which some consider bad software design. If
you want to monitor such a daemon, set the sticky bit on ./run. This
makes **supervise** go into **subreaper** mode using **prctl**(2)
**PR_SET_CHILD_SUBREAPER** on Linux or **procctl**(2)
**PROC_REAP_ACQUIRE** on FreeBSD. In subpreaper mode or when the
environment variable **SETPGID** is set, ./run will have it's process
Group ID set to the value of it's PID. Setting the process Group ID is
required to monitor ./run reliably when ./run has a command which double
forks (forks in the background). It is also required in such cases to
make **svc**(8) command operate and control **supervise** reliably for
such double forked daemon/commands in ./run. The script *./run* is
passed two command line arguments with *s* as argv\[1\] and *how* as
argv\[2\].

| how Description                                                  |     |
|:-----------------------------------------------------------------|:----|
| abnormal startup When ./run exits on its own                     |     |
| system failure When supervise is unable to fork to execute ./run |     |
| manual restart When svc -u or -r is used to start the service    |     |
| one-time startup When svc -o is used to start the service        |     |
| auto startup Normal startup after supervise is run by svscan or  |     |
| manually                                                         |     |

If the file *s*/down exists, **supervise**(8) does not start ./run
immediately. You can use **svc**(8) to start ./run or to give other
commands to **supervise**(8). **supervise** uses
*s*/*supervise*/*control* fifo to read these commands.

On receipt of **SIGTERM**, **supervise** sends **SIGTERM** followed by
**SIGCONT** to its child. It uses **killpg**(3) to send the signal if
runnning in supreaper mode or when **SETPGID** environment variable is
set. It uses **kill**(2) to send signals when not running in subreaper
mod and when **SETPGID** environment variable is not set. **supervise**
requires two **SIGTERM** signals to get terminated when running as a
logger and when started by **svscan**(8) running as PID 1.

if the file *s*/shutdown exists **supervise**(8) executes *shutdown*
when asked to exit. *s* is passed as the first argument and the pid of
the process that exited is passed as the second argument to *shutdown*.

if the file *s*/alert exists **supervise**(8) executes *alert* whenever
run exits. *s* is passed as the first argument, the pid of the process
that exited is passed as the second argument, the exit value or signal
(if killed by signal) is passed as the third argument to *alert*. The
fourth argument is either of the strings *exited* or *stopped* /
*signalled*.

If the directory *run*/*svscan* exists, **supervise**(8) creates the
directory *s*/*supervise* in *run*/*svscan* where *run* is either /run
or /var/run tmpfs filesystem (depending on your operating system). The
directory *run*/*svscan* is created by **svscan**(8) when
**DISABLE_RUN** isn't set. **supervise**(8) maintains status information
in a binary format in the directory *s*/*supervise*. The directory *s*
must be writable to **supervise**(8). The status information can be read
by **svstat**(8).

**supervise**(8) may exit immediately after startup if it cannot find
the files it needs in *s* or if another copy of **supervise**(8) is
already running in *s*. Once **supervise**(8) is successfully running,
it will not exit unless it is killed or specifically asked to exit. On a
successful startup **supervise**(8) opens the fifo *s*/*supervise*/*ok*
in O_RDONLY\|O_NDELAY mode. You can use **svok**(8) to check whether
**supervise**(8) is successfully running. You can use **svscan**(8) to
reliably start a collection of **supervise**(8) processes. **svscan**
mirrors the service directory in */run* or */var/run* directory
(whichever is found first). So /run/*s* will be analogous to
/service/*s*. When started by **svscan**, error messages printed by
**supervise**(8) will go the standard error output of **svscan**(8)
process.

**supervise**(8) can wait for another service by having a file named
*s*/*wait*. This file has two lines. The first line is time *t* in
seconds and the second line is service name *w*. *w* refers to the
service which service *s* should wait *t* secs after service *w* starts
up. The amount of time *t* is limited to a max of 32767 secs. Any value
above this value will be limited to 60 secs. The wait for another
service is implemented by opening *s*/*supervise*/*up* in write mode.

*supervise*(8) opens *s*/*supervise*/*up* in read mode just after it
executes ./run. Hence, if service *w* is up, write on
*w*/*supervise*/*up* returns immediately. If service *w* is down, the
write will block until *w* is up and running. If service *w* doesn't
have **supervise** running, **supervise** will wait for 60 seconds
before opening the file *w*/*supervise*/*up* again in read mode. The
default value of 60 seconds gets overriden by the **SCANINTERVAL**
environment variable used by **svscan**(8). If service *w* doesn't
exist, *s*/*wait* will be ignored.

*supervise*(8) opens *s*/*supervise*/*dn* in read mode when asked to
bring down a service using **svc** (-d or -r option). It opens this
named pipe after issuing the TERM, CONT signal to the service. Hence, if
service*w* is down, write on *w*/*supervise*/*dn* returns immediately.
if service *w* is up, the write will block until *w* is down.

**supervise**(8) creates the following FIFOs for with O_RDONLY\|O_NDELAY
mode. See open(2) for description of O_RDONLY, O_NDELAY

- *s*/*supervise*/*control* - for reading commands from clients like
  **svc**(8).

- *s*/*supervise*/*ok* - clients can open this in write mode (O_WRONLY)
  to test if **supervise**(8) is running in *s*. If write returns, it
  means **supervise**(8) is running.

- *s*/*supervise*/*up* - clients can open this in write mode (O_WRONLY)
  to test if service *s* is up. Any client that opens this fifo in
  O_WRONLY mode, will block until the service *s* is up. If write
  returns, it means service *s* has executed *s*/*run*. **svc**(8) is
  one such client (-w option) that can be used to check if a service is
  up.

- *s*/*supervise*/*dn* - clients can open this in write mode to test if
  service *s* is down. This works like exactly like
  *s*/*supervise*/*up*. **svc**(8) (-W option) can be used to check if a
  service is down.

**supervise** logs informational, warning and error messages to
descriptor 2. Informational messages can be turned on by setting the
environment variable **VERBOSE**. Warning messages can be turned off by
setting the environment variable **SILENT**. If you are using **svscan**
for service startup (as setup for indimail-mta), you can set environment
variables for **supervise** in */service/.svscan/variables* directory.

# SEE ALSO
[svc(8)](https://github.com/indimail/indimail-mta/wiki/svc.8),
[svok(8)](https://github.com/indimail/indimail-mta/wiki/svok.8),
[svstat(8)](https://github.com/indimail/indimail-mta/wiki/svstat.8),
[svps(1)](https://github.com/indimail/indimail-mta/wiki/svps.1),
[svscanboot(8)](https://github.com/indimail/indimail-mta/wiki/svscanboot.8),
[svscan(8)](https://github.com/indimail/indimail-mta/wiki/svscan.8),
[svctool(8)](https://github.com/indimail/indimail-mta/wiki/svctool.8),
[minisvc(8)](https://github.com/indimail/indimail-mta/wiki/minisvc.8),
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
open(2)
