# NAME

qmail-srs - qmail srs configuration files

# INTRODUCTION

You can configure indimail system by modifying **qmail**'s *control
files* in **/etc/indimail/control**.

# CONTROL FILES

*srs_domain*  
A domain to use in rewritten address. If not set, SRS is disabled. You
must create a MX record for srs.*domain*. If your *domain* is
example.com, this will be.

<!-- -->

    srs.example.com

*srs_secrets*  
A random string to generate and check SRS addresses. You can specify a
list of secrets (one per line). The first secret in the list is used for
generating new SRS addresses. All secrets on the list may be used to
verify SRS addresses.

*srs_maxage*  
The maximum permitted age of a rewritten address. SRS rewritten
addresses expire after a specified number of days. libsrs2 default
is 21. But a week is enough to get all bounces. Recommended value is 7

*srs_hashlength*  
The hash length to generate in a rewritten address. The hash length is a
measure of security in the SRS system; longer is more secure.
Recommended value 4

*srs_hashmin*  
The hash length to require when checking an address. If the hash length
is increased, there may be SRS addresses from your MTA in the wild which
use a shorted hash length. This paramter may be sit to permit checking
of hashes shorter than *srs_hashlength*. This parameter should be at
most *srs_hashlength*. Recommended value 4

*srs_separator*  
The separator to appear immediately after SRS\[01\] in rewritten
addresses. This must be -, + or =. Default value is =

*srs_alwaysrewrite*  
Skip *rcpthosts* check and perform SRS rewriting for all forwarding,
even when not required. This must be 0 (disabled) or 1 (enabled).
Default value is 0

# SEE ALSO
[qmail-control(5)](https://github.com/mbhangui/indimail-mta/wiki/5.qmail-control),
[qmail-inject(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-inject),
[qmail-local(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-local),
sendmail(1)
[srsfilter(1)](https://github.com/mbhangui/indimail-mta/wiki/1.srsfilter)
