# NAME

maildirsize - print Maildir++ quota usage of a Maildir

# SYNOPSIS

**maildirsize** -u *account* \[*dir*\]

# DESCRIPTION

**maildirsize** scans a Maildir for all emails and calculates the total
storage consumed by the emails. It then prints the quota in Maildir++
specification. If *dir* is omitted, the directory ./Maildir in the home
directory of the user *user* is used. For getting the home directory of
*account*, **maildirsize** uses getpwnam(3) from glibc(7).

# SEE ALSO
[maildir(5)](https://github.com/mbhangui/indimail-mta/wiki/5.maildir),
maildirquota(1)
[maildirmake(1)](https://github.com/mbhangui/indimail-mta/wiki/1.maildirmake),
[deliverquota(8)](https://github.com/mbhangui/indimail-mta/wiki/8.deliverquota),
passwd(5)
getpwnam(3)
