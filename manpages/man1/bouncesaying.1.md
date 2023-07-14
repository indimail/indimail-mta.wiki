# NAME

bouncesaying - perhaps bounce each incoming message

# SYNOPSIS

in **.qmail**: **\|bouncesaying** *error* \[ *program* \[ *arg ...* \]
\]

# DESCRIPTION

**bouncesaying** feeds each new mail message to *program* with the given
arguments. If *program* exits 0, **bouncesaying** prints *error* and
bounces the message.

If *program* exits 111, **bouncesaying** exits 111, so delivery will be
retried later.

If *program* exits anything else (or does not exist), **bouncesaying**
exits 0, so the rest of **.qmail** will be processed as usual.

Note that it is not safe for *program* to fork a child that reads the
message in the background.

If *program* is not supplied, **bouncesaying** always bounces the
message:

       |bouncesaying 'This address no longer accepts mail.'

**WARNING:** If you create a **.qmail** file to enable **bouncesaying**,
make sure to also add a line specifying delivery to your normal mailbox.

# SEE ALSO
[ifaddr(1)](https://github.com/mbhangui/indimail-mta/wiki/ifaddr.1),
[iftocc(1)](https://github.com/mbhangui/indimail-mta/wiki/iftocc.1),
[iftoccfrom(1)](https://github.com/mbhangui/indimail-mta/wiki/iftoccfrom.1),
[condredirect(1)](https://github.com/mbhangui/indimail-mta/wiki/condredirect.1),
[condtomaildir(1)](https://github.com/mbhangui/indimail-mta/wiki/condtomaildir.1),
[dot-qmail(5)](https://github.com/mbhangui/indimail-mta/wiki/dot-qmail.5),
[dot-forward(1)](https://github.com/mbhangui/indimail-mta/wiki/dot-forward.1),
[fastforward(1)](https://github.com/mbhangui/indimail-mta/wiki/fastforward.1),
[forward(1)](https://github.com/mbhangui/indimail-mta/wiki/forward.1),
[printforward(1)](https://github.com/mbhangui/indimail-mta/wiki/printforward.1),
[setforward(1)](https://github.com/mbhangui/indimail-mta/wiki/setforward.1),
[filterto(1)](https://github.com/mbhangui/indimail-mta/wiki/filterto.1),
[except(1)](https://github.com/mbhangui/indimail-mta/wiki/except.1),
[preline(1)](https://github.com/mbhangui/indimail-mta/wiki/preline.1),
[qmail-command(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-command.8),
[qnotify(1)](https://github.com/mbhangui/indimail-mta/wiki/qnotify.1),
[qreceipt(1)](https://github.com/mbhangui/indimail-mta/wiki/qreceipt.1),
[replier(1)](https://github.com/mbhangui/indimail-mta/wiki/replier.1),
[rrforward(1)](https://github.com/mbhangui/indimail-mta/wiki/rrforward.1),
