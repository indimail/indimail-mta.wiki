# NAME

vmoduser - Modify virtual user attributes

# SYNOPSYS

**vmoduser*** \[options*\] *email_addr*

# DESCRIPTION

**vmoduser** modifies attributes of an email account by modifying fields
in the authentication tables indimail or indibak. **vmoduser** has the
setuid bit set to root and must be run as root or indimail user.

# POST HANDLE

If the environment variable POST_HANDLE is set, **vmoduser** executes
the program defined by the POST_HANDLE environment variable, passing all
arguments passed to vmoduser. If POST_HANDLE is not defined, the
program/script /usr/libexec/indimail/vmoduser will be executed.

# OPTIONS

**-v**  
Sets verbose mode

**-n**  
Toggles between Inactive and Active state for the user i.e. Moves the
user between indimail and indibak

**-q** *quota*  
Changes the quota for the user. Changes the field pw_shell in indimail
or indibak. You can also use +*quota* to increase the existing quota by
amount specified by *quota*. You can also use -*quota* to decrease the
existing quota by amount specified by *quota*. You can use k/K, m/M, g/G
for kibibytes, mebibytes and gibibytes respectively, when specifying a
value for *quota*.

If the domain has domain limits set using vmoddomlimits(1), then domain
limits apply. Also, this option will not be allowed if permission for
modifying quota is disabled in domain limits.

**-c** *comment*  
Changes the gecos (comment) field for the user. Changes the field
pw_gecos in indimail or indibak.

**-P** *clear_text*  
Sets an encrypted password for the user after encrypting the clear text
password given on the command line. Changes the field pw_passwd in
indimail or indibak. Changes the pw_passwd field in indimail/indibak
tables.

**-e** *encrypted_passwd*  
Changes the passwd for the user as given after '**-e**' argument
(without performing any encryption). It is expected to supply a crypted
password using crypt(3) library call. You can use this to set clear-text
password for CRAM/SCRAM methods. Changes the *pw_passwd* field in
indimail/indibak tables.

**-h** *hash*  
Specifiy hash which is one of DES, MD5, SHA-256, SHA-512

<!-- -->

    HASH        	Value	Description
    DES	0	DES encryption (shouldn't be used)
    MD5	1	MD5 encryption (shouldn't be used)
    SHA-256	2	SHA256 encryption
    SHA-512	3	SHA512 encryption

You can also set the environment variable **PASSWORD_HASH** to set the
encryption method. The -h argument overrides the environment variable
**PASSWORD_HASH**. The value of **PASSWORD_HASH** environment variable
identifies the encryption method used and this then determines how the
rest of the password string is interpreted. The following values of
**PASSWORD_HASH** are supported:

    PASSWORD_HASH Value	Description
    0	DES encryption (shouldn't be used)
    1	MD5 encryption (shouldn't be used)
    2	SHA256 encryption
    3	SHA512 encryption

**-m** *SCRAM_method*  
Sets the SCRAM method for encryption. This will set SCRAM password in
the *scram* field in indimail/indibak tables.

<!-- -->

    SCRAM method	Value
    SCRAM-SHA-1	SHA1 encryption suitable for SCRAM-SHA-1.
    SCRAM-SHA-256	SHA256 encryption suitable for SCRAM-SHA-256.

**-C**  
Sets up authentication suitable for CRAM-MD5, CRAM-SHA1, CRAM-SHA224,
CRAM-SHA256, CRAM-SHA384, CRAM-SHA512, CRAM-RIPEMD and DIGEST-MD5
methods. This will additionally store the clear text credentials and a
hex-encoded salted password for SCRAM methods. This allows the above
mentioned authentication mechanisms to work along with the PLAIN, LOGIN
and the SCRAM methods.

**-S** *salt*  
Specify a base64 encoded salt to be used when generating SCRAM password.
If not specified, this will be generated using libsodium/gsasl.

**-I** *iteration*  
Specify the iteration count to be used when generating SCRAM password.
The default is 4096.

**-D** *date_format*  
Delivery to a date folder instead of Maildir (Inbox) as per format
specification *date_format*. **vdelivermail**(8) uses **strftime**(3) to
process the date format. This format is maintained in the file
*folder.dateformat* in user's Maildir.

<!-- -->

    The format %b-%Y will cause emails to be delivered to Apr-2014 if the
    delivery date happens to be anytime in Apr 2014

**-l** *vacation_messsage_file*  
Sets up autoresponder for the user. It creates .qmail file in user's
homedir containing path to the autoresponder program vacation. If
vacation_message_file is specified as '**-**', autoresponder is removed.
If it is specified as '**+**', the text for autoresponder is taken from
STDIN. Any other value is taken as a file containing text for the
autoresponder.

The following options are bit flags in the gid int field. (pw_gid in
indimail or indibak)

**-t**  
Toggle the bit flags in the gid int field

**-u**  
Set no dialup flag.

**-d**  
Set no password changing flag for the user

**-p**  
Set no POP3 access flag.

**-w**  
Set no web mail access flag.

**-i**  
Set no IMAP4 access flag.

**-b**  
Set bounce mail flag.

**-r**  
Set no external relay flag.

**-a**  
Grant administrator privileges.

**-0**  
Reserved for future use.

**-1**  
Reserved for future use.

**-2**  
Reserved for future use.

**-3**  
Reserved for future use.

**-x **  
Clear all flags

The values of pw_gid corresponding to the above options are as below.

    Option	Value

    NO_PASSWD_CHNG	0x01
    NO_POP	0x02
    NO_WEBMAIL	0x04
    NO_IMAP	0x08
    BOUNCE_MAIL	0x10
    NO_RELAY	0x20
    NO_DIALUP	0x40
    QA_ADMIN	0x80
    V_USER0	0x100
    V_USER1	0x200
    V_USER2	0x400
    V_USER3	0x800
    V_USER4	0x2000
    V_USER6	0x8000

# RETURN VALUES

0 in case of success and non-zero in case of any failure.

# SEE ALSO
[vsetuserquota(1)](https://github.com/mbhangui/indimail-mta/wiki/1.vsetuserquota),
[vpasswd(1)](https://github.com/mbhangui/indimail-mta/wiki/1.vpasswd),
vmoddomlimits(1)
[resetquota(8)](https://github.com/mbhangui/indimail-mta/wiki/8.resetquota),
[vdelivermail(8)](https://github.com/mbhangui/indimail-mta/wiki/8.vdelivermail),
strftime(3)
[incrypt(1)](https://github.com/mbhangui/indimail-mta/wiki/1.incrypt),
crypt(3)
gsasl(1)
