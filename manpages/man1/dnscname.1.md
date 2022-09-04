# NAME

dnscname - do CNAME dns lookup for a FQDN

# SYNOPSIS

**dnscname** *fqdn*

# DESCRIPTION

**dnscame** takes the given *fqdn* for a host and employs an one-stage
*CNAME* DNS lookup for *fqdn*. The retrieved DNS name could instead be
an alias, rather than a *canonical name*. Use **dnsfq** to evaluate the
entire *CNAME* chain.

# SEE ALSO
[dnsfq(1)](https://github.com/mbhangui/indimail-mta/wiki/dnsfq.1),
[dnsmxip(1)](https://github.com/mbhangui/indimail-mta/wiki/dnsmxip.1),
[dnsptr(1)](https://github.com/mbhangui/indimail-mta/wiki/dnsptr.1),
dnstxt(1).
