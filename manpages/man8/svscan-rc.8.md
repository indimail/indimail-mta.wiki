# NAME

svscan-rc - run SysV runlevel scripts as a oneshot service under svscan

# SYNOPSIS

**svscan-rc** \[*runlevel*\]

# DESCRIPTION

**svscan-rc** is a minimal implementation of the SysV **rc** runlevel
script runner, intended to run as a oneshot service under **svscan**(8)
and **supervise**(8). It is designed for containers whose **ENTRYPOINT**
starts **svscan** as PID 1, and as a building block for a minimal system
without systemd.

**svscan-rc** does not manage a runlevel on its own and never talks to
**init**(8). It runs the scripts found in the directory
*RCDIR*/rc*runlevel*.d (by default */etc/rc3.d*), exactly once per
invocation, and then exits.

## Runlevel selection

The runlevel is taken from the first of the following that is set:

1.  the command line argument *runlevel*;

2.  the environment variable **RUNLEVEL**;

3.  the built-in default, **3**.

A runlevel is a single character from **0**-9, **S** or **s**. Anything
else is rejected.

## Script selection

The target directory is scanned for entries whose names match
**K***nn***name** or **S***nn***name,** where *nn* is a two-digit
priority. Entries are sorted by name, so the priority decides the order.
Following Debian semantics, the previous runlevel is used to avoid
needlessly restarting services:

- All **K** scripts are run first, with the argument **stop**, but only
  if the previous runlevel directory contains an **S** script of the
  same *name*.

- All **S** scripts are run next, with the argument **start**, but only
  if the previous runlevel directory does *not* contain an **S** script
  of the same *name*.

Scripts are matched by *name*, the part after the letter and the two
digits, so *K20nginx* and *S20nginx* refer to the same service even if
the priority numbers differ between runlevels. Entries that are not
executable are skipped with a message. A script that fails does not
abort the run.

## Previous runlevel

The previous runlevel is determined as follows:

1.  the environment variable **PREVLEVEL**, if set;

2.  otherwise the level recorded in the state file (see **FILES**),
    provided it was written under the current PID 1;

3.  otherwise **N**, meaning "no previous runlevel".

With a previous level of **N** no **K** script is run and every **S**
script is started. This is the situation at boot.

The state file stores the start time of PID 1 next to the level. If PID
1 has been restarted since the file was written, as happens on **docker
restart** where the filesystem persists but all processes are new, the
stored level is ignored and treated as **N**. Without this, a restarted
container would skip every **S** script as "already running". If */proc*
is not available the start time cannot be determined and this protection
is lost.

## Timeouts

Each script is limited to **TIMEOUT** seconds. When the limit is
reached, the script's process group receives **SIGTERM**; if it is still
running after 5 seconds, the group receives **SIGKILL**, and
**svscan-rc** moves on to the next script. Each script runs in its own
process group. A daemon that has detached with **setsid**(2) is outside
that group and survives a timeout. The limit applies to each script
separately, not to the run as a whole. A value of **0** disables the
timeout.

## Environment passed to scripts

Scripts inherit the environment of **svscan-rc**, including
**RUNLEVEL**, **PREVLEVEL** and **TIMEOUT**.

# SERVICE LAYOUT

**svscan-rc** is meant to be installed as an ordinary service directory,
*/service/svscan-rc*, usually created by **minisvc --config=svscan-rc**

    /service/svscan-rc/run                  exec /usr/sbin/svscan-rc
    /service/svscan-rc/oneshot              zero-length file
    /service/svscan-rc/variables/RUNLEVEL   default runlevel, e.g. "3"
    /service/svscan-rc/variables/TIMEOUT    per-script timeout in seconds
    /service/svscan-rc/log/run              logger, e.g. multilog

The *oneshot* file tells the modified **supervise**(8) not to restart
the service after *run* exits, so the runlevel scripts are executed only
once. The supervisor reads the files in *variables* with **envdir**(8)
before executing *run*, which is how **RUNLEVEL** and **TIMEOUT** reach
**svscan-rc**.

# ENVIRONMENT

**RUNLEVEL**  
Runlevel to enter when no argument is given. Default: **3**. Normally
supplied by */service/svscan-rc/variables/RUNLEVEL*.

**PREVLEVEL**  
Previous runlevel (a runlevel character or **N**). If set, the state
file is not consulted. Useful for manual testing: **PREVLEVEL=3
svscan-rc 5**

**TIMEOUT**  
Per-script timeout in seconds, from 0 to 86399. Default: **60**. An
invalid value is reported and the default is used. Normally supplied by
*/service/svscan-rc/variables/TIMEOUT*.

**RCDIR**  
Directory holding the *rc?.d* directories. Default: */etc*. Can be
changed at compile time with **-DRCDIR**.

**RCSTATE**  
Path of the state file. Default: */run/rc.runlevel*. Can be changed at
compile time with **-DRCSTATE**.

# FILES

*/etc/rc*N*.d/*  
Runlevel directories containing **K** and **S** scripts or symbolic
links to scripts in */etc/init.d*.

*/run/rc.runlevel*  
State file recording the last runlevel entered and the start time of PID
1.

*/service/svscan-rc/*  
Service directory for **svscan-rc**.

*/usr/sbin/minisvc*  
Site script that creates the service directory when passing
--config=svscan-rc argument.

# EXIT STATUS

**0**  
The run completed. This is returned even if individual scripts failed or
timed out; their status is reported on standard error.

**1**  
The target directory *rc*N*.d* could not be read.

**2**  
The runlevel or **PREVLEVEL** is invalid.

# DIAGNOSTICS

All messages are written to standard error, prefixed with **rc:**, and
are collected by the service's *log/run* logger. Each script is
announced before it is started, and its exit status, terminating signal
or timeout is reported afterwards.

# EXAMPLES

Enter the default runlevel from the supervised service:

    $ cat /service/svscan-rc/run
    #!/bin/sh
    exec /usr/sbin/svscan-rc

Switch from runlevel 3 to runlevel 5 by hand, stopping services that
exist only in level 3 and starting those that exist only in level 5:

    # PREVLEVEL=3 svscan-rc 5

# NOTES

Daemons started by init scripts that fork into the background are *not*
supervised. Their parent exits, so they are reparented to PID 1.
**svscan**(8) must therefore reap arbitrary children. For a fully
supervised system, prefer **S** scripts that link or enable a service in
*/service* rather than daemonizing.

**svscan-rc** does not halt or reboot the machine. Runlevels 0 and 6
merely run their scripts; a script in those directories must perform the
actual shutdown.

# BUGS

There is no total deadline for a run: the worst case is **TIMEOUT**
multiplied by the number of scripts. Scripts under */etc/rcS.d* are not
sourced, and dependency headers (LSB) are ignored.

# AUTHORS

**svscan-rc** was written by Claude (Anthropic) and Manvendra Bhangui
\<manvendra@indimail.org\>.

# SEE ALSO
[svscan(8)](https://github.com/indimail/indimail-mta/wiki/svscan.8),
[supervise(8)](https://github.com/indimail/indimail-mta/wiki/supervise.8),
[envdir(8)](https://github.com/indimail/indimail-mta/wiki/envdir.8),
[svc(8)](https://github.com/indimail/indimail-mta/wiki/svc.8),
[svstat(8)](https://github.com/indimail/indimail-mta/wiki/svstat.8),
[multilog(8)](https://github.com/indimail/indimail-mta/wiki/multilog.8),
init(8)
runlevel(8)
update-rc.d(8)
setsid(2)
waitpid(2)
