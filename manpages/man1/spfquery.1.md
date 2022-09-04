# NAME

spfquery - SPF query tool

# SYNOPSIS

spfquery *sender-ip* *sender-helo/ehlo* *envelope-from* \[ *local_rules*
*best_guess_rules* \]

# DESCRIPTION

**spfquery** is a tool that can be used for checking if a *sender-ip* is
authorized to send emails for the domain in *envelope-from*

# SEE ALSO
[qmail-smtpd(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-smtpd)
