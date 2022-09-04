# NAME

setuserid - set user identity

# SYNTAX

**#include \<setuserid.h>**

int **setuserid**(char\* *user*);

# DESCRIPTION

setuserid sets the effective user ID, effective group ID, supplementary
groups of the user *user* from uid, gid, supplementary ids from
passwd(5), group(5) database. It uses setuid(2), setgid(2), setgroups,
getpwnam(3), getgrent(3).

setuserid returns -1 on failure, 0 on success

# SEE ALSO
setuid(2)
setgid(2)
setgroups(2)
[qgetpwnam(3)](https://github.com/mbhangui/indimail-mta/wiki/qgetpwnam.3),
[qgetpwuid(3)](https://github.com/mbhangui/indimail-mta/wiki/qgetpwuid.3),
qgetpwnam_r(3)
[qgetpwuid_r(3)](https://github.com/mbhangui/indimail-mta/wiki/qgetpwuid_r.3),
[qgetgrnam(3)](https://github.com/mbhangui/indimail-mta/wiki/qgetgrnam.3),
[qgetgrgid(3)](https://github.com/mbhangui/indimail-mta/wiki/qgetgrgid.3),
[qgetgrnam_r(3)](https://github.com/mbhangui/indimail-mta/wiki/qgetgrnam_r.3),
[qgetgrgid_r(3)](https://github.com/mbhangui/indimail-mta/wiki/qgetgrgid_r.3),
[qgetpwent(3)](https://github.com/mbhangui/indimail-mta/wiki/qgetpwent.3),
[qsetpwent(3)](https://github.com/mbhangui/indimail-mta/wiki/qsetpwent.3),
[qendpwent(3)](https://github.com/mbhangui/indimail-mta/wiki/qendpwent.3),
[qgetgrent(3)](https://github.com/mbhangui/indimail-mta/wiki/qgetgrent.3),
[qsetgrent(3)](https://github.com/mbhangui/indimail-mta/wiki/qsetgrent.3),
[qendgrent(3)](https://github.com/mbhangui/indimail-mta/wiki/qendgrent.3),
[grpscan(3)](https://github.com/mbhangui/indimail-mta/wiki/grpscan.3),
[setuser_privileges(3)](https://github.com/mbhangui/indimail-mta/wiki/setuser_privileges.3)
