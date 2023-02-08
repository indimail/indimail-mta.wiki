# NAME

ctrlenv - runs another program with environment modified, according to a
match in control file having key value pairs, key being any address

# SYNOPSIS

**ctrlenv** \[-c\] -f *filename* \[-e *env*\] -a *address* *child*

# DESCRIPTION

**ctrlenv**(8) supports three formats for *filename*.

-   A plain text file without any extension.

-   A file with .cdb extension. This imples a cdb file created from the
    plain text file using **cdb-database**(8).

-   A file with .sql extension. This implies data to be in MySQL.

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

In the second form, it could a value that is assigned to *env* passed on
the command line with the -**e** option.

    addr:val:

If the matched line contains a line starting wth *addr* whose first word
following *addr* separated by colon ":" is *val*, **ctrlenv** removes an
environment variable named *env* if one exists, and then adds an
environment variable named **env** with value *val*.

if *env* does not exists, **ctrlenv** adds an environment variable named
*env* with value *t*.

If no matched lines are found, **ctrlenv** runs *child* without
modifying any environment variable.

if *filename* has a **.cdb** extension, **ctrlenv** will use **cdb**(3)
to do a match. You can use **cdb-database**(8) to convert a file to cdd
format.

if *filename* has a **.sql** extension, **ctrlenv** will use MySQL table
to do a match. You can use sql-database(8) to convert a file to a table
in MySQL.

if -c option is passed on the command line all existing environment
variables will be cleared before running *child*.

# EXIT CODES

**ctrlenv** exits 111 if it has trouble reading *filename*, if it runs
out of memory for environment variables, or if it cannot run *child*.
Otherwise its exit code is the same as that of *child*.

# SEE ALSO
[cdb-database(8)](https://github.com/mbhangui/indimail-mta/wiki/cdb-database.8),
[sql-database(8)](https://github.com/mbhangui/indimail-mta/wiki/sql-database.8),
[supervise(8)](https://github.com/mbhangui/indimail-mta/wiki/supervise.8),
[svc(8)](https://github.com/mbhangui/indimail-mta/wiki/svc.8),
[svok(8)](https://github.com/mbhangui/indimail-mta/wiki/svok.8),
[svstat(8)](https://github.com/mbhangui/indimail-mta/wiki/svstat.8),
[svscanboot(8)](https://github.com/mbhangui/indimail-mta/wiki/svscanboot.8),
[svscan(8)](https://github.com/mbhangui/indimail-mta/wiki/svscan.8),
[readproctitle(8)](https://github.com/mbhangui/indimail-mta/wiki/readproctitle.8),
[fghack(8)](https://github.com/mbhangui/indimail-mta/wiki/fghack.8),
[pgrphack(8)](https://github.com/mbhangui/indimail-mta/wiki/pgrphack.8),
[multilog(8)](https://github.com/mbhangui/indimail-mta/wiki/multilog.8),
[tai64n(8)](https://github.com/mbhangui/indimail-mta/wiki/tai64n.8),
[tai64nlocal(8)](https://github.com/mbhangui/indimail-mta/wiki/tai64nlocal.8),
[setuidgid(8)](https://github.com/mbhangui/indimail-mta/wiki/setuidgid.8),
[envuidgid(8)](https://github.com/mbhangui/indimail-mta/wiki/envuidgid.8),
[softlimit(8)](https://github.com/mbhangui/indimail-mta/wiki/softlimit.8),
[setlock(8)](https://github.com/mbhangui/indimail-mta/wiki/setlock.8),
[cdb(3)](https://github.com/mbhangui/indimail-mta/wiki/cdb.3),
http://cr.yp.to/daemontools.html
