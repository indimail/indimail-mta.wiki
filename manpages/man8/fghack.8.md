# NAME

fghack - is an anti-backgrounding tool.

# SYNOPSIS

**fghack** *child*

# DESCRIPTION

**fghack** runs *child* with many extra descriptors writing to a pipe.
**fghack** reads and discards any data written to the pipe. After
*child* has exited and the pipe has been closed, **fghack** exits.

# SEE ALSO
[supervise(8)](https://github.com/mbhangui/indimail-mta/wiki/supervise.8),
[svc(8)](https://github.com/mbhangui/indimail-mta/wiki/svc.8),
[svok(8)](https://github.com/mbhangui/indimail-mta/wiki/svok.8),
[svstat(8)](https://github.com/mbhangui/indimail-mta/wiki/svstat.8),
[svscanboot(8)](https://github.com/mbhangui/indimail-mta/wiki/svscanboot.8),
[svscan(8)](https://github.com/mbhangui/indimail-mta/wiki/svscan.8),
[readproctitle(8)](https://github.com/mbhangui/indimail-mta/wiki/readproctitle.8),
[pgrphack(8)](https://github.com/mbhangui/indimail-mta/wiki/pgrphack.8),
[multilog(8)](https://github.com/mbhangui/indimail-mta/wiki/multilog.8),
[tai64n(8)](https://github.com/mbhangui/indimail-mta/wiki/tai64n.8),
[tai64nlocal(8)](https://github.com/mbhangui/indimail-mta/wiki/tai64nlocal.8),
[setuidgid(8)](https://github.com/mbhangui/indimail-mta/wiki/setuidgid.8),
[envuidgid(8)](https://github.com/mbhangui/indimail-mta/wiki/envuidgid.8),
[envdir(8)](https://github.com/mbhangui/indimail-mta/wiki/envdir.8),
[softlimit(8)](https://github.com/mbhangui/indimail-mta/wiki/softlimit.8),
[setlock(8)](https://github.com/mbhangui/indimail-mta/wiki/setlock.8),
