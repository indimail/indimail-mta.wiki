# NAME

setuidgid - runs another program under a specified account's uid and
gid.

# SYNOPSIS

**setuidgid** \[ **-s** \] \[ **-g** *groups*\] *account* *child*

# DESCRIPTION

*account* is a single argument. *child* consists of one or more
arguments.

**-s**  
Set supplementary group ids

**-g** *groups*  
Set additional group ids from a comma separated list of groups in
*groups*

**setuidgid**(8) sets its uid and gid to *account*'s uid and gid,
removing all supplementary groups. It then runs *child*. If -s option is
specified, **setuidgid** adds all supplementary groups for *account* in
group(5). Additional groups can be supplied using -g option.

**setuidgid**(8) cannot be run by anyone other than root.

# EXIT CODES

**setuidgid**(8) exits 111 if it cannot find a UNIX account named
*account*, if it cannot setgid, if it cannot setgroups, if it cannot
setuid, or if it cannot run *child*. Otherwise its exit code is the same
as that of *child*.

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
group(5)
[envuidgid(8)](https://github.com/mbhangui/indimail-mta/wiki/8.envuidgid),
[envdir(8)](https://github.com/mbhangui/indimail-mta/wiki/8.envdir),
[softlimit(8)](https://github.com/mbhangui/indimail-mta/wiki/8.softlimit),
[setlock(8)](https://github.com/mbhangui/indimail-mta/wiki/8.setlock)
