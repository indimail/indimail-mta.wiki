# NAME

dnsfq - retrieve AAAA and A records for a fqdn

# SYNOPSIS

**dnsfq** *fqdn*

# DESCRIPTION

**dnsfq** takes the given *fqdn* for a host and employs a *CNAME* DNS
lookup while finally retrieving the *AAAA* and *A* record following the
chain of potential alias names. On output, the entire chain of nested
DNS information is displayed together with the retrieved IP(v4\|v6)
addresses.

# SEE ALSO
[dnscname(1)](https://github.com/mbhangui/indimail-mta/wiki/1.dnscname),
[dnsmxip(1)](https://github.com/mbhangui/indimail-mta/wiki/1.dnsmxip),
[dnsptr(1)](https://github.com/mbhangui/indimail-mta/wiki/1.dnsptr),
dnstxt(1).
