# NAME

svscan - starts and monitors a collection of services

# SYNOPSIS

**svscan** \[ *directory* \]

# DESCRIPTION

**svscan** starts one **supervise**(8) process for each subdirectory of
the current directory, up to a limit of 1000 subdirectories. **svscan**
skips subdirectory names starting with dots. **supervise**(8) must be in
**svscan**'s path. svscan calls **setsid(2)** if the environment
variable **SETSID** is set.

**svscan** optionally starts a pair of **supervise**(8) processes, one
for a subdirectory *s*, one for *s/*log**, with a pipe between them. It
does this if the name *s* is at most 255 bytes long and *s/*log**
exists. **svscan** needs two free descriptors for each pipe. The *log*
supervise process additionally sets argv2 as *s* to easily locate the
process in **ps**(1) output. e.g.

    root    1588    1528  0 May05 ?      00:00:00 supervise qmail-smtpd.25
    root    1589    1528  0 May05 ?      00:00:00 supervise log qmail-smtpd.25

**svscan** is designed to run forever. If it has trouble creating a pipe
or running **supervise**(8), it prints a message to stderr; it will try
again five seconds (or SCANINTERVAL) later.

If the environment variable **AUTOSCAN** is set, every 60 seconds,
**svscan** checks for subdirectories again. If it sees a new
subdirectory, it starts a new **supervise**(8) process. If it sees an
old subdirectory where a **supervise**(8) process has exited, it
restarts the **supervise**(8) process. In the **log** case it reuses the
same pipe so that no data is lost. The default scan interval of 60 secs
can be changed by setting **SCANINTERVAL** environment variable. Set
**SCANINTERVAL** to 0 to disable the automatic scanning of the service
directory completely. You can also send a HUP signal to svscan to force
a directory scan. If running as PID 1, **svscan** will automatically
scan for new subdirectories when any of it's children or any orphaned
process die.

If **svscan** is given a command-line argument *directory*, it switches
to that *directory* when it starts.

**svscan** writes its pid to the file **.svscan.pid** in
/*run*/*svscan*, /*var*/*run*/*svscan* or the directory where it starts
(which ever is found first). It uses this file to prevent multiple
copies of **svscan** to run for the same directory. It also uses the
/proc filesystem to verify if the pid belongs to a process named
**svscan**, by opening the file /*proc*/*pid*/*comm*. **svscan** will
start if the file does not exist, or if pid does not exist, or if the
pid belongs to a non-svscan process. The file **.svscan.pid** is deleted
on SIGTERM. If **DISABLE_RUN** is set, /*run* will not be used.

**svscan** output can be driven through **multilog**. If a directory (or
symlink to a directory) named **/service/.svscan** exists and the
environment variable **SCANLOG** is defined. **svscan**(8) will direct
its stdout and stderr to the supervised service run from the
**/service/.svscan/log** directory. This simplifies **svscan** startup
scripts and eliminates the use of **readproctitle**, which does not work
on some platforms, e.g. FreeBSD 5.1. Redirecting **svscan** output
through **multilog** also provides a much better solution than other
**svscan** startup scripts which direct output exclusively to console,
causing problems to go undetected for a long time.

**svscan** sets environment variable **SERVICEDIR**=*directory*. If
*directory* is omitted than it uses current working directory for the
value of **SERVICEDIR**. For every **supervise** log process it runs,
**svscan** also sets **SV_PWD**=**s** environment variable. **svscan**
also sets PPID for supervise proceses and any initialization command it
runs.

**svscan** can be run with a PID of 1 (init replacement) and reap child
processes. This feature exploited in docker/podman/kubernates
environment. The **INITCMD** environment variable can be used to do
service management. The biggest advantage of **svscan** is its
simplicity. Unlike systemd(1), it is not complex and tied with multiple
pieces of software to make it work. You can also use openrc from Gentoo
to create a decent, simple service manager to start only the processes
that you require.

If **INITCMD** environment variable is defined and set to an empty
string and if */service*/.*svscan*/*run* exists and has the executable
bit set, *run* is executed. **INITCMD** can be set to full path of an
executable or script to override */service*/.*svscan*/*run* If
**WAIT_INITCMD** env variable is set, it will additionally wait for
*run* to exit, before starting the scan of *directory*. Typical use of
**INITCMD** is to mount --bind /etc/indimail/resolv.conf as
/etc/resolv.conf, to redirect all dns resolver requests, to locally
running **dnscache**(8). A typical *run* to exploit **INITCMD** looks
like this

    #!/bin/sh
    /usr/bin/mount --bind /etc/indimail/resolv.conf /etc/resolv.conf
    /usr/bin/mount -l
    if [ $PPID -eq 1 ] ; then
    	openrc indimail
    fi

On most Linux distros, svscan is started using a systemd(1) unit file
/usr/lib/systemd/system/svscan.service. On FreeBSD, it is started using
rc script in /usr/local/etc/rc.d/svscan. On Darwin, it is started by
launchd(8) using /Library/LaunchDaemons/org.indimail.svscan.plist. On
alpine linux, it is started by openrc using /etc/init.d/svscan. In a
container environment, it is the entrypoint and starts as PID 1. The
entrypint is enabled using the **docker-entrypoint**(8) script.

# SEE ALSO
proc(5)
mount(8)
[supervise(8)](https://github.com/mbhangui/indimail-mta/wiki/supervise.8),
[svc(8)](https://github.com/mbhangui/indimail-mta/wiki/svc.8),
[svok(8)](https://github.com/mbhangui/indimail-mta/wiki/svok.8),
[svps(1)](https://github.com/mbhangui/indimail-mta/wiki/svps.1),
[svstat(8)](https://github.com/mbhangui/indimail-mta/wiki/svstat.8),
[svctool(8)](https://github.com/mbhangui/indimail-mta/wiki/svctool.8),
[minisvc(8)](https://github.com/mbhangui/indimail-mta/wiki/minisvc.8),
[svscanboot(8)](https://github.com/mbhangui/indimail-mta/wiki/svscanboot.8),
[readproctitle(8)](https://github.com/mbhangui/indimail-mta/wiki/readproctitle.8),
[fghack(8)](https://github.com/mbhangui/indimail-mta/wiki/fghack.8),
[pgrphack(8)](https://github.com/mbhangui/indimail-mta/wiki/pgrphack.8),
[multilog(8)](https://github.com/mbhangui/indimail-mta/wiki/multilog.8),
[tai64n(8)](https://github.com/mbhangui/indimail-mta/wiki/tai64n.8),
[tai64nlocal(8)](https://github.com/mbhangui/indimail-mta/wiki/tai64nlocal.8),
[setuidgid(8)](https://github.com/mbhangui/indimail-mta/wiki/setuidgid.8),
[envuidgid(8)](https://github.com/mbhangui/indimail-mta/wiki/envuidgid.8),
[envdir(8)](https://github.com/mbhangui/indimail-mta/wiki/envdir.8),
dnscache(8)
[softlimit(8)](https://github.com/mbhangui/indimail-mta/wiki/softlimit.8),
[setlock(8)](https://github.com/mbhangui/indimail-mta/wiki/setlock.8),
[docker-entrypoint(8)](https://github.com/mbhangui/indimail-mta/wiki/docker-entrypoint.8)
http://cr.yp.to/daemontools.html
