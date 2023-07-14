# NAME

iftoccfrom - check if recipient is listed in To, CC or From field in a
message

# SYNOPSIS

**iftoccfrom** \[ *addr ...* \] where *addr* is an email address

# DESCRIPTION

**iftoccfrom** reads an 822-format message from standard input and exits
0 if \$RECIPIENT is listed in a To, Cc, or From field, and exits 100
otherwise. If one or more addr is present, then **iftoccfrom** ignores
\$RECIPIENT, and uses each *addr* instead.

If it encounters a temporary error while reading input, **iftoccfrom**
exits 111.

For example, the .qmail line

\| condtomaildir dir iftoccfrom afriend

writes correspondence with afriend to dir.

# SEE ALSO
[ifaddr(1)](https://github.com/mbhangui/indimail-mta/wiki/ifaddr.1),
[iftocc(1)](https://github.com/mbhangui/indimail-mta/wiki/iftocc.1),
[bouncesaying(1)](https://github.com/mbhangui/indimail-mta/wiki/bouncesaying.1),
[condredirect(1)](https://github.com/mbhangui/indimail-mta/wiki/condredirect.1),
[condtomaildir(1)](https://github.com/mbhangui/indimail-mta/wiki/condtomaildir.1),
[dot-qmail(5)](https://github.com/mbhangui/indimail-mta/wiki/dot-qmail.5),
[filterto(1)](https://github.com/mbhangui/indimail-mta/wiki/filterto.1),
[except(1)](https://github.com/mbhangui/indimail-mta/wiki/except.1),
[dot-forward(1)](https://github.com/mbhangui/indimail-mta/wiki/dot-forward.1),
[fastforward(1)](https://github.com/mbhangui/indimail-mta/wiki/fastforward.1),
[forward(1)](https://github.com/mbhangui/indimail-mta/wiki/forward.1),
[printforward(1)](https://github.com/mbhangui/indimail-mta/wiki/printforward.1),
[setforward(1)](https://github.com/mbhangui/indimail-mta/wiki/setforward.1),
[preline(1)](https://github.com/mbhangui/indimail-mta/wiki/preline.1),
[qmail-command(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-command.8),
[qnotify(1)](https://github.com/mbhangui/indimail-mta/wiki/qnotify.1),
[qreceipt(1)](https://github.com/mbhangui/indimail-mta/wiki/qreceipt.1),
[replier(1)](https://github.com/mbhangui/indimail-mta/wiki/replier.1),
[rrforward(1)](https://github.com/mbhangui/indimail-mta/wiki/rrforward.1),
