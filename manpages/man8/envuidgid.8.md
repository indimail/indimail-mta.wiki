# NAME

envuidgid - runs another program with environment variables indicating a
specified account's uid and gid.

# SYNOPSIS

**envuidgid** *account* *child*

# DESCRIPTION

*account* is a single argument. *child* consists of one or more
arguments.

**envuidgid** sets $UID to *account*'s uid and $GID to *account*'s gid.
It then runs *child*.

# EXIT CODES

**envuidgid** exits 111 if it cannot find a UNIX account named
*account*, if it runs out of memory for environment variables, or if it
cannot run *child*. Otherwise its exit code is the same as that of
*child*.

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
[envdir(8)](https://github.com/mbhangui/indimail-mta/wiki/8.envdir),
[softlimit(8)](https://github.com/mbhangui/indimail-mta/wiki/8.softlimit),
[setlock(8)](https://github.com/mbhangui/indimail-mta/wiki/8.setlock),
