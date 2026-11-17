# NAME

dkim2 - exercise the domainkeys library

# SYNOPSIS

**dkim2** *opts*

*opts* is a series of getopt-style options.

# DESCRIPTION

**dkim2** exercises the dkim library. Both signing and verification
merely print out the DKIM header. They do not keep a copy of the input
file. You will need to do something like this

    This example verifies using DNS

     (./dkim2 -s /etc/indimail/control/domainkeys/dog </tmp/testmsg; cat /tmp/testmsg)\
     | ./dkim2 -v

    This example does not use DNS. Useful for testing

     (./dkim2 -z 4 -s /tmp/domainkeys/efgh </tmp/mail.txt;cat /tmp/mail.txt) \
     | ./dkim2 -v -T \
     "v=DKIM1; k=ed25519; t=y; p=okZUL1G6RmS4IWfCpCX3xjGKhVssoM4KfKpkmW8IERg="

**dkim2** is similar to **dkim** from indimail-mta, the difference being
that **dkim2** supports older linux distribution and uses the ALT-N
libdkim2 library. **libdim** is a pure C code, where as **libdkim2** is
written in C++.

# OPTIONS

-s *privkey*  
*privkey* is a path to a file containing a PEM-format private key.
Without the 'y' option, the base name of the file is used as the
selector. Reads the email message on stdin. Prints the
**DKIM-Signature** header. You can pass multiple *key* to generate
multiple signatures. For each **-s** option, you can pass **-y**, **-z**
option before the **-s** option.

<!-- -->

-z *hash*  
1 - sha1, 2 - sha256, 3 - sha1+sha256, 4 - ed25519

<!-- -->

-y *selector*  
the selector tag DEFAULT=private

<!-- -->

-v  
Verifies the email on stdin. Exits with a non-zero exit code and a
message to stderr if there was a problem with the signature. Always
prints a **DKIM-Status:** header to stdout. This option requires the
**s**.\_domainkey.**d** txt record in dns (public key). Here **s** is
the selector and **d** is the domain

    DKIM-Signature: v=1; a=rsa-sha256; c=relaxed/relaxed;
    d=gmail.com; s=gamma; h=DomainKey-Status:
    To:Subject:Message-Id:Date:From; bh=IarZI4AMTl/vy1jTbPphDcOl4YNS
    POk7Vn0tDdgkbV4=; b=VpIS6XNOLU2WWWlsYGeLB3wMbyFQwkg7F0hr7blu1W8f
    0RRtuyw9igFwY7q7FNaPVlfZ0cfLPh0mRrlExu4V7uQaTP8nnnHO2cAokYbncGS5
    ADU9NbAcpDh+E2YQwzCX

<!-- -->

-l  
include body length tag when signing. Honor body length tag when
verifying

<!-- -->

-q  
include query method tag

<!-- -->

-t  
include a timestamp tag

<!-- -->

-f  
issue error if not all message's From headers are in signature

<!-- -->

-S  
Allow unsigned subject in signature

<!-- -->

-h  
include Copied Headers. This adds the z= tag with a list of the
message's original headers and may differ from the headers listed in the
h= tag. This tag may be used by some mailbox providers in the process of
diagnosing a verification error. Its value is not well defined.

<!-- -->

-p *ssp* \| *adsp*  
0 - disable practice (default), 1- SSP, or 2 - ADSP verification

<!-- -->

-c *canonicalization*  
r for relaxed \[DEFAULT\], s - simple, t relaxed/simple, u -
simple/relaxed

<!-- -->

-d *domain*  
the domain tag, if not provided, determined from the
return-path/sender/from header

<!-- -->

-i *identity*  
the identity, if not provided it will not be included

<!-- -->

-x *expire_time*  
the expire time in seconds since epoch ( DEFAULT = current time +
604800). If set to - then it will not be included

<!-- -->

-T *selectorRecord*  
Bypass DNS and use *selectorRecord* instead of fetching the record using
DNS.

<!-- -->

-X *exclude_headers*  
*exclude_headers* is a colon separated list of headers to be excluded
from DKIM signing. You can also set list of headers to be excluded by
setting **EXCLUDE_DKIMSIGN** environment variable. The -X option takes
precedence.

<!-- -->

-V  
Sets verbose output

<!-- -->

-H  
this help

# Return Value

When signing, **dkim2** returns 0 on success and non-zero on any
failure.

When verifying, you can set the environment variable **DKIMVERIFY** to
set the exit code corresponding to the DKIM verifcation status by
setting **DKIMVERIFY** environment variable to a desired set of letters.
Precisely, if you want a DKIM return status to generate an error,
include that letter, where A is the first return status (DKIM_SUCCESS),
B is the second (DKIM_FINISHED_BODY), etc. The letter should be
uppercase if you want a permanent error (exit code 14) to be returned,
and lowercase if you want a temporary error to be returned (exit code
88). If you omit the letter, **dkim2** will not issue any error inspite
of DKIM verification failure. It will return success.

The complete set of letters with the corresponding return status is
given below

    A - DKIM_SUCCESS                        - Function executed successfully
    B - DKIM_FINISHED_BODY                  - process result: no more message
                                              body is needed
    C - DKIM_PARTIAL_SUCCESS                - verify result: at least one
                                              but not all signatures verified
    D - DKIM_NEUTRAL                        - verify result: no signatures
                                              verified but message is
                                              not suspicious
    E - DKIM_SUCCESS_BUT_EXTRA              - signature result: signature
                                              verified but it did not
                                              include all of the body
    F - DKIM_3PS_SIGNATURE                  - 3rd-party signature
    G - DKIM_FAIL                           - Function failed to execute
    H - DKIM_BAD_SYNTAX                     - signature error: DKIM-Signature
                                              could not parse or has bad
                                              tags/values
    I - DKIM_SIGNATURE_BAD                  - signature error: RSA verify
                                              failed
    J - DKIM_SIGNATURE_BAD_BUT_TESTING      - signature error: RSA verify
                                              failed but testing
    K - DKIM_SIGNATURE_EXPIRED              - signature error: x= is old
    L - DKIM_SELECTOR_INVALID               - signature error: selector doesn't
                                              parse or contains invalid values
    M - DKIM_SELECTOR_GRANULARITY_MISMATCH  - signature error: selector
                                              g= doesn't match i=
    N - DKIM_SELECTOR_KEY_REVOKED           - signature error: selector
                                              p= empty
    O - DKIM_SELECTOR_DOMAIN_NAME_TOO_LONG  - signature error: selector domain
                                              name too long to request
    P - DKIM_SELECTOR_DNS_TEMP_FAILURE      - signature error: temporary dns
                                              failure requesting selector
    Q - DKIM_SELECTOR_DNS_PERM_FAILURE      - signature error: permanent dns
                                              failure requesting selector
    R - DKIM_SELECTOR_PUBLIC_KEY_INVALID    - signature error: selector
                                              p= value invalid or wrong format
    S - DKIM_NO_SIGNATURES                  - no signatures
    T - DKIM_NO_VALID_SIGNATURES            - no valid signatures
    U - DKIM_BODY_HASH_MISMATCH             - sigature verify error: message
                                              body does not hash to bh value
    V - DKIM_SELECTOR_ALGORITHM_MISMATCH    - signature error: selector
                                              h= doesn't match signature a=
    W - DKIM_STAT_INCOMPAT                  - signature error: incompatible v=
    X - DKIM_UNSIGNED_FROM                  - signature error: not all message's
                                              From headers in signature

For example, if you want to permanently reject messages that have a
signature that is expired, include the letter 'K' in the **DKIMVERIFY**
environment variable. A conservative set of letters is
**FGHIKLMNOQRTUVWjp**. Reject permanently 3PS, FAILURE, SYNTAX,
SIGNATURE_BAD, SIGNATURE_EXPIRED, SELECTOR_INVALID,
GRANULARITY_MISMATCH, SELECTOR_KEY_REVOKED, DOMAIN_NAME_TOO_LONG,
SELECTOR_PUBLIC_KEY_INVALID, NO_VALID_SIGNATURES and BODY_HASH_MISMATCH
errors, and temporarily SIGNATURE_BAD_BUT_TESTING and DNS_TEMP_FAILURE.
Add in **S** if you want to reject messages that do not have a DKIM
signature. Note that **dkim2** always inserts the **DKIM-Status**
header, so that messages can be rejected later at delivery time, or in
the mail reader. In that case you need not set **DKIMVERIFY** or set it
as "p" as the maximum.

# SEE ALSO
[dkim(8)](https://github.com/indimail/indimail-mta/wiki/dkim.8),
[qmail-dkim(8)](https://github.com/indimail/indimail-mta/wiki/qmail-dkim.8),
[dknewkey(8)](https://github.com/indimail/indimail-mta/wiki/dknewkey.8),
rfc-4870(5)
rfc-4871(5)
