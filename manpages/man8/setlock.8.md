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
[supervise(8)](https://github.com/mbhangui/indimail-mta/wiki/8.supervise),
[svc(8)](https://github.com/mbhangui/indimail-mta/wiki/8.svc),
[svok(8)](https://github.com/mbhangui/indimail-mta/wiki/8.svok),
[svstat(8)](https://github.com/mbhangui/indimail-mta/wiki/8.svstat),
[svscanboot(8)](https://github.com/mbhangui/indimail-mta/wiki/8.svscanboot),
[svscan(8)](https://github.com/mbhangui/indimail-mta/wiki/8.svscan),
[readproctitle(8)](https://github.com/mbhangui/indimail-mta/wiki/8.readproctitle),
[fghack(8)](https://github.com/mbhangui/indimail-mta/wiki/8.fghack),
[pgrphack(8)](https://github.com/mbhangui/indimail-mta/wiki/8.pgrphack),
[multilog(8)](https://github.com/mbhangui/indimail-mta/wiki/8.multilog),
[tai64n(8)](https://github.com/mbhangui/indimail-mta/wiki/8.tai64n),
[tai64nlocal(8)](https://github.com/mbhangui/indimail-mta/wiki/8.tai64nlocal),
[setuidgid(8)](https://github.com/mbhangui/indimail-mta/wiki/8.setuidgid),
[envuidgid(8)](https://github.com/mbhangui/indimail-mta/wiki/8.envuidgid),
[envdir(8)](https://github.com/mbhangui/indimail-mta/wiki/8.envdir),
[softlimit(8)](https://github.com/mbhangui/indimail-mta/wiki/8.softlimit),
