# NAME

qmail-dk - sign/verify using domainkeys and queue a mail message for
delivery

# SYNOPSIS

**qmail-dk**

# DESCRIPTION

**qmail-dk** has the same interface as **qmail-queue** except that it
inserts an appropriate DomainKeys header before it queues the message.
To invoke **qmail-dk**, set QMAILQUEUE to point to qmail-dk in the
environment when you send or receive email. qmail-dk will call
**qmail-multi**. To invoke an executable other than **qmail-multi** set
DKQUEUE=bin/qmail-queue for example.

**qmail-dk** supports DomainKey signing and verification. It uses the
libdomainkey and OpenSSL libraries.

To sign a message, set the **DKSIGN** environment variable to the
pathname of the private key that will be used to sign the message. If
there is a % character in the environment variable, it is removed and
replaced by the domain name in the From: header. The selector (s=) will
be taken from the basename of the file. If, after substituting the %,
that file does not exist, the % character will be removed to check if
the file exists. In addition to **DKSIGN** environment variable, you can
have the domain and the pathname of the private key in the control file
*dkimkeys* which has the following format

    domain:private_key_path

If an entry for *domain* exists in *dkimkeys*, the value of **DKSIGN**
environment variable is ignored.

If a private key file does not exist and does not have a % character,
the message will be rejected with error 35. The private key should be
created by **dknewkey(8)**.

In the absense of DKSIGN and DKVERIFY environment variable, qmail-dk
will sign the message if RELAYCLIENT or AUTHINFO environment variable is
set. It will verify the message if RELAYCLIENT or AUTHINFO environment
variable is not set. If DKVERIFY is set, you can disable dk
verification, if RELAYCLIENT or AUTHINFO is set, by setting
RELAYCLIENT_NODKVERIFY environment variable.

You can set various DK options in getopt style, by setting the
environment variable DKSIGNOPTIONS b \<advice_length> Length of Advice c
\<canonicalization> simple, nofws s \<privkeyfile> h include h= tag r
Skip Duplicate Headers

     DKSIGNOPTIONS="-h -r -c nofws"
     sets the h= tag, skips duplicate headers and sets nofws canonicalization

To verify a message, set the **DKVERIFY** environment variable to a
desired set of letters. Precisely, if you want a libdomainkey return
status to generate an error, include that letter, where A is the first
return status (DK_STAT_OK), B is the second (DK_STAT_BADSIG), etc. The
letter should be uppercase if you want a permanent error to be returned
and lowercase if you want a temporary error to be returned.

The complete set of letters with the corresponding return status is
given below

A - DK_STAT_OK - Function completed successfully B - DK_STAT_BADSIG -
Signature was available but failed to verify against domain specified
key C - DK_STAT_NOSIG - No signature available in message D -
DK_STAT_NOKEY - No public key available (permanent failure) E -
DK_STAT_BADKEY - Unusable key, public if verifying, private if signing F
- DK_STAT_CANTVRFY - Cannot get domain key to verify signature
(temporary failure) G - DK_STAT_SYNTAX - Message is not valid syntax.
Signature could not be created/checked H - DK_STAT_NORESOURCE - Could
not get critical resource (temporary failure) I - DK_STAT_ARGS -
Arguments are not usable. J - DK_STAT_REVOKED - Key has been revoked. K
- DK_STAT_INTERNAL - cannot call this routine in this context. Internal
error. L - DK_STAT_GRANULARITY - Granularity mismatch: sender doesn't
match g= option. M - DK_STAT_DUPLICATE - duplicate Domainkey-Signature
in message.

For example, if you want to permanently reject messages that have a
signature that has been revoked, include the letter 'J' in the
**DKVERIFY** environment variable. A conservative set of letters is
**BDEGIJKfh**. Reject permanently BADSIG, NOKEY, BADKEY, SYNTAX, ARGS,
REVOKED, and INTERNAL errors, and temporarily CANTVRFY and NORESOURCE.
Add in **B** if you want to reject messages that have a signature that
doesn't verify (presumably because the message is a forgery or has been
damaged in transit. Note that **qmail-dk** always inserts the
**DomainKey-Status** header, so that messages can be rejected at
delivery time, or in the mail reader.

Typically, you would sign messages generated on-host by setting
**DKSIGN** in the environment before running an email program. DKSIGN
will be carried through qmail's sendmail emulation through
**qmail-inject** to **qmail-dk**. You would also set it for
**qmail-smtpd** at the same time **RELAYCLIENT** is set, most often in
the tcpserver cdb file. If a host is authorized to relay, you probably
want to sign messages sent by that host. **DKVERIFY** should be set for
all other hosts.

If neither **DKSIGN** nor **DKVERIFY** are set, then **DKSIGN** will be
set to /etc/indimail/control/domainkeys/%/default. The % will be
replaced by the domain in the From: header. If such a file does not
exist, then it will be set to /etc/indimail/control/domainkeys/default.
If such a private key exists, it will be used to sign the domain. You
can also set **DKKEY** to chose a key different from
/etc/indimail/control/domainkeys/%/default. **DKKEY** can also have %
character that will be replaced by the domain in the From: header.

By default **qmail-dk** will use all of the headers when signing a
message. The environment variable **DKEXCLUDEHEADERS** may be set to a
colon-separated list of headers that are to be excluded from signing.

**qmail-dk** will ordinarily spawn **qmail-multi**, but if DKQUEUE is
set in the environment, the program that it points to will be executed
instead.

# EXIT CODES

**qmail-dk** returns the same exit codes as qmail-queue with these
additions:

**35**  
The private key file does not exist.

**57**  
Trouble waiting for qmail-queue to exit.

**58**  
Unable to vfork.

**59**  
Unable to create a pipe to qmail-queue.

# SEE ALSO
[addresses(5)](https://github.com/mbhangui/indimail-mta/wiki/5.addresses),
[envelopes(5)](https://github.com/mbhangui/indimail-mta/wiki/5.envelopes),
[qmail-header(5)](https://github.com/mbhangui/indimail-mta/wiki/5.qmail-header),
[dknewkey(8)](https://github.com/mbhangui/indimail-mta/wiki/8.dknewkey),
[dkim(8)](https://github.com/mbhangui/indimail-mta/wiki/8.dkim),
[dktest(8)](https://github.com/mbhangui/indimail-mta/wiki/8.dktest),
[qmail-inject(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-inject),
[qmail-qmqpc(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-qmqpc),
[qmail-queue(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-queue),
[qmail-send(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-send),
[qmail-smtpd(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-smtpd),
[qmail-dkim(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-dkim),
domain-keys(5)
