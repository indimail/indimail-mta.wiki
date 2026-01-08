# NAME

setlock - runs another program with a file locked.

# SYNOPSIS

**setlock** \[ **-nNxX** \] *fn* *child*

# DESCRIPTION

*fn* is a single argument. *child* consists of one or more arguments.

**setlock** opens *fn* for writing (creating it if it does not exist),
obtains an exclusive lock on it, and runs *child*.

Normally the lock disappears when *child* exits.

Here's the complete story: *child* is given a descriptor for a locked
ofile pointing to the disk file named *fn*. The lock disappears when
this ofile is

15. closed by all the processes that have descriptors for it or

16. explicitly unlocked.

# OPTIONS

**-n**  
No delay. If *fn* is locked by another process, **setlock** gives up.

**-N**  
(Default.) Delay. If *fn* is locked by another process, **setlock**
waits until it can obtain a new lock.

**-x**  
If *fn* cannot be opened (or created) or locked, **setlock** exits zero.

**-X**  
(Default.) If *fn* cannot be opened (or created) or locked, **setlock**
prints an error message and exits nonzero.

# SEE ALSO
[supervise(8)](https://github.com/indimail/indimail-mta/wiki/supervise.8),
[svc(8)](https://github.com/indimail/indimail-mta/wiki/svc.8),
[svok(8)](https://github.com/indimail/indimail-mta/wiki/svok.8),
[svstat(8)](https://github.com/indimail/indimail-mta/wiki/svstat.8),
[svscanboot(8)](https://github.com/indimail/indimail-mta/wiki/svscanboot.8),
[svscan(8)](https://github.com/indimail/indimail-mta/wiki/svscan.8),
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
http://cr.yp.to/daemontools.html
