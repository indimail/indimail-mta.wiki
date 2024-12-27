# NAME

dot-forward - read a dot-forward file under qmail

# SYNOPSIS

in **~/.qmail**: **\| dot-forward** \[ **-nN** \] *file ...*

# OVERVIEW

**dot-forward** forwards incoming messages according to sendmail-style
instructions in *file*, if *file* exists. Normally *file* is
**.forward**.

**WARNING:** If you create a **.qmail** file to enable **dot-forward**,
make sure to add a second line specifying delivery to your normal
mailbox. For example:

       |dot-forward .forward


       ./Mailbox

If running as non-root, **dot-forward** uses environment set according
to files in \$HOME/.defaultqueue directory. You can skip
\$HOME/.defaultqueue if **SKIP_LOCAL_ENVIRONMENT** is set. If
**QUEUE_BASE** environment variable is not set, it additionally uses
environment set according to files in /etc/indimail/control/defaultqueue
directory (for any uid).

**COMPATIBILITY WARNING:** **dot-forward** does not support
**:include:** or mbox deliveries. You can use the delivery mechanism
described in **dot-qmail**(5) instead.

# OPTIONS

**-N**  
(Default.) Read and forward a message.

**-n**  
Parse *file* and print the forwarding instructions in it, one per line;
do not follow the instructions. You can use this option from the command
line to see how your **.forward** file will be interpreted:

       dot-forward -n .forward

# FILE HANDLING

When a message arrives, **dot-forward** opens *file* and handles it as
discussed below. It exits 99, so **qmail-local** will ignore further
instructions in **.qmail**. Exception: If *file* specifies delivery
directly to you, **dot-forward** exits 0, so **qmail-local** will read
further instructions in **.qmail**.

If *file* does not exist, **dot-forward** exits 0. You can list several
*file*s; then **dot-forward** will try each one in turn, using the first
one that exists, or exiting 0 if none exist.

**COMPATIBILITY WARNING:** **dot-forward** treats an empty *file* as if
it did not exist. Versions of sendmail before V8 would throw away the
incoming message.

**COMPATIBILITY WARNING:** If **dot-forward** encounters a temporary
error opening *file*, it exits 111, so that **qmail-local** will try
again later. sendmail assumes incorrectly that *file* does not exist.

**COMPATIBILITY WARNING:** *file* must be readable by **dot-forward**,
which is normally running as the user. sendmail places different
constraints on its **.forward** permissions, since it is normally
running as root.

# FORWARDING

Normally *file* contains an address. **dot-forward** forwards the
message to that address.

The address is parsed as if it were in an RFC 822 message header.
Parenthesized comments and bracketed addresses are permitted:

       bob (Bob, the postmaster) @heaven.af.mil

Addresses with special characters must be quoted:

       "spaced out mailbox"@heaven.af.mil

Address groups are not permitted.

*file* can contain any number of lines, each line containing any number
of addresses. **dot-forward** forwards the message to each address:

       bob, fred, susan


       Joe Shmoe <shmoe@heaven.af.mil>

An address without a fully qualified domain name is handled as described
in **qmail-header**(5). Exception: Certain addresses without domain
names are handled specially, as described below.

# DIRECT DELIVERY

If an address does not contain a domain name, and matches the
environment variable **\$USER** (without regard to case), it specifies
delivery directly to you.

If an address matches **\$USER@\$HOST** (without regard to case), it
specifies delivery directly to you.

**COMPATIBILITY WARNING:** sendmail's handling of quotes and backslashes
violates RFC 821 and RFC 822, and is not supported by **dot-forward**.
**dot-forward** treats **\joe** the same way as **joe**. The
**dot-qmail** delivery mechanism lets each user manage several
addresses, so there is no need for a special syntax to get around
forwarding.

# COMMANDS

If an address does not contain a domain name, and begins with a vertical
bar, **dot-forward** takes the rest of the address as a command to run:

       bob, "|vacation bob"

**dot-forward** feeds the message to the command, preceded by the
environment variables **\$UFLINE**, **\$RPLINE**, and **\$DTLINE**.

**COMPATIBILITY WARNING:** Internet addresses can legitimately start
with a slash or vertical bar. **dot-forward** treats anything with an
unquoted @ as an address. sendmail appears to have various problems
coping with these addresses, and with commands that contain @ signs.

# COMMENTS

Any line in *file* that begins with \# is ignored:

       # this is a comment

**COMPATIBILITY WARNING:** Versions of sendmail before V8 did not allow
comments in **.forward** files.

# SEE ALSO
[uenv(1)](https://github.com/indimail/indimail-mta/wiki/uenv.1),
[envdir(8)](https://github.com/indimail/indimail-mta/wiki/envdir.8),
[ifaddr(1)](https://github.com/indimail/indimail-mta/wiki/ifaddr.1),
[iftocc(1)](https://github.com/indimail/indimail-mta/wiki/iftocc.1),
[iftoccfrom(1)](https://github.com/indimail/indimail-mta/wiki/iftoccfrom.1),
[bouncesaying(1)](https://github.com/indimail/indimail-mta/wiki/bouncesaying.1),
[condredirect(1)](https://github.com/indimail/indimail-mta/wiki/condredirect.1),
[condtomaildir(1)](https://github.com/indimail/indimail-mta/wiki/condtomaildir.1),
[dot-qmail(5)](https://github.com/indimail/indimail-mta/wiki/dot-qmail.5),
[filterto(1)](https://github.com/indimail/indimail-mta/wiki/filterto.1),
[except(1)](https://github.com/indimail/indimail-mta/wiki/except.1),
[fastforward(1)](https://github.com/indimail/indimail-mta/wiki/fastforward.1),
[forward(1)](https://github.com/indimail/indimail-mta/wiki/forward.1),
[printforward(1)](https://github.com/indimail/indimail-mta/wiki/printforward.1),
[setforward(1)](https://github.com/indimail/indimail-mta/wiki/setforward.1),
[preline(1)](https://github.com/indimail/indimail-mta/wiki/preline.1),
[qmail-command(8)](https://github.com/indimail/indimail-mta/wiki/qmail-command.8),
[qnotify(1)](https://github.com/indimail/indimail-mta/wiki/qnotify.1),
[qreceipt(1)](https://github.com/indimail/indimail-mta/wiki/qreceipt.1),
[replier(1)](https://github.com/indimail/indimail-mta/wiki/replier.1),
[rrforward(1)](https://github.com/indimail/indimail-mta/wiki/rrforward.1),
[qmail-header(5)](https://github.com/indimail/indimail-mta/wiki/qmail-header.5)
