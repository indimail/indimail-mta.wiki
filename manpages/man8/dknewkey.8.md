# NAME

dknewkey - create a new domain key

# SYNOPSIS

**dknewkey** \[-**d** *domain* \| --**domain** *domain*\] \[-**b** \|
--**bits** *bits*\] \[-**f** \| --**force**\] *selector*

or

**dknewkey** \[-**p** \| --**print**\] \[-**d** *domain* \| --**domain**
*domain*\] \[*selector*\]

or

**dknewkey** \[-**r** \| --**remove**\] \[-**d** *domain* \|
--**domain** *domain*\] *selector*

# DESCRIPTION

**dknewkey** creates a new key, and prints the associated DNS record
(public key) on stdout. *selector* is the file which will hold the
private key. Additionally *selector.pub* containing the public key will
be created. *bits* is the number of bits in the key. If not specified,
defaults to 1024. To implement domainkeys you can use **envrules** in
**qmail-smtpd** or **spawn-filter** to set the DKSIGN, DKIMSIGN variable
to the path of the signature file holding the private key.

**dknewkey** uses the following **openssl** command to generate the
private/public keys

-   openssl -genrsa -out *selector* *bits*

-   openssl rsa -in *selector* -out *selector.pub* -pubout -outform PEM

# OPTIONS

\-**p** \| --**print**  
print DKIM public key for selector *selector*, domain *domain*. If
*selector* is not provided, all selectors will be printed. If *domain*
is not provided, all selectors for all domains will be printed.

\-**r** \| --**remove**  
remove DKIM keys for selector *selector*, domain *domain*

\-**d** *domain* \| --**domain** *domain*  
domain name for the DKIM key. The private key *selector*, public key
*selector.pub* will be created in the directory
/etc/indimail/control/domainkeys/*domain*.

If this is not specified, the private key *selector*, public key
*selector.pub* will be created in the directory
/etc/indimail/control/domainkeys.

\-**b** \| --**bits** *keysize*  
Specify the key size for the DKIM record. Default is 1024

\-**f** \| --**force**  
Force creation of DKIM key even if it exists. Without this, **dknewkey**
will not overwrite an existing DKIM key

# SEE ALSO
[qmail-dk(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-dk.8),
[qmail-dkim(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-dkim.8),
[qmail-smtpd(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-smtpd.8),
[qmail-queue(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-queue.8),
[spawn-filter(8)](https://github.com/mbhangui/indimail-mta/wiki/spawn-filter.8),
[dktest(8)](https://github.com/mbhangui/indimail-mta/wiki/dktest.8),
[dkim(8)](https://github.com/mbhangui/indimail-mta/wiki/dkim.8),
openssl(1)
