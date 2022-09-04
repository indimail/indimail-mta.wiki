# NAME

vmoddomain - Modify delivery instruction for a virtual domain or set
domain limits

# SYNOPSYS

**vmoddomain** \[ *options* \] *virtual_domain*

# DESCRIPTION

**vmoddomain** modifies delivery instructions for a virtual domain by
modifying **.qmail-default**. **vmoddomain** has the setuid bit set and
runs with the *virtual_domain's* uid. **vmoddomain** can also be used to
set domain limits when using the -**l** option.

# OPTIONS

*virtual_domain* is mandatory. Rest are optional.

**-v**  
verbose

**-l** *0* \| *1*  
Set domain limit. 0 to turn off, 1 to turn on.

**-f** *0* \| *1*  
Sets the domain with VFILTER capability. 0 to turn off, 1 to turn on.

**-h** *handler*  
Sets the handler for delivery instruction for non-existing local users.
The handler can be one of the following values

  
The keyword 'delete' - Any mail addressed to a non-existing user gets
deleted.

\[step\]  
The keyword 'bounce-no-mailbox' - Any mail addressed to a non-existing
user gets bounced to the sender.

\[step\]  
Maildir – A full path to a Maildir (e.g. /home/manny/Maildir/). - Mails
for non-existing users get stored in a Maildir

\[step\]  
Email Address - Any mail addressed to a non-existing user gets forwarded
to an email address.

\[step\]  
IP Address – An IP address in SMTPROUTE specification (e.g.
indimail.org:192.168.2.1:25) - The mail gets redirected to another
server which has the user.

<!-- -->

    Example Usage

    vmoddomain -f 1 bounce-no-mailbox example.com

# RETURN VALUE

0 if all steps were successful, non-zero otherwise. If any of the steps
fail, a diagnostic message is printed.

# SEE ALSO
[vadddomain(1)](https://github.com/mbhangui/indimail-mta/wiki/1.vadddomain),
[vadduser(1)](https://github.com/mbhangui/indimail-mta/wiki/1.vadduser),
[vdeldomain(1)](https://github.com/mbhangui/indimail-mta/wiki/1.vdeldomain),
[vdominfo(1)](https://github.com/mbhangui/indimail-mta/wiki/1.vdominfo),
[vdelivermail(8)](https://github.com/mbhangui/indimail-mta/wiki/8.vdelivermail),
