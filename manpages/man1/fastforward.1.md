# NAME

fastforward - forward mail according to a cdb database

# SYNOPSIS

in **.qmail-default**: **\| fastforward** \[ **-nNpPdD** \] *cdb*

# DESCRIPTION

**fastforward** forwards each incoming message according to instructions
in *cdb* created by **setforward**.

If there is no forwarding instruction in *cdb* for the incoming
recipient address, **fastforward** will bounce the message.

You can override **.qmail-default** with a specific
**.qmail-*recipient***; see **dot-qmail**(5).

Warning to system administrators: Messages do not reach
**~alias/.qmail-default** unless they are controlled by the **alias**
user. See **qmail-getpw**(8).

If running as non-root, **fast-forward** uses environment set according
to files in \$HOME/.defaultqueue directory. You can skip
\$HOME/.defaultqueue if **SKIP_LOCAL_ENVIRONMENT** is set. If
**QUEUE_BASE** environment variable is not set, it additionally uses
environment set according to files in /etc/indimail/control/defaultqueue
directory (for any uid).

**SECURITY WARNING:** If *cdb* includes instructions pointing to a
mailing list owned by another user, that user gains some amount of
control over **fastforward**'s behavior. In particular, he can force
**fastforward** to open any file that you can access, and to read any
world-readable file that you own, even if the file is in a
world-inaccessible directory.

# OPTIONS

**-n**  
No delivery. **fastforward** will print a description of its actions,
but will not actually read or forward a message.

**-N**  
(Default.) Forward a message as usual.

**-p**  
Pass through. If **fastforward** does not find the recipient in *cdb*,
it exits 0, giving the message to further commands in
**.qmail-default**. If **fastforward** finds the recipient, it forwards
the message and exits 99, so that further commands are skipped.

**-P**  
(Default.) Do not pass through. If **fastforward** finds the recipient,
it forwards the message and exits 0. Otherwise it bounces the message.

**-d**  
Use **\$DEFAULT@\$HOST** as the recipient address, or **\$EXT@\$HOST**
if **\$DEFAULT** is not set.

**-D**  
(Default.) Use **\$RECIPIENT** as the recipient address.

# SEE ALSO
[uenv(1)](https://github.com/indimail/indimail-mta/wiki/uenv.1),
[envdir(8)](https://github.com/indimail/indimail-mta/wiki/envdir.8),
[ifaddr(1)](https://github.com/indimail/indimail-mta/wiki/ifaddr.1),
[iftocc(1)](https://github.com/indimail/indimail-mta/wiki/iftocc.1),
[iftoccfrom(1)](https://github.com/indimail/indimail-mta/wiki/iftoccfrom.1),
[bouncesaying(1)](https://github.com/indimail/indimail-mta/wiki/bouncesaying.1),
[condredirect(1)](https://github.com/indimail/indimail-mta/wiki/condredirect.1),
[condtomaildir(1)](https://github.com/indimail/indimail-mta/wiki/condtomaildir.1),
newaliases(1)
[printforward(1)](https://github.com/indimail/indimail-mta/wiki/printforward.1),
[dot-forward(1)](https://github.com/indimail/indimail-mta/wiki/dot-forward.1),
[fastforward(1)](https://github.com/indimail/indimail-mta/wiki/fastforward.1),
[printforward(1)](https://github.com/indimail/indimail-mta/wiki/printforward.1),
[setforward(1)](https://github.com/indimail/indimail-mta/wiki/setforward.1),
[forward(1)](https://github.com/indimail/indimail-mta/wiki/forward.1),
[filterto(1)](https://github.com/indimail/indimail-mta/wiki/filterto.1),
[except(1)](https://github.com/indimail/indimail-mta/wiki/except.1),
[preline(1)](https://github.com/indimail/indimail-mta/wiki/preline.1),
[qnotify(1)](https://github.com/indimail/indimail-mta/wiki/qnotify.1),
[qreceipt(1)](https://github.com/indimail/indimail-mta/wiki/qreceipt.1),
[replier(1)](https://github.com/indimail/indimail-mta/wiki/replier.1),
[dot-qmail(5)](https://github.com/indimail/indimail-mta/wiki/dot-qmail.5),
[qmail-command(8)](https://github.com/indimail/indimail-mta/wiki/qmail-command.8),
rrforward(1).
[qmail-local(8)](https://github.com/indimail/indimail-mta/wiki/qmail-local.8),
[qmail-getpw(8)](https://github.com/indimail/indimail-mta/wiki/qmail-getpw.8),
