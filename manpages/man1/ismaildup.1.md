# NAME

ismaildup - Duplicate Email eliminator

# SYNOPSYS

**ismaildup** *dir* *cmd* \[*args*\]

# DESCRIPTION

**ismaildup** takes email on stdin. It exits with status 0 if the email
is duplicate (received previously) in a given time interval (default 15
minutes). It executes the command *cmd* with arguments *args* if the
email is not duplicate.

You can put the following in .qmail file to eliminate duplicates

       |ismaildup /var/indimail/bin/maildirdeliver /home/manny/Maildir

You need to set the environment variables **MAKESEEKABLE**,
**ELIMINATE_DUPS** to turn on the duplicate elimination logic. The time
interval in seconds (default 900 seconds) within which the duplicates
are checked can be set by the **DUPLICATE_INTERVAL** environment
variable.

# SEE ALSO
[vdelivermail(8)](https://github.com/mbhangui/indimail-mta/wiki/vdelivermail.8)
