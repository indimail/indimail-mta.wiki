# NAME

vchkpass - checkpassword program for IndiMail authentication

# SYNOPSYS

**vchkpass** **prog** *args*

# DESCRIPTION

**vchkpass** supports authentication for ESMTP AUTH option in
**qmail-smtpd(8)**, allowing the LOGIN, PLAIN, and CRAM-MD5, CRAM-SHA1,
CRAM-RIPEMD, DIGEST-MD5 AUTH types. **vchkpass** looks up userid in
IndiMail's Virtual Database

As reflected in the **qmail-smtpd(8)** man page, **qmail-smtpd(8)** must
be invoked with three arguments: hostname, path of the checkpassword
programs. If these arguments are missing, **qmail-smtpd(8)** will not
advertise availability of AUTH.

**vchkpass** reads descriptor 3 through end of file and then closes
descriptor 3. There must be at most 512 bytes of data before end of
file. If it invokes an *prog*, it opens a pipe duping the read
descriptor as 3 for the **prog**. The write end of the pipe is duped to
descriptor 4 and the data which was earlier read on descriptor 3 is
written back on descriptor 4. The *prog* program is invoked when
vchkpass doesn't support authentication for the supplied login name.

For LOGIN, PLAIN AUTH types, the information supplied on descriptor 3 is
a login name terminated by \\0 and password terminated by \\0.
**vchkpass** encrypts the password using cyrpt(3) routine and compares
it against the value present in the passwd database. The encrypted
password can be in DES, MD5, SHA-256 or SHA-512 hash.

For CRAM-MD5, CRAM-SHA1, CRAM-RIPEMD, DIGEST-MD5 AUTH type, the
information supplied on descriptor 3 is a login name terminated by \\0,
a cram-md5 challenge terminated by \\0, and a cram-md5 response
terminated by \\0. **vchkpass** encrypts the challenge with keyed MD5
using passwords from passwd database. It's compared with response (3rd
parameter) and if they are the same then vchkpass uses execvp to run
subprogram with the given arguments. If they differ then it returns -1.

If challenge and response differ, **vchkpass** exits 1. If **vchkpass**
is misused, it may instead exit 2. If there is a temporary problem
checking the password, **vchkpass** exits 111.

hostname is simply used to form the CRAM-MD5, CRAM-SHA1, CRAM-RIPEMD,
DIGEST-MD5 challenge. **qmail-smtpd** invokes **vchkpass**, feeding it
the username and password, in the case of LOGIN or PLAIN, or the
username, challenge, and response, in the case of CRAM-MD5, CRAM-SHA1,
CRAM-RIPEMD, DIGEST-MD5. If the password checks out, **vchkpass** exits
with a status of 0. If password is unacceptable, **vchkpass** runs
*prog* You can have a chain of *prog* on the command line with the last
*prog* being **/bin/false**.

**vchkpass** does not authenticate if user is inactive. A user is active
if one logs in using IMAP or POP3 protocol. If **ALLOW_INACTIVE** is
defined, **vchkpass** will proceed regardless of the user's active or
inactive status.

If the environment variable **DOMAIN_LIMITS** is defined, **vchkpass**
validates domain expiry and password expiry set by **vmoduser(1)**
program.

On successful authentication, **vchkpass** can execute a script defined
by environment variable **POSTAUTH**. In that case, the return value of
**vchkpass** will be the return value of **POSTAUTH** program/script.

MUAs and AUTH types tested with this software are:

-   Netscape Communicator 4.76 - LOGIN & PLAIN

-   Microsoft Outlook 2000 - LOGIN

-   Microsoft Outlook Express 5 - LOGIN

-   Eudora 5.0.2 – CRAM-MD5

-   sylpheed 0.8.2 – LOGIN, PLAIN and CRAM-MD5

-   evolution - LOGIN, PLAIN

-   Thunderbird - LOGIN, PLAIN

# OPTIONS

**alternate_checkpassword_program** Path to an alternate checkpassword
utility which supports additional authentication advertised by
qmail-smtpd.

# RETURN VALUE

If the password is acceptable, **vchkpass** exits 0. If **vchkpass** is
misused, it may instead exit 2. If there is a temporary problem checking
the password, **vchkpass** exits 111.

If the password is unacceptable, **vchkpass** runs *prog*. *prog*
consists of one or more arguments.

If the environment variable **NATIVE_CHECKPASSWORD** is set,
**vchkpass** will run *prog* on successful authentication and exit 1 if
password is unacceptable.

# SEE ALSO
[qmail-smtpd(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-smtpd.8),
[qmail-poppass(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-poppass.8),
[sys-checkpwd(8)](https://github.com/mbhangui/indimail-mta/wiki/sys-checkpwd.8),
[ldap-checkpwd(8)](https://github.com/mbhangui/indimail-mta/wiki/ldap-checkpwd.8),
pam-checkpwd(8)
[nssd(8)](https://github.com/mbhangui/indimail-mta/wiki/nssd.8),
[pam-multi(8)](https://github.com/mbhangui/indimail-mta/wiki/pam-multi.8),
