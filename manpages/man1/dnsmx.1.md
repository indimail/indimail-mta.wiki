# NAME

dnsmx - prints the MX records of fqdn

# SYNOPSIS

**dnsmx** *fqdn*

# DESCRIPTION

**dnsmx** prints the MX records of *fqdn*. If there are no MX records,
**dnsmx** prints an artificial MX record, simulating the behavior of
MTAs.

Normally **dnsmx** exits 0. If **dnsmx** encounters a temporary problem
that prevents it from determining the list of MX records, it prints an
error message and exits 111. It also exits 111 if it is not able to
write the ip address to descriptor 1.

# SEE ALSO
[dnsip(1)](https://github.com/mbhangui/indimail-mta/wiki/dnsip.1),
[dnsname(1)](https://github.com/mbhangui/indimail-mta/wiki/dnsname.1),
[dnsipq(1)](https://github.com/mbhangui/indimail-mta/wiki/dnsipq.1),
[dnstxt(1)](https://github.com/mbhangui/indimail-mta/wiki/dnstxt.1),
[dnsqr(1)](https://github.com/mbhangui/indimail-mta/wiki/dnsqr.1),
[dnsq(1)](https://github.com/mbhangui/indimail-mta/wiki/dnsq.1),
[dnstrace(1)](https://github.com/mbhangui/indimail-mta/wiki/dnstrace.1)
http://cr.yp.to/djbdns.html
