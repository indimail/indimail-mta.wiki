# NAME

preline - prepend lines to message

# SYNOPSIS

in **.qmail*ext***: **\| preline *command***

# DESCRIPTION

**preline** feeds each incoming mail message through *command*. At the
top of each message it inserts a UUCP-style **From\_** line, a
**Return-Path** line, and a **Delivered-To** line.

**preline** is useful for **procmail** and ELM's **filter**, which do
not understand the **qmail-command** environment variables.

# OPTIONS

**-d**  
Do not include the **Delivered-To** line. You should use this option
when the recipient of the incoming mail message is actually under remote
control, but was sent here through the control file **virtualdomains**
for manual routing.

**-e**  
Do not include the **QQEH** contents.

<!-- -->

**-f**  
Do not include the **From\_** line. You should use this option except
for *command*s that create *mbox* files.

<!-- -->

**-r**  
Do not include the **Return-Path** line.

# SEE ALSO
[mbox(5)](https://github.com/indimail/indimail-mta/wiki/mbox.5),
[ifaddr(1)](https://github.com/indimail/indimail-mta/wiki/ifaddr.1),
[iftocc(1)](https://github.com/indimail/indimail-mta/wiki/iftocc.1),
[iftoccfrom(1)](https://github.com/indimail/indimail-mta/wiki/iftoccfrom.1),
[bouncesaying(1)](https://github.com/indimail/indimail-mta/wiki/bouncesaying.1),
[condredirect(1)](https://github.com/indimail/indimail-mta/wiki/condredirect.1),
[condtomaildir(1)](https://github.com/indimail/indimail-mta/wiki/condtomaildir.1),
[dot-qmail(5)](https://github.com/indimail/indimail-mta/wiki/dot-qmail.5),
[dot-forward(1)](https://github.com/indimail/indimail-mta/wiki/dot-forward.1),
[fastforward(1)](https://github.com/indimail/indimail-mta/wiki/fastforward.1),
[forward(1)](https://github.com/indimail/indimail-mta/wiki/forward.1),
[printforward(1)](https://github.com/indimail/indimail-mta/wiki/printforward.1),
[setforward(1)](https://github.com/indimail/indimail-mta/wiki/setforward.1),
[filterto(1)](https://github.com/indimail/indimail-mta/wiki/filterto.1),
[except(1)](https://github.com/indimail/indimail-mta/wiki/except.1),
[qmail-command(8)](https://github.com/indimail/indimail-mta/wiki/qmail-command.8),
[qnotify(1)](https://github.com/indimail/indimail-mta/wiki/qnotify.1),
[qreceipt(1)](https://github.com/indimail/indimail-mta/wiki/qreceipt.1),
[replier(1)](https://github.com/indimail/indimail-mta/wiki/replier.1),
[rrforward(1)](https://github.com/indimail/indimail-mta/wiki/rrforward.1)
