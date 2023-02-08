# NAME

spfquery - SPF query tool

# SYNOPSIS

spfquery *sender-ip* *sender-helo/ehlo* *envelope-from* \[ *local_rules*
*guess_rules* *spfexp* \]

# DESCRIPTION

**spfquery** is a tool that can be used for checking if a *sender-ip* is
authorized to send emails for the domain in *envelope-from*

# OPTIONS

*sender-ip*  
The IP address to verify if it is authorized to send emails for domain
specfied in *envelope-from*.

*sender-helo*  
Substitute the domain used in the most recent SMTP HELO or EHLO with
*sender-helo* in case there is a SPF expansion

*envelope-from*  
Use domain from *envelope_from*

*local_rules*  
Rules that are executed before the real SPF rules for a domain would
fail (fail, softfail, neutral). This can be used to always allow certain
machines to send certain mails.

*guess_rules*  
SPF rules that will be checked if a sender domain doesn't have a SPF
record. The local spfrules are always executed afterwards.

*spfexp*  
Use spfexp as explanation in case of a reject

# SEE ALSO
[qmail-smtpd(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-smtpd.8)
