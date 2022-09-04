# NAME

setuser_privileges - set user identity

# SYNTAX

**#include \<setuserid.h>**

int **setuser_privileges**(uid_t *uid*, gid_t *gid*, char\* *user*);

# DESCRIPTION

setuserid_privileges sets the effective user ID to *uid*, effective
group ID to *gid*, supplementary groups of the user *user* to its uid,
gid obtained from passwd(5) and group(5) databases. It uses setuid(2),
setgid(2), setgroups(2), getpwnam(3), getgrent(3).

setuser_privileges returns -1 on failure, 0 on success

# SEE ALSO
setuid(2)
setgid(2)
setgroups(2)
[qgetpwnam(3)](https://github.com/mbhangui/indimail-mta/wiki/3.qgetpwnam),
[qgetpwuid(3)](https://github.com/mbhangui/indimail-mta/wiki/3.qgetpwuid),
qgetpwnam_r(3)
[qgetpwuid_r(3)](https://github.com/mbhangui/indimail-mta/wiki/3.qgetpwuid_r),
[qgetgrnam(3)](https://github.com/mbhangui/indimail-mta/wiki/3.qgetgrnam),
[qgetgrgid(3)](https://github.com/mbhangui/indimail-mta/wiki/3.qgetgrgid),
[qgetgrnam_r(3)](https://github.com/mbhangui/indimail-mta/wiki/3.qgetgrnam_r),
[qgetgrgid_r(3)](https://github.com/mbhangui/indimail-mta/wiki/3.qgetgrgid_r),
[qgetpwent(3)](https://github.com/mbhangui/indimail-mta/wiki/3.qgetpwent),
[qsetpwent(3)](https://github.com/mbhangui/indimail-mta/wiki/3.qsetpwent),
[qendpwent(3)](https://github.com/mbhangui/indimail-mta/wiki/3.qendpwent),
[qgetgrent(3)](https://github.com/mbhangui/indimail-mta/wiki/3.qgetgrent),
[qsetgrent(3)](https://github.com/mbhangui/indimail-mta/wiki/3.qsetgrent),
[qendgrent(3)](https://github.com/mbhangui/indimail-mta/wiki/3.qendgrent),
[grpscan(3)](https://github.com/mbhangui/indimail-mta/wiki/3.grpscan),
[grpscan(3)](https://github.com/mbhangui/indimail-mta/wiki/3.grpscan),
[setuserid(3)](https://github.com/mbhangui/indimail-mta/wiki/3.setuserid),
