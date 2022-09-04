# NAME

ctrlenv - runs another program with environment modified, according to a
match in control file having key value pairs, where key can be any
address

# SYNOPSIS

**ctrlenv** -f *filename* \[-e *env*\] -a *address* *child*

# DESCRIPTION

*child* consists of one or more arguments.

**ctrlenv** sets environment variable *env* according to the first
matched line for address *address* in the file
*/etc/indimail/control/filename* It then runs *child*.

The matched lines can be in two forms. In the first form, it could be
assignment of multiple environment variables separated by comma.

    addr:envar1=val,envar2=val,envar3=,envar4=val:

If the matched line contains a line starting wth *addr*, the entire
portion of the line following *addr* separated by colon ":" is parsed
for variable assignment statements and environment variables can be set
or unset. **env**=*val* adds an environment variable named **env** with
value *val*. **env=** unsets an environment variable named **env**, if
it exists.

Here **envar1**, **envar2**, **envar4** set to *val* and **envar3** is
unset.

In the second form, it could a value that is assigned to *env*. This is
when *env* is specified in the command line.

    addr:val:

If the matched line contains a line starting wth *addr* whose first word
following *addr* separated by colon ":" is *val*, **ctrlenv** removes an
environment variable named *env* if one exists, and then adds an
environment variable named **env** with value *val*.

if *env* does not exists, **ctrlenv** adds an environment variable named
*env* with value *t*.

If no matched lines are found, **ctrlenv** runs *child* without
modifying any environment variable

if *filename* has a **.cdb** extension, **ctrlenv** will use cdb(3) to
do a match. You can use cdb-database to convert a file to cdb form.

if *filename* has a **.sql** extension, **ctrlenv** will use MySQL table
to do a match. You can use sql-database(8) to convert a file to a table
in MySQL

# EXIT CODES

**ctrlenv** exits 111 if it has trouble reading *filename*, if it runs
out of memory for environment variables, or if it cannot run *child*.
Otherwise its exit code is the same as that of *child*.

# SEE ALSO
[cdb-database(8)](https://github.com/mbhangui/indimail-mta/wiki/8.cdb-database),
[sql-database(8)](https://github.com/mbhangui/indimail-mta/wiki/8.sql-database),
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
[softlimit(8)](https://github.com/mbhangui/indimail-mta/wiki/8.softlimit),
[setlock(8)](https://github.com/mbhangui/indimail-mta/wiki/8.setlock),
[cdb(3)](https://github.com/mbhangui/indimail-mta/wiki/3.cdb),
http://cr.yp.to/daemontools.html
