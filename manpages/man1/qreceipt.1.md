# NAME

qreceipt - respond to delivery notice requests

# SYNOPSIS

in **.qmail**: **\|qreceipt** *youraddress*

# DESCRIPTION

When a mail message arrives with *youraddress* listed in a
**Notice-Requested-Upon-Delivery-To** header field, **qreceipt** sends a
success notice back to the envelope sender.

**WARNING:** If you create a **.qmail** file to enable **qreceipt**,
make sure to also add a line specifying delivery to your normal mailbox.
For example:

         /home/joe/Mailbox


         |qreceipt joe@nowhere.mil

If running as non-root, **qreceipt** uses environment set according to
files in \$HOME/.defaultqueue directory. You can skip
\$HOME/.defaultqueue if **SKIP_LOCAL_ENVIRONMENT** is set. If
**QUEUE_BASE** environment variable is not set, it additionally uses
environment set according to files in /etc/indimail/control/defaultqueue
directory (for any uid).

# SEE ALSO
[dot-qmail(5)](https://github.com/mbhangui/indimail-mta/wiki/dot-qmail.5),
[envelopes(5)](https://github.com/mbhangui/indimail-mta/wiki/envelopes.5),
