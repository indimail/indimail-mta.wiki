# NAME

dk-filter - sign/verify using DK/DKIM (SSP/ADSP optionally) and deliver
a mail message for delivery

# SYNOPSIS

**FILTERARGS=QMAILHOME/bin/dk-filter**

# DESCRIPTION

**dk-filter** is a qfilter which can be set as a filter for
**spawn-filter**(8) or **qmail-qfilter**(1). The filter can be set
either as **FILTERARGS** or in the control file **filterargs**.

**dk-filter** supports DK/DKIM signing and verification and can
optionally use **Sender Signing Practice (SSP)** or **Author Domain**
Signing Practice. It uses the libdkim and OpenSSL libraries. To sign a
message, set the **DKIMSIGN** environment variable (for DKIM signing) or
**DKSIGIN** environment variable (for DK signing) to the pathname of the
private key that will be used to sign the message. If there is a %
character in the environment variable, it is removed and replaced by the
domain name in the From: header. If, after substituting the %, that file
does not exist, /etc/indimail/control/domainkeys/%/default will be used
as the key. If again, after substituting the % sign, the file does not
exist, /etc/indimail/control/domainkeys/default will be used as the key.
After all substitutions, if the key file does not exist, the message
will not be signed. If there is no % and the file does not exist, the
message will be rejected with error 35. The default private key
/etc/indimail/control/domainkeys/default can be overriden by the
**DKIM_DEFAULT_KEY** environment variable.

The selector (s=) will be taken from the basename of the file. The
private key should be created by **dknewkey(8)** with RSA or ED25519
encryption method.

You can set various DK options in getopt style, by setting the
environment variable DKSIGNOPTIONS

    b <advice_length>    Length of Advice
    c <canonicalization> simple, nofws
    s <privkeyfile>      Private key
    h                    show headers included
    r                    Skip Duplicate Headers

    DKSIGNOPTIONS="-h -r -c nofws"
    sets the h= tag, skips duplicate headers and sets nofws canonicalization

You can set various DKIM options in getopt style, by setting the
environment variable DKIMSIGNOPTIONS

    c <canonicalization> r for relaxed [DEFAULT], s - simple,
                         t relaxed/simple, u - simple/relaxed
    l                    include body length tag
    q                    include query method tag;
    t                    include a timestamp tag
    h                    include copied headers. This adds the z= tag
                         containing a copy of the message's original
                         headers.
    i <identity>         the identity, if not provided it will not be included
    x <expire_time>      the expire time in seconds since epoch
                         ( DEFAULT = current time + 604800)
                         if set to - then it will not be included
    z <hash>             1 for sha1, 2 for sha256, 3 for both
    s <privkeyfile>
    y <selector>

    DKIMSIGNOPTIONS="-c r -q"
    sets relaxed canonicalization and include query method tag

When signing **dk-filter** uses the domain found in the Return-Path,
Sender, From headers to set the domain tag. If not it uses the value of
**BOUNCEDOMAIN** environment variable. **BOUNCEDOMAIN** can be set to an
email address or a domain (without the at sign).

In addition to **DKIMSIGN** environment variable, you can have the
domain and the pathname of the private key in the control file
*dkimkeys* which has the following format

    domain:private_key_path:envstr

Here *envstr* is a string of environment variable additions or removals.
e.g.

    QREGEX=1,DKIMSIGNOPTIONS=-z 4

    If an entry for domain exists in dkimkeys, the value of
    DKIMSIGN environment variable is ignored. You can disable
    dkimkeys by setting NODKIMKEYS environment variable.

    To verify a message, set the DKIMVERIFY or DKVERIFY environment
    variables. dk-filter always inserts the DKIM-Status or
    DomainKey-Status header, so that messages can be rejected later at
    delivery time, or in the mail reader. In that case you may set
    DKIMVERIFY or DKVERIFY to an empty string. The exit code of
    dk-filter can be fine tuned by setting DKIMVERIFY environment
    variable. See dkim(8) for a detailed description on setting the
    DKIMVERIFY environment variable.

    dk-filter does not use any signing practice by default. You can
    override this by setting the SIGN_PRACTICE to ssp or adsp (lowercase).

    If neither of these environment variables (DKIMSIGN, DKSIGN, DKIMVERIFY,
    DKVERIFY) are defined, dk-filter will do signing by default.

    You can set environment variable NODKIM environment variable to disable
    DKIM signing and verification, but why would you do that?

    dk-filter can insert an additional DKIM-signature if
    DKIMSIGNEXTRA is set. This is useful for inserting both RSA and
    ED25519 signature when signing. As an example you can have DKIMSIGN
    pointing to a RSA private key, DKIMSIGNOPTIONS having "-z 2" along
    with other options if any. Additionally set DKIMSIGNEXTRA pointing to
    an ed25519 private key and set DKIMSIGNOPTIONSEXTRA to have "-z 4"
    along with other options if any.

# EXIT CODES

0 for success, non-zero failure

# SEE ALSO
[qmail-qfilter(1)](https://github.com/mbhangui/indimail-mta/wiki/qmail-qfilter.1),
[dknewkey(8)](https://github.com/mbhangui/indimail-mta/wiki/dknewkey.8),
[dkim(8)](https://github.com/mbhangui/indimail-mta/wiki/dkim.8),
[spawn-filter(8)](https://github.com/mbhangui/indimail-mta/wiki/spawn-filter.8),
