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
[setuser_privileges(3)](https://github.com/mbhangui/indimail-mta/wiki/3.setuser_privileges)
