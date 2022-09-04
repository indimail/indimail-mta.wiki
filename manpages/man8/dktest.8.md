# NAME

dktest - exercise the domainkeys library

# SYNOPSIS

**dktest** *opts*

*opts* is a series of getopt-style options.

# DESCRIPTION

**dktest** exercises the domainkeys library. Both signing and
verification merely print out the DK header. They do not keep a copy of
the input file. You will need to do something like this:

     (./dktest -s /etc/indimail/control/domainkeys/dog </tmp/testmsg; cat /tmp/testmsg) | ./dktest -v

Here are the options:

-   -s *key*: Sign. *key* is a path to a file containing a PEM-format
    private key. The base name of the file is used as the selector.
    Reads the email message on stdin. Prints the **DomainKey-Signature**
    header.

-   -v: Verify. Verifies the email on stdin. Exits with a non-zero exit
    code and a message to stderr if there was a problem with the
    signature. Always prints a **DomainKey-Status:** header to stdout.
    This option requires the **s**.\_domainkey.**d** txt record in dns
    (public key). Here **s** is the selector and **d** is the domain

<!-- -->


     Comment: DomainKeys? See http://antispam.yahoo.com/domainkeys
     DomainKey-Signature: a=rsa-sha1; q=dns; c=simple;
      s=dog; d=indimail.org; 
      b=CndyNmOBqXD+d6qLGVjVua/oDJetLzAKAh3JoId93GmWRg1Y40DUdvZZhw8tTIoZ;

-   -c *\[simple\|nofws\]* Canonicalization. Defaults to simple.

-   -t *n*: Test. *n* is a number indicating which internal test is
    being performed. The meanings of the numbers are documented in the
    source code.

-   -d *dns* Test dns record

-   -b *n*: Buffer size. *n* is a number which forces the buffer size.
    Only needed for testing.

-   -D *dkdomain*: set d= tag. *dkdomain* is set as the value for d= tag

-   -h: include h= tag when signing

-   -r: only include unique headers in the signature generation, implies
    -h

-   -T: Generate DomainKey-Trace: header, shows Diff header if
    Verifying.

# SEE ALSO
[dkim(8)](https://github.com/mbhangui/indimail-mta/wiki/8.dkim),
[qmail-dk(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-dk),
[qmail-dkim(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-dkim),
[dknewkey(8)](https://github.com/mbhangui/indimail-mta/wiki/8.dknewkey),
rfc-4870(5)
rfc-4871(5)
