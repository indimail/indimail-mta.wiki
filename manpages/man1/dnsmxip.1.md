# NAME

dnsmxip - retrieve mail exchanger records for a fqdn

# SYNOPSIS

**dnsmxip** *fqdn*

# DESCRIPTION

**dnsmxip** takes the given *fqdn* as domain name and employs a *MX*
lookup for *fqdn* while evaluating for the retrieved MX host(s) the
respective *AAAA* and *A* address(es).

On output, for each MX *host* its provided *weight* and the respective
*AAAA* and *A* addresses (in perenthesis) are displayed on separate
lines.

# SEE ALSO
[dnscname(1)](https://github.com/mbhangui/indimail-mta/wiki/1.dnscname),
dnsip(1)
[dnsfq(1)](https://github.com/mbhangui/indimail-mta/wiki/1.dnsfq),
[dnsptr(1)](https://github.com/mbhangui/indimail-mta/wiki/1.dnsptr),
dnstxt(1).
