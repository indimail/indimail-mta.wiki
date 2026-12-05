# NAME

dkim_sign_new, dkim_sign_process, dkim_sign_domain, dkim_sign_get,
dkim_sign_free, dkim_verify_new, dkim_verify_process,
dkim_verify_finish, dkim_verify_author_domain, dkim_verify_status,
dkim_verify_count, dkim_verify_free, dkim_status_text, dkim_code_name,
dkim_free, exit_if_old - sign and verify mail with DKIM (RFC 6376, RFC
8463)

# SYNOPSIS

    #include "dkim_functions.h"

    DKIMSign *dkim_sign_new(const DKIMSignOptions *opts);
    int dkim_sign_process(DKIMSign *s, const char *buf, size_t len);
    const char *dkim_sign_domain(DKIMSign *s);
    int dkim_sign_get(DKIMSign *s, const DKIMSignOptions *opts,
    const char *privkey_pem, char **sig);
    void dkim_sign_free(DKIMSign *s);

    DKIMVerify *dkim_verify_new(const DKIMVerifyOptions *opts);
    int dkim_verify_process(DKIMVerify *v, const char *buf, size_t len);
    int dkim_verify_finish(DKIMVerify *v, int *nsigs,
    DKIMVerifyDetails **details);
    const char *dkim_verify_author_domain(DKIMVerify *v);
    int dkim_verify_status(int nsigs, const DKIMVerifyDetails *details);
    int dkim_verify_count(int nsigs, const DKIMVerifyDetails *details);
    void dkim_verify_free(DKIMVerify *v);

    const char *dkim_status_text(int code, const char **enhanced);
    const char *dkim_code_name(int code);
    void dkim_free(void *p);
    int exit_if_old(int code);

Link with **-lcrypto** (OpenSSL 1.1.1 or later).

# DESCRIPTION

These functions, in *dkim_functions.c*, add DKIM signatures to a message
and verify the DKIM signatures of a message. They are plain C, need only
libc and OpenSSL, and replace the C++ libdkim. They are used by
**qmail-dkim**(8) and **dkim**(8).

Both signing and verifying are *streaming*: the message is passed in
with repeated calls, in chunks of any size (including one byte), and
only the header fields are kept in memory. Line endings may be LF or
CRLF. The supported algorithms are **rsa-sha1**, **rsa-sha256** and
**ed25519-sha256**, with **simple** and **relaxed** canonicalization for
header and body.

## Signing

    dkim_sign_new()
    dkim_sign_process()  ... once per chunk of the message
    dkim_sign_get()      ... once per signature wanted
    dkim_sign_free()

The message is read once. While it is read the body is hashed for each
of the four combinations of canonicalization (simple, relaxed) and hash
(SHA-1, SHA-256), so that **dkim_sign_get**() can be called any number
of times, with a different key, selector, algorithm or canonicalization
each time, without the message being passed in again. This is how
several signatures (for example RSA and Ed25519) are made.

## Verifying

    dkim_verify_new()
    dkim_verify_process() ... once per chunk of the message
    dkim_verify_finish()  ... result for every DKIM-Signature header
    dkim_verify_free()

Every DKIM-Signature header is verified independently, with its own
canonicalization, hash algorithm, *l=* limit and key lookup. At most
**DKIM_MAX_VERIFY_SIGNATURES** (10) signatures are examined; the rest
are ignored.

# DATA TYPES

## DKIMSignOptions

Initialize with **memset(&opts, 0, sizeof(opts))** and set what you
need.

**pfnHeaderCallback**  
**int (\*)(const char \*header)**. Called for every header field of the
message; return 1 to include it in the signature (*h=*), 0 to leave it
out. *header* is the field as it appears in the message ("Name: value",
folded lines joined with CRLF). If NULL every header is signed. The From
header is signed whatever the callback returns. Used by
**dkim_sign_new**().

**szDomain**  
The *d=* tag. If empty, the domain is taken from the message (see
**dkim_sign_domain**()). Used by **dkim_sign_new**().

**szDefaultDomain**  
*d=* to use when no domain can be found in the message. Used by
**dkim_sign_new**().

**nCanon**  
Canonicalization, header/body: **DKIM_SIGN_SIMPLE** (simple/simple),
**DKIM_SIGN_RELAXED** (relaxed/relaxed), **DKIM_SIGN_RELAXED_SIMPLE**
(relaxed header, simple body) or **DKIM_SIGN_SIMPLE_RELAXED** (simple
header, relaxed body). Note that the value 0 is simple/simple. Used by
**dkim_sign_get**().

**nHash**  
**DKIM_HASH_SHA1** (rsa-sha1), **DKIM_HASH_SHA256** (rsa-sha256),
**DKIM_HASH_SHA1_AND_SHA256** (two RSA signatures with the same key,
SHA-1 first) or **DKIM_HASH_ED25519** (ed25519-sha256). The key must
match: an RSA key for the first three, an Ed25519 key for the last,
otherwise **DKIM_BAD_PRIVATE_KEY** is returned. SHA-1 is deprecated by
RFC 8301. Used by **dkim_sign_get**().

**nIncludeBodyLengthTag**  
Non-zero adds *l=* (length of the canonicalized body). Used by
**dkim_sign_get**().

**nIncludeQueryMethod**  
Non-zero adds *q=dns/txt*.

**nIncludeTimeStamp**  
Non-zero adds *t=* (current time).

**nIncludeCopiedHeaders**  
Non-zero adds *z=*, a copy of the signed headers.

**expireTime**  
Absolute time, as returned by **time**(2), for *x=*. 0 means no *x=*.

**szSelector**  
The *s=* tag. The public key is looked up at
*selector***.\_domainkey.***domain*.

**szIdentity**  
The *i=* tag, *local@domain*. The domain must be *d=* or a subdomain of
it, otherwise **DKIM_BAD_IDENTITY** is returned. Empty means no *i=*.

## DKIMVerifyOptions

**nAllowUnsignedFromHeaders**  
0 (default): every From header of the message must be listed in *h=*,
otherwise the signature fails with **DKIM_UNSIGNED_FROM**. Non-zero
skips the check.

**nSubjectRequired**  
Non-zero: if the message has a Subject header, it must be listed in
*h=*, otherwise the signature fails with **DKIM_BAD_SYNTAX**.

**nHonorBodyLengthTag**  
Non-zero: only the first *l=* bytes of the canonicalized body are
hashed. A signature that verifies but does not cover the whole body gets
the result **DKIM_SUCCESS_BUT_EXTRA**. 0 (default): *l=* is ignored and
the whole body must match. Honoring *l=* lets anyone append text to a
signed message, so leave it off unless you need it.

**verbose**  
Reserved.

**pfnDnsCallback**  
**char \*(\*)(const char \*name)**. Called with
*selector.\_domainkey.domain* and must return the TXT record as a string
allocated so that it can be released with **OPENSSL_free**(3), or the
literal strings **"e=temp;"** (temporary DNS failure) or **"e=perm;"**
(permanent failure, record does not exist). The library frees the
returned string. Required unless **pszSelectorOverride** is set.

**nRejectSha1**  
Non-zero: an rsa-sha1 signature that OpenSSL refuses to verify because
of the crypto policy of the system is reported as **DKIM_SIGNATURE_BAD**
instead of **DKIM_ALGORITHM_NOT_ALLOWED**. No effect if the system
allows rsa-sha1.

**pszSelectorOverride**  
If not NULL, this text is used as the key record for every signature and
**pfnDnsCallback** is not called. Useful for testing.

## DKIMVerifyDetails

One per DKIM-Signature header, in the order they appear in the message.

**nResult**  
\>= 0: verified; \< 0: failed. See **RETURN VALUES**.

**szDomain, szSelector**  
The *d=* and *s=* values, or NULL if the signature could not be parsed
that far.

**szAlgorithm**  
"rsa-sha1", "rsa-sha256", "ed25519-sha256" or NULL.

# FUNCTIONS

## dkim_sign_new()

Creates a signing context from the *pfnHeaderCallback*, *szDomain* and
*szDefaultDomain* members of *opts*. Returns NULL if memory is
exhausted, or if OpenSSL is older than 1.1.1. The options are copied;
they may change afterwards without affecting the context.

## dkim_sign_process()

Passes *len* bytes of the message to the signer. Returns 0, or
**DKIM_OUT_OF_MEMORY**, **DKIM_FAIL** (header larger than 16 MB) or
**DKIM_INVALID_CONTEXT** (called after **dkim_sign_get**()).

## dkim_sign_domain()

Returns the domain that will be used for *d=*, or NULL if none can be
found. The order is: *szDomain*; the domain of the first address in the
From, Sender, Return-Path or X-Bounced-Address header, in that order;
*szDefaultDomain*. Call it after the whole message has been passed to
**dkim_sign_process**(). The pointer is valid until
**dkim_sign_free**().

## dkim_sign_get()

Makes the signature(s) for the message that has been passed in, using
the signing members of *opts* (see above) and the unencrypted PEM
private key in the NUL terminated string *privkey_pem* (RSA, or Ed25519
when *nHash* is **DKIM_HASH_ED25519**). On success *\*sig* points to
allocated memory holding one complete header, or two with
**DKIM_HASH_SHA1_AND_SHA256**:

> DKIM-Signature: v=1; a=rsa-sha256; c=relaxed/relaxed; d=example.com;
>             s=default; ...; b=...

Every line, including the last, is terminated by LF (not CRLF), and
continuation lines begin with a tab, so the result can be written in
front of a message that uses LF line ends. (The hash is computed over
the CRLF form that every verifier uses, so the signature is valid either
way.) Release *\*sig* with **dkim_free**(). On failure *\*sig* is NULL.
The first call completes the message; **dkim_sign_process**() can no
longer be used after it. **dkim_sign_get**() can be called as many times
as needed. Besides the common errors, it returns **DKIM_NO_SENDER** if
no domain is available, **DKIM_BAD_IDENTITY**, **DKIM_BAD_PRIVATE_KEY**
(key cannot be read, is passphrase protected, or does not match
*nHash*), **DKIM_EVP_SIGN_FAILURE** and **DKIM_EVP_DIGEST_FAILURE**.

The headers signed are those the callback accepts, always including
From. They are listed in *h=* from the bottom of the message up, once
per occurrence, so that headers that occur several times are covered
correctly.

## dkim_sign_free()

Releases the context. NULL is allowed.

## dkim_verify_new()

Creates a verification context. The options are copied. Returns NULL if
memory is exhausted, or if OpenSSL is older than 1.1.1.

## dkim_verify_process()

Passes *len* bytes of the message to the verifier. Returns 0, or
**DKIM_OUT_OF_MEMORY**, **DKIM_FAIL** (header larger than 16 MB) or
**DKIM_INVALID_CONTEXT** (called after **dkim_verify_finish**()).

## dkim_verify_finish()

Ends the message and verifies every signature: it fetches the keys,
compares the body hash and checks the signature. Returns 0 and sets
*\*nsigs* to the number of DKIM-Signature headers found (0 if none) and
*\*details* to an array of that many **DKIMVerifyDetails**. The array
and the strings in it belong to the context and are valid until
**dkim_verify_free**(). It can be called again and returns the same
array. A non-zero return is an error of the kind **DKIM_OUT_OF_MEMORY**.

A failure of a signature is not an error of this function; it is
reported in that signature's *nResult*.

## dkim_verify_author_domain()

Returns the domain of the From header (the first address of the first
From header), or NULL if there is none or the header has not been read
yet. A signature whose *d=* is neither this domain nor a parent of it,
but which verifies, has the result **DKIM_3PS_SIGNATURE**. The pointer
is valid until **dkim_verify_free**().

## dkim_verify_status()

Reduces the details to one status code for the message. One good
signature is enough, wherever it is among the signatures (a mailing list
puts its own signature above the author's): if the signature of the
author's domain verified the result is **DKIM_SUCCESS**, no matter how
many other signatures failed. If only signatures of other domains
verified the result is **DKIM_3PS_SIGNATURE**. If the only good
signatures left part of the body uncovered it is
**DKIM_SUCCESS_BUT_EXTRA**. Otherwise the result of the first failed
signature is returned. **DKIM_NO_SIGNATURES** is returned if *nsigs* is
0. **DKIM_PARTIAL_SUCCESS** is never returned.

## dkim_verify_count()

Returns the number of signatures in *details* that verified (*nResult*
\>= 0). A program can use it together with *nsigs* to report, for
example, "1 of 2 signatures verified" when **dkim_verify_status**() says
the message is good although other signatures failed. Returns 0 if
OpenSSL is older than 1.1.1.

## dkim_verify_free()

Releases the context and everything returned by
**dkim_verify_finish**(). NULL is allowed.

## dkim_status_text()

Returns a text for *code* suitable for a DKIM-Status header or an error
message. **DKIM_SUCCESS** gives "good" (padded with blanks, as in
earlier versions). If *enhanced* is not NULL it is set to an RFC 3463
enhanced status code ("X.7.5", "X.7.7", "X.3.0" ...). The result is a
static string.

## dkim_code_name()

Returns the short name of *code*, e.g. "SIGNATURE BAD", as a static
string.

## dkim_free()

Releases memory returned by this library (the signature from
**dkim_sign_get**()).

## exit_if_old()

Returns 0. If the library was compiled with OpenSSL older than 1.1.1 it
calls **\_exit**(*code*) instead. Call it first in **main**().

# RETURN VALUES

Functions that return *int* return 0 (**DKIM_SUCCESS**) on success or a
negative error code. Verification results (**nResult**, and the value of
**dkim_verify_status**()) are \>= 0 for success and \< 0 for failure.
The letter is the one used in the **DKIMVERIFY** environment variable of
**qmail-dkim**(8): upper case for a permanent, lower case for a
temporary error.

| Code | Value | Meaning |
|:---|:---|:---|
| DKIM_SUCCESS | 0 (A) | good |
| DKIM_FINISHED_BODY | 1 (B) | reserved, not produced |
| DKIM_PARTIAL_SUCCESS | 2 (C) | (not produced) |
| DKIM_NEUTRAL | 3 (D) | set by qmail-dkim |
| DKIM_SUCCESS_BUT_EXTRA | 4 (E) | verified, l= left part of body uncovered |
| DKIM_3PS_SIGNATURE | 5 (F) | verified, d= is not the author's domain (and no signature of the author verified) |
| DKIM_FAIL | -1 (G) | general failure |
| DKIM_BAD_SYNTAX | -2 (H) | signature unparsable or bad tags |
| DKIM_SIGNATURE_BAD | -3 (I) | signature does not verify |
| DKIM_SIGNATURE_BAD_BUT_TESTING | -4 (J) | as -3, key has t=y |
| DKIM_SIGNATURE_EXPIRED | -5 (K) | x= is in the past |
| DKIM_SELECTOR_INVALID | -6 (L) | key record unparsable or bad values |
| DKIM_SELECTOR_GRANULARITY_MISMATCH | -7 (M) | key g= does not match i= |
| DKIM_SELECTOR_KEY_REVOKED | -8 (N) | key record has empty p= |
| DKIM_SELECTOR_DOMAIN_NAME_TOO_LONG | -9 (O) | name to query too long |
| DKIM_SELECTOR_DNS_TEMP_FAILURE | -10 (P) | temporary DNS failure |
| DKIM_SELECTOR_DNS_PERM_FAILURE | -11 (Q) | no key record |
| DKIM_SELECTOR_PUBLIC_KEY_INVALID | -12 (R) | p= unusable, or RSA key \< 1024 bits |
| DKIM_NO_SIGNATURES | -13 (S) | no DKIM-Signature header |
| DKIM_NO_VALID_SIGNATURES | -14 (T) | (not produced) |
| DKIM_BODY_HASH_MISMATCH | -15 (U) | body does not match bh= |
| DKIM_SELECTOR_ALGORITHM_MISMATCH | -16 (V) | key h= or k= does not match a= |
| DKIM_STAT_INCOMPAT | -17 (W) | v= is not 1 |
| DKIM_UNSIGNED_FROM | -18 (X) | a From header is not in h= |
| DKIM_BAD_IDENTITY | -19 (Y) | i= not under d= |
| DKIM_OUT_OF_MEMORY | -20 | out of memory |
| DKIM_INVALID_CONTEXT | -21 | context NULL, or called in wrong order |
| DKIM_NO_SENDER | -22 | no domain for d= |
| DKIM_BAD_PRIVATE_KEY | -23 | private key unusable |
| DKIM_BUFFER_TOO_SMALL | -24 | (not produced) |
| DKIM_EVP_SIGN_FAILURE | -25 | OpenSSL could not sign |
| DKIM_EVP_DIGEST_FAILURE | -26 | OpenSSL could not hash |
| DKIM_OPENSSL_TOO_OLD | -27 | OpenSSL older than 1.1.1 |
| DKIM_ALGORITHM_NOT_ALLOWED | -28 | rsa-sha1 refused by the crypto policy of the system |
| DKIM_MAX_ERROR | -100 | marker, never returned |

When the library was built with OpenSSL older than 1.1.1 every function
fails: those that return an *int* return **DKIM_OPENSSL_TOO_OLD**, those
that return a pointer return NULL, and **dkim_status_text**() gives
"OpenSSL version too old on this system". A program can test for this
once at start up with **exit_if_old**().

# NOTES

- Some systems (Fedora, RHEL and others, through their crypto policy)
  make OpenSSL refuse rsa-sha1 signatures, although rsa-sha256 works
  with the same key. **dkim_sign_get**() then fails with
  **DKIM_ALGORITHM_NOT_ALLOWED**, not with **DKIM_EVP_SIGN_FAILURE**. A
  signature with *a=rsa-sha1* that is verified gets that result instead
  of **DKIM_SIGNATURE_BAD**, so that a message is not rejected for
  something that is not wrong with the signature (set *nRejectSha1* to
  get **DKIM_SIGNATURE_BAD**). The result has no **DKIMVERIFY** letter.
  The system administrator can allow rsa-sha1 again (for Fedora and
  RHEL: **update-crypto-policies --set DEFAULT:SHA1**). If OpenSSL
  refuses only after having accepted the digest, this cannot be told
  apart from a bad signature and **DKIM_SIGNATURE_BAD** is returned.

- Public key records: *k=rsa* keys are base64 DER (SubjectPublicKeyInfo
  or PKCS#1); *k=ed25519* keys are the raw 32 byte key in base64
  (RFC 8463) - the SubjectPublicKeyInfo form is also accepted. The key
  record flags *t=y* (testing) and *t=s* (strict, *i=* must equal *d=*),
  and the tags *h=*, *s=* and *g=* are honored.

- Verification does not enforce RFC 8301: rsa-sha1 signatures are
  accepted, RSA keys of 1024 bits or more are accepted.

- A signature is rejected as **DKIM_BAD_IDENTITY** when *i=* is not
  under *d=*, as **DKIM_SIGNATURE_EXPIRED** when *x=* has passed, and as
  **DKIM_STAT_INCOMPAT** when *v=* is not 1.

- The total size of the header of a message is limited to 16 MB. There
  is no limit on the size of the body.

- Contexts do not share state, so different contexts may be used by
  different threads. The base64 decoding table is initialized on first
  use without a lock; do the first call from one thread if you use
  threads.

- **dkim_sign_domain**() and **dkim_verify_author_domain**() extract the
  domain from the first address in the header. They do not implement the
  full RFC 5322 address syntax.

# EXAMPLES

## Signing a message with two keys

Reads a message on standard input and writes an RSA and an Ed25519
signature to standard output. The message is read once.

> /*
>      * ex_sign - sign the message on standard input with two keys
>      *
>      * cc -o ex_sign ex_sign.c dkim_functions.c -lcrypto
>      * ./ex_sign rsa.pem ed25519.pem < mail.txt > signatures.txt
>      */
>     #include <stdio.h>
>     #include <stdlib.h>
>     #include <string.h>
>     #include <strings.h>
>     #include <time.h>
>     #include <unistd.h>
>     #include "dkim_functions.h"
>
>     /* header callback: return 1 to sign the header, 0 to leave it out */
>     static int
>     sign_this(const char *header)
>     {
>     	return strncasecmp(header, "Received:", 9) &&
>     		strncasecmp(header, "Return-Path:", 12) &&
>     		strncasecmp(header, "DKIM-Signature:", 15);
>     }
>
>     static char *
>     read_file(const char *fn)
>     {
>     	FILE           *fp = fopen(fn, "r");
>     	char           *buf;
>     	long            n;
>
>     	if (!fp)
>     		return NULL;
>     	fseek(fp, 0, SEEK_END);
>     	n = ftell(fp);
>     	rewind(fp);
>     	if (!(buf = malloc(n + 1)))
>     		return NULL;
>     	buf[fread(buf, 1, n, fp)] = 0;
>     	fclose(fp);
>     	return buf;
>     }
>
>     int
>     main(int argc, char **argv)
>     {
>     	DKIMSignOptions opts;
>     	DKIMSign       *s;
>     	char            buf[8192], *pem, *sig;
>     	ssize_t         n;
>     	int             ret;
>
>     	if (argc != 3) {
>     		fprintf(stderr, "usage: ex_sign rsa.pem ed25519.pem < mail\n");
>     		return 100;
>     	}
>     	exit_if_old(111);        /* OpenSSL older than 1.1.1: give up at once */
>
>     	memset(&opts, 0, sizeof(opts));
>     	opts.pfnHeaderCallback = sign_this;
>     	strcpy(opts.szDefaultDomain, "example.com"); /* used if no From: header */
>     	if (!(s = dkim_sign_new(&opts))) {
>     		fprintf(stderr, "dkim_sign_new failed\n");
>     		return 111;
>     	}
>     	/* 1. feed the message, any chunk size, LF or CRLF line ends */
>     	while ((n = read(0, buf, sizeof(buf))) > 0) {
>     		if ((ret = dkim_sign_process(s, buf, n))) {
>     			fprintf(stderr, "%s\n", dkim_status_text(ret, NULL));
>     			dkim_sign_free(s);
>     			return 111;
>     		}
>     	}
>     	/* 2. one signature per call, the message is not read again */
>     	opts.nCanon = DKIM_SIGN_RELAXED;
>     	opts.nHash = DKIM_HASH_SHA256;
>     	opts.expireTime = time(NULL) + 7 * 86400;
>     	strcpy(opts.szSelector, "rsa");
>     	if (!(pem = read_file(argv[1])) ||
>     			(ret = dkim_sign_get(s, &opts, pem, &sig))) {
>     		fprintf(stderr, "%s: %s\n", argv[1], ret ? dkim_status_text(ret, NULL) : "cannot read");
>     		dkim_sign_free(s);
>     		return 111;
>     	}
>     	fputs(sig, stdout);      /* "DKIM-Signature: ...\n" */
>     	dkim_free(sig);
>     	free(pem);
>
>     	opts.nHash = DKIM_HASH_ED25519;
>     	strcpy(opts.szSelector, "ed");
>     	if (!(pem = read_file(argv[2])) ||
>     			(ret = dkim_sign_get(s, &opts, pem, &sig))) {
>     		fprintf(stderr, "%s: %s\n", argv[2], ret ? dkim_status_text(ret, NULL) : "cannot read");
>     		dkim_sign_free(s);
>     		return 111;
>     	}
>     	fputs(sig, stdout);
>     	dkim_free(sig);
>     	free(pem);
>     	dkim_sign_free(s);
>     	return 0;
>     }

## Verifying a message

Prints the result of every signature and the overall status.
**dns_text**() is the program's own TXT record lookup.

    /*
     * ex_verify - verify every DKIM-Signature of the message on standard input
     *
     * cc -o ex_verify ex_verify.c dkim_functions.c -lcrypto -lyourdns
     * ./ex_verify < signed-mail.txt
     */
    #include <stdio.h>
    #include <string.h>
    #include <unistd.h>
    #include "dkim_functions.h"

    extern char *dns_text(char *); /* your TXT lookup: "e=temp;" / "e=perm;" on error */

    static char *
    lookup(const char *name)
    {
    	return dns_text((char *) name);
    }

    int
    main(void)
    {
    	DKIMVerifyOptions opts;
    	DKIMVerifyDetails *d;
    	DKIMVerify     *v;
    	char            buf[8192];
    	ssize_t         n;
    	int             i, nok, nsigs, ret;

    	exit_if_old(111);
    	memset(&opts, 0, sizeof(opts));
    	opts.nSubjectRequired = 1;       /* Subject: must be signed if present */
    	opts.pfnDnsCallback = lookup;
    	if (!(v = dkim_verify_new(&opts))) {
    		fprintf(stderr, "dkim_verify_new failed\n");
    		return 111;
    	}
    	while ((n = read(0, buf, sizeof(buf))) > 0) {
    		if ((ret = dkim_verify_process(v, buf, n))) {
    			fprintf(stderr, "%s\n", dkim_status_text(ret, NULL));
    			dkim_verify_free(v);
    			return 111;
    		}
    	}
    	if ((ret = dkim_verify_finish(v, &nsigs, &d))) {
    		fprintf(stderr, "%s\n", dkim_status_text(ret, NULL));
    		dkim_verify_free(v);
    		return 111;
    	}
    	for (i = 0; i < nsigs; i++)      /* one result per DKIM-Signature header */
    		printf("%d: d=%s s=%s a=%s %s (%d)\n", i + 1,
    				d[i].szDomain ? d[i].szDomain : "?",
    				d[i].szSelector ? d[i].szSelector : "?",
    				d[i].szAlgorithm ? d[i].szAlgorithm : "?",
    				dkim_code_name(d[i].nResult), d[i].nResult);
    	ret = dkim_verify_status(nsigs, d);  /* one good signature is enough */
    	nok = dkim_verify_count(nsigs, d);   /* how many of them verified */
    	printf("DKIM-Status: %s\n", dkim_status_text(ret, NULL));
    	if (nok > 0 && nok < nsigs)
    		printf("	(%d of %d signatures verified)\n", nok, nsigs);
    	dkim_verify_free(v);             /* invalidates d[] */
    	return ret < 0;
    }

## Testing without DNS

    DKIMVerifyOptions opts;

    memset(&opts, 0, sizeof(opts));
    opts.pszSelectorOverride =
        "v=DKIM1; k=rsa; p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8A...";
    v = dkim_verify_new(&opts);   /* no DNS callback needed */

## Two signatures from different domains

**d=** is taken from the From header unless **szDomain** is set. To sign
the same message for another domain, create a second context, or set
**szDomain** when creating the context:

    strcpy(opts.szDomain, "example.org");
    s = dkim_sign_new(&opts);

# AUTHORS

The functions in *dkim_functions.c* were written by Claude (Claude
Sonnet 5.5, Anthropic) at the request and under the direction of
Manvendra Bhangui, who specified the interfaces, reviewed and tested the
code, and maintains it as part of indimail-mta.

# SEE ALSO
[qmail-dkim(8)](https://github.com/indimail/indimail-mta/wiki/qmail-dkim.8),
[dkim(8)](https://github.com/indimail/indimail-mta/wiki/dkim.8),
[dknewkey(8)](https://github.com/indimail/indimail-mta/wiki/dknewkey.8),
OPENSSL_free(3)
RFC
6376
(DKIM
Signatures)
RFC
8463
(Ed25519-SHA256
for
DKIM)
RFC
8301
(cryptographic
algorithm
and
key
usage
update).
