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
[maildir(5)](https://github.com/indimail/indimail-mta/wiki/maildir.5),
maildirquota(1)
[maildirmake(1)](https://github.com/indimail/indimail-mta/wiki/maildirmake.1),
[deliverquota(8)](https://github.com/indimail/indimail-mta/wiki/deliverquota.8),
passwd(5)
getpwnam(3)
