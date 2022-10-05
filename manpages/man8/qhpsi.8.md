# NAME

qmail-queue - queue a mail message for delivery

# SYNOPSIS

**qmail-queue**

# DESCRIPTION

**qmail-queue** reads a mail message from descriptor 0. It then reads
envelope information from descriptor 1. It places the message into the
outgoing queue for future delivery by **qmail-send**. The default
outgoing queue is /var/indimail/queue. This can be changed by setting
environment variable QUEUEDIR to point to a path having a valid queue
created by the program **queue-fix**(8). **qmail-queue** is setuid to
uid of user *qmailq*.

The deposition and balancing of mail across multiple queues is
controlled by the following environment variables.

**QUEUE_BASE** The base directory having all the indimail queues. If this  
is not defined, the control file *queue_base* is used. This is typically
QMAILHOME/queue.

**QUEUE_START** This is a number which defines the first queue that  
should be used.

e.g. QUEUE_START=1 implies the first queue to be QMAILHOME/queue/queue1

**QUEUE_COUNT** This defines the number of queues that should be used for  
load balancing. **qmail-queue** used a random number to select a queue
in a multi-queue setup.

e.g. QUEUE_START=1, QUEUE_COUNT=5 implies 5 queues
QMAILHOME/queue/queue1, QMAILHOME/queue/queue2, ...,
QMAILHOME/queue/queue5

**MIN_FREE**  
This is the minimum free disk space that should be available in the
filesystem containing the queues. When free space goes below this value,
qmail-multi will return a temporary disk full error "qq write error or
disk full (#4.3.0)". This prevents **qmail-send** reaching a deadlock in
the case when disk becomes full and there are bounce messages to be
processed. **qmail-send** in this case keeps on retrying bounce message
which does not succeeed because of insufficient disk space to write the
bounce. This effectively stops processing of local and remote messages
and thus disk space never gets freed up. **qmail-multi** prevents this
from happening by accepting mails only when disk space greater than
MIN_FREE is present. It uses **statfs(2)** (**statvfs** on solaris) to
get the free space on the filesystem.

**qmail-queue** uses 151 as the directory split. It can be overriden by
environment variable **CONFSPLIT** upto a max of 151

The envelope information is an envelope sender address followed by a
list of envelope recipient addresses. The sender address is preceded by
the letter F and terminated by a 0 byte. Each recipient address is
preceded by the letter T and terminated by a 0 byte. The list of
recipient addresses is terminated by an extra 0 byte. If **qmail-queue**
sees end-of-file before the extra 0 byte, it aborts without placing the
message into the queue. If **USE_FSYNC** **USE_FDATASYNC** environment
variable is defined **qmail-queue** uses fsync(2) or fdatasync(2) to
sync the message file in *queue/mess* and the envelope in *queue/intd*
file as well. After creating a link to the envelope in *queue/todo* to
*queue/intd*, qmail-queue syncs the directory using the following two
methods.

-   BSD Style Synchronous Directory - This gets enabled if
    **USE_SYNCDIR** environment variable is defined. This forces
    directory syncing.

-   Using FSYNC - **qmail-queue** opens the file in **queue/todo** and
    uses the fsync(2) call to flush data buffers to the disk

-   Using FDATASYNC - **qmail-queue** opens the file in **queue/todo**
    and uses the fdatasync(2) instead of fsync(2) call to flush data
    buffers to the disk. fdatasync(2) is faster than fsync(2), but does
    not flush few of the file's metadata.

**qmail-queue**(8) communicates with **todo-proc**(8) when it places a
message in the outgoing queue using either of the two below methods.

**trigger** method - This is used when the environment variable
**DYNAMIC_QUEUE** is not set. Every queue in indimail has the path
*lock/trigger* pointing to a named pipe. When a message is queued,
**qmail-queue** writes a null byte to the pipe which causes
**todo-proc** to wake up and scan the *todo* subdirectory of the queue.
This is a disk intensive operation and can overwhelm **todo-proc** /
**qmail-send** under high injection rate conditions.

**message queue** method - This is used when the environment variable
**DYNAMIC_QUEUE** is set. Here **qmail-queue** communicates the inode
number and the todo subdirectory name using POSIX message queue
/queue*N*. Here *N* refers to the queue number (See **multi-queue**(7).
qmail-queue uses mq_open(3) to open the message queue. This method
avoids the need for **todo-proc** / **qmail-send** to scan the queue
subdirectories for new messages, thereby saving on disk IO for better
filesystem performance.

If the environment variable **ORIGINIPFIELD** is set, a
"X-Originating-IP" header will be added to every relayed mail.

If the environment variable **FASTQUEUE** is set, qmail-queue will
bypass QHPSI, ORIGINIPFIELD, extraqueue, removehaders, envheaders,
logheaders, mailarchive control files

# CONTROL FILES

**qmail-queue** use many control files to provide various features.

**extraqueue**  
If this control file exists, each line in the content is added as a
recipient to the recipient list. The environment variable **EXTRAQUEUE**
also does the same thing. The value of the environment variable
overrides the value in the control file. Also the environment variable
can be just one recipient. There is a potential for loops in case the
recipient is local and the local delivery has any kind of forwarding
rule which results in qmail-queue being invoked. If **EXTRAQUEUE** is
set but empty, the control will not be read.

**quarantine**  
If this control file exists, recipient list is replaced with its
content. The environment variable **QUARANTINE** also does the same
thing. The value of the environment variable overrides the value in the
control file. Additionally, comma separated list of original recipient
list is added to the header **X-Quarantine-ID**. If **QUARANTINE** is
set but empty, the control will not be read.

**envheaders**  
If this control file exists, **qmail-queue** passes all headers listed
in the control file to the queue along with the value. **qmail-local**
and **qmail-remote** will set environment variables corresponding to the
headers with the values. An optional length, separated by a ':', can be
appended to the name of the header. If length is specified, the
environment variable will be set only if the actual length of the header
value is less than or equal to this value. This will prevent emails with
extra long headers or malicious headers to exploit memory allocation on
the system. The environment variable **ENVHEADERS** can be set to use a
different name for this control file. If **ENVHEADERS** is set but
empty, the control file will not be read.

**logheaders**  
If this control file exists, **qmail-queue** writes all headers (along
with values) listed in the control file to file descriptor defined by
**LOGHEADERFD** environment variable. The file descriptor needs to be
open for write. You can open the file descriptor in the startup scripts
for **qmail-smtpd**, for example. If **LOGHEADERS** is set but empty,
the control file will not be read.

<!-- -->

     touch /tmp/header.log
     exec 45 >/tmp/header.log
     LOGHEADERFD=45

If the file descriptor is not open, logging of header will be silently
ignored. Logging of headers can be useful for debugging or logging
specific headers in log files. The environment variable **LOGHEADERS**
can be set to use a different name for this control file.

**removeheaders**  
If this control file exists, **qmail-queue** removes all headers listed
in the control file from the mail message on descriptor 0 before writing
it to the disk. The environment variable **REMOVEHEADERS** can be set to
use a different name for this control file. If **REMOVEHEADERS** is set
but empty, the control will not be read.

Every envelope recipient address should contain a username, an @ sign,
and a fully qualified domain name.

**qmail-queue** always adds a **Received** line to the top of the
message. **qmail-queue** keeps a copy of the **QQEH** environment
variable (if set), and passes it into the queue. **qmail-local** and
**qmail-remote** will prepend it to the headers of the email when it is
delivered.

**mailarchive**  
if this control file exists, its content can be used for rule based
archival. The environment variable **MAILARCHIVE** overrides the name of
the *mailarchive* control file. if **MAILARCHIVE** is set but empty, the
control file will not be read. A line in this control file can be of the
form

<!-- -->

     type:regexp:dest_mailbox

where *type* is **F** or **T**. If *type* is **F**, rule is appled on
the sender. If *type* is **T**, the rule is applied on the recipient.
*type* can be omitted to match all recipients. *regexp* is an expression
to match the address (sender or recipient as specfied by *type*) and
*dest_mailbox* is a valid email address. *regexp* can be omitted to
match any address. A **%** in *dest_mailbox* followed by u, d or e gets
replaced as below

     %u - user component in address without the '@' sign
     %d - domain component in address
     %e - email address

As stated above, the address used for matching *regexp* is the sender in
case type is **F**. For bounces, you can use \<\> to match a null
sender. e.g.

     F:<>:bounce_archive@example.com

When a rule matches a sender or any one of the recipients, the
*dest_mailbox* address after expansion will be added to the existing
recipient list. When a rule matches multiple recipients, only one email
address will be added to recipient list to avoid duplicates.

The below will make a copy all mails for domain *yourdomain* to
*archyourdomain*

    ::%u@arch%d

**originipfield**  
If this control file is set or if the environment variable
**ORIGINIPFIELD** is set, a "X-Originating-IP" header will be added to
every relayed mail. The environment variable **ORIGINIPFIELD** overrides
the control file **originipfield**.

**qmail-queue** does not inspect the message and does not enforce any
restrictions on its contents. However, the recipients probably expect to
see a proper header, as described in **qmail-header(5)**.

Programs included with qmail which invoke **qmail-queue** will invoke
the contents of **$QMAILQUEUE** instead, if that environment variable is
set.

# FILESYSTEM RESTRICTIONS

**qmail-queue** imposes two constraints on the queue structure: each
**mess** subdirectory must be in the same filesystem as the **pid**
directory; and each **todo** subdirectory must be in the same filesystem
as the **intd** directory.

# Qmail High Performance Scanner Interface

A large fraction of today's emails is infected by a virus or a worm. It
is necessary to recognize those malicious emails as soon as possible --
already in the DATA phase of the SMTP conversation and to reject them.

Typically, this is facilitated my means of **AMaViS**,
**qmail-scanner**, or **qscanq** which facilitate as "wrapper" of the
original qmail-queue program invoked by means of QMAILQUEUE path (
**qmail-multi**).

However -- in case of virus attacks -- those umbrella programs become
part of the problem itself due to their resource requirements.

Today's virus scanner -- in particluar Clam AV -- work in resource
efficient client/server mode (clamd/clamdscan) and include the feature
to detect virii/worms in the base64 encoded data stream. Thus, there is
no necessity to call additional programs (like reformime or ripmime)
except for the virus scanner itself.

The QHPSI extension for qmail-queue allows to call an arbitary virus
scanner directly, scanning the incoming data-stream on STDIN or it
allows plugins to be loaded from the /usr/lib/indimail/plugins
directory. This directory can be changed by defining **PLUGINDIR**
environment variable. QHPSI can be advised to pass multiple arguments to
the virus scanner for customization. To run external scanner or load
scanner plugins, **qmail-queue** calls **qhpsi**, a program setuid to
*qscand*. By default, **qhpsi** looks for the symbol *virusscan* to
invoke the scanner. The symbol can be changed by setting the environment
variable **QUEUE_PLUGIN_SYMB** to the desired symbol.

In order to use the QHPSI, the virus scanner has to have the following
qualifications:

a\) Correct interpretation of the base64 and perhaps the uudecoded data
in order to detect the virii/worms therein.

b\) Results have to be made available on stderr/stdout.

And perhaps:

c\) Suppression of 'negative' scan results.

Details on setting the virus scanner interface is given below.

**QHPSI** can be set either to the full path of a scanner or to a list
of plugins.

  
is set to full path of the virus scanner, i.e. QHPSI=/usr/bin/clamdscan.
If full path is not specified, **qmail-queue** will use execvp(2) to run
the scanner. Else it uses execv(2). Setting QHPSI environment variable
turns on the QHPSI interface. The Qmail High Performance Scanner
interface QHPSI also allows **qmail-queue** to read command line
arguments taken from the **QHPSI** environment to be used as a
call-interface for an external virus scanner:

<!-- -->

     QHPSI="clamdscan %s --quiet --no-summary"

Any **'%s'** in the **QHPSI** gets replaced with the message filename in
the queue's '*mess*' directory.

\[step\]  
is set to list of plugins starting with a keyword 'plugin:'.

<!-- -->

     QHPSI="plugin: clamd.so fsecure.so symantec.so"

Sets **qmail-queue** to load three plugins clamd, fsecure and symantec
from /usr/lib/indimail/plugins directory.

You can also use the plugin generic.so. generic.so plugin can use any
scanner defined by the **SCANCMD** environment variable.

     QHPSI="plugin: generic.so"
     SCANCMD="clamdscan %s --quiet --no-summary"

Any **'%s'** in the **SCANCMD** gets replaced with the message filename
in the queue's '*mess*' directory.

**QHPSIRC**  
To specify the return code of the virus scanner in case of an infection;
default is 1.

**QHPSIRN**  
To specify the return code of the virus scanner in case of no infection;
default is 0.

**REJECTVIRUS**  
If set to 1, infected mails will be bounced to sender. If set to 2,
infected mails will be blackholed. If set to 0, infected mails will be
accepted. Blackholing does not work if VIRUSFORWARD or QUARANTINE is
defined. Setting to a value > 2 will bounce infected mails to sender

**VIRUSFORWARD**  
Infected mails will be quarantined to the email defined by VIRUSFORWARD.
This will work only if **REJECTVIRUS** is not equal to 1. Setting
VIRUSFORWARD sets the **X-Quarantine-ID** containing the list of
original recipient list is added.

**QHPSIMINSIZE**  
The minimal size of the message to invoke the virus scanner; default
is 0. A typical choice would be QHPSIMISIZE=10000 (\~10k).

**QHPSIMAXSIZE**  
The maximal size of the message to invoke the virus scanner; default is
unrestricted. A typical choice would be QHPPIMAXSIZE=1000000 (\~1M).

When QHPSI is enabled **qmail-queue** adds the header X-QHPSI, the value
of which is either 'infected' or 'clean' (depending on whether the mail
as identifed as infected or not).

# EXIT CODES

**qmail-queue** does not print diagnostics. It exits 0 if it has
successfully queued the message. It exits between 1 and 99 if it has
failed to queue the message.

All **qmail-queue** error codes between 11 and 40 indicate permanent
errors:

**11**  
Address too long.

**31**  
Mail server permanently refuses to send the message to any recipients.
(Not used by **qmail-queue**, but can be used by programs offering the
same interface.)

**32**  
Spam or Junk Mail threshold exceeded. This is returned when a spam
filter like **bogofilter** is used (SPAMFILTER is defined) and the mail
is identified as spam.

**33**  
Message contains a virus.

**34**  
Message contains banned attachments

**88**  
Custom error (=bounce) messages. You have to write the error message to
STDERR and exit 88, in order to use the custom message. Format of the
message:

Dthis is a custom fatal error message

Zthis is a custom temporary failure message

All other **qmail-queue** error codes indicate temporary errors:

**51**  
Out of memory.

**52**  
Timeout.

**53**  
Write error; e.g., disk full.

**54**  
Unable to read the message or envelope.

**55**  
Unable to read a configuration file.

**56**  
Problem making a network connection from this host. (Not used by
**qmail-queue**.)

**61**  
Problem with the qmail home directory.

**62**  
Problem with the queue directory.

**63**  
Problem with queue/pid.

**64**  
Problem with queue/mess.

**65**  
Problem with queue/intd.

**66**  
Problem with queue/todo.

**67**  
Problem with uids/gids.

**71**  
Mail server temporarily refuses to send the message to any recipients.
(Not used by **qmail-queue**.)

**72**  
Connection to mail server timed out. (Not used by **qmail-queue**.)

**73**  
Connection to mail server rejected. (Not used by **qmail-queue**.)

**74**  
Connection to mail server succeeded, but communication failed. (Not used
by **qmail-queue**.)

**79**  
Envelope format error.

**81**  
Internal bug; e.g., segmentation fault.

# Notes

Samples with clamd/clamdscan:

Here is a typical sample how to customize QHPSI together with Clam AV
(clamd/clamdscan) for a tcpserver tcp.smtpd file:

:allow,QHPSI='/usr/bin/clamdscan %s --quiet --no-summary'

Comments:

\- The path of 'clamdscan' can be omitted, because it is in the standard
path (/usr/bin). - In the configuration file clamav.conf, the option
'ScanMail' has to be enabled; clamd has to run as 'root'. - The argument
QHPSI='/usr/bin/clamdscan %s --quiet --no-summary' tells Clam AV to just
provide the return status and print nothing on the stdout. - The
argument QHPSIRC is not necessary, because 'clamdscan' return with
'RC=1' (the default) in case a virus infection is recognized.

Sample with McAfee's uvscan:

:allow,QHPSI='/usr/bin/uvscan
--secure',QHPSIMAXSIZE='9000000',QHPSIRC='13'

Comments:

\- The path of 'uvscan' is '/usr/local/bin' and can be ommitted. -
'uvscan' returns with RC=13 in case a virus is found, therefore, QHPSIRC
has to provide this value. - The virus scanning is omitted, if the size
of the message exceeds 9.000.000 byte, \~ 8.5MB.

You can also set these variables outside tcp.smtp. e.g. # echo
/usr/bin/clamdscan %s --quiet --no-summary \\ \>
/service/qmail.smtpd.25/variables/QHPSI

# Compliance

**Basel II** *International*  
Affects - International Banking

Basel II is an international banking accord that replaces the original
Basel agreement of 1988. The accord brings in a major shift in the way
that financial institutions assess and manage risk in relation to
investments.

Given that the emphasis is in the main risk assessment, the impact on
emails is likely to be the requirement to retain all emails relating to
a trade for a period of not less than 5 years, starting from January
2003. Financial institutions must ensure that data and communication is
secure, accessible and accurate.

**Canadian Privacy Act** *Canada*  
Affects - This policy is applicable to anyone who is storing any
personal data.

The Privacy Act was established to protect the personal information of
individuals collected by the government. It also gives these individuals
the right to access this information. It is a law governing how private
sector organizations collect, use and disclose personal information in
the course of commercial business.

In order to comply with the Canadian Privacy Act, a law which guarantees
individuals access to public records kept by government agencies, an
efficient archiving system for compliance is a must. Email is a public
record, just like any other document, it is vital that a system is in
place to control the increasing amount of email data - in addition to
the ability to quickly respond to compliance requests.

**Data Proection Act 1988** *EU*  
Affects - This policy is applicable to anyone who is storing any
personal data.

The purpose of the act is to protect the individual rights and freedoms
of persons; especially their right to privacy with respect to the
processing of personal data.

Given that email is a major medium for exchange and storage of personal
information, principles 5 & 7 effectively rule out all current mail
server platforms as effective means for storing personal data. Only a
purpose built archiving system can meet these requirements. Furthermore,
given the individuals right to issue “Subject Access Request”, SAR’s,
detailed search capabilities are required within an archive repository
to support these requirements in a cost effective manner. A standard
mail server platform does not meet these requirements.

**EU Data Protection Directive 95/46/FC**  
*All organizations, members of EU member states* Affects - All
organizations, members of EU member states

The European Union adopted a Directive 95/46/EC on the protection of
individuals with regard to the processing of personal data and on the
free movement of such data ("data protection directive"). A key
objective of the data protection Directive was to allow the free flow of
personal data between Member States by harmonizing the level of adequate
protection granted to individuals. Similar to the UK Data Protection Act
the principles of security and retention of data for only as long as is
required are common.

The need for a comprehensive email archiving solution is clear. The Data
Controller must implement appropriate technical and organizational
measures to protect personal data against accidental or unlawful
destruction or accidental loss, alteration, unauthorized disclosure or
access – such elements cannot be provided by generic mail servers as
already indicated by compliance with the UK Data Protection Act.

**Federal Information Security Management Act (FISMA)** *USA*  
Affects - United States Federal, State & Local Government

Federal Information Security Management Act (FISMA) places the onus
squarely on agencies and their partners to develop information security
risk assessments and mitigation strategies. It defines three security
objectives for information and information systems (Confidentiality,
Integrity and Availability) and requires every government agency to
secure the information and information systems that support its
operations and assets, including those provided or managed by another
agency, contractor, or other source. As part of FISMA compliance,
agencies and departments should implement ways to track the contents of
all outgoing emails.

Email is a prime medium for exchange and storage of company records.
Storage in the mail-server does not protect against falsification, nor
does it protect against accidental loss or malicious removal. A purpose
built email archive system will ensure that relevant data can be
maintained for the desired retention period and maintain integrity of
the records through tamper-proof mechanisms. Furthermore, the system
will provide easy search access to recover data if required by an
external auditor.

**Federal Rules of Civil Procedure (FRCP)** *USA*  
Affects - Any organization in any industry that has the potential of
being involved in litigation in the U.S. Federal Court system.

The amendments, which went into effect on December 1, 2006, mandate that
companies be prepared for electronic discovery. The organization must
know where their data is, how to retrieve it, how to meet data requests
and they must determine what data will not be subject to search.

Organizations that do not have an automated system in place to help them
effectively store, search and retrieve email data in real-time face
paying high costs for “rush job” discovery requests. In some instances,
failure to produce the requested data in a timely fashion may even lead
to the loss of a lawsuit.

**Financial Services Act 198, regulated by FSA** *UK*  
Affects - Financial Services Industry Sector

The Financial Services Act was passed to consolidate the regulatory
authority of numerous agencies in the United Kingdom. The FSA (Financial
Services Authority) was created, which is an agency with broad
regulatory powers to govern the financial industry. Whilst the act
itself is not specific with regard to email retention, the FSA has
imposed some guidance in relation to records retention. For example, in
relation to guidance on Money Laundering, records relating to
transactions, reports and “information not acted on” must be retained
for a period of 5 years.

Financial organizations need to review their compliance with FSA
guidance in relation to the email. Given the need to retain records for
varying numbers of years, a dedicated email archive store is required to
ensure that that these requirements are met.

**Freedom of Information Act (FOIA)** *USA*  
Affects - United States Federal, State & Local Government

Freedom of Information Act requires that federal agencies disclose their
records to anyone making a written request. The speed and economy of
email often makes it the preferred means of delivery, carrying risks
that the wrong information might be sent or the wrong recipient
addressed. Because email has become so prevalent for interdepartmental
communications, security of communications has become a serious concern.

In order to comply with the FOI, a law guaranteeing individuals access
to public records kept by government agencies, an efficient archiving
system for compliance is a must. Email is a public record, just like any
other document, it is vital that a system is in place to control the
increasing amount of email data. In addition to the ability to quickly
respond to compliance requests

**Freedom of Information Act (in force January 2005)** *UK*  
Affects - All UK Government Organizations

The Freedom of information Act gives anyone the right to request
information from a government organization (including central and local
government, the health sector, police and armed forces, the education
sector and other public bodies), about any subject that they are
interested in.

It is clear that organizations reliant upon existing email technology
will not be able to adequately meet the SAR (Subject Access Requests) in
a timely and cost-effective manner. A centralized email archive store
will address all these issues, ensuring that those covered by the FOI
can meet their obligations.

**The Gramm-Leach-Bliley Act (GLB)** *US Financial Institutions*  
Affects - US Financial Institutions

The GLB Act applies to “financial institutions” – businesses that offer
financial products or services to individuals to be used primarily for
their personal, family, or household purposes. Financial institutions
include, for example, banks, securities firms and insurance companies;
such entities are covered by the SEC (Securities and Exchange
Commission). Businesses that provide many other types of financial
products and services to consumers fall under jurisdiction of the FTC
(Federal Trade Commission) for the purposes of enforcing GLB.

Violation of GLBA may result in a civil action brought by the U.S.
Attorney General. The penalties include those for the financial
institution of up to $100,000 for each violation. In addition, “the
officers and directors of the financial institution shall be subject to,
and shall be personally liable for, a civil penalty of not more than
$10,000 for each such violation”. Criminal penalties may include up to 5
years in prison.

Today, the vast majority of organizations use email to communicate
internally and as a vehicle for the exchange of documents and
correspondence between businesses and consumers. Since personal
financial information can be transmitted by and retained in electronic
formats, it is critical to ensure that the management of such records
complies with GLB.

**Health Insurance Portability & Accountability Act (HIPAA)** *USA*  
Affects - Virtually all organizations that deal with electronic patient
healthcare information are affected.

All patient information, authorizations, policies, procedures and
contracts with business associates must be retained for at least 6
years. Information must be stored in robust data centers that provide
minimum guarantees uptime and very high security. Anyone who obtains and
discloses information with the intent to sell, transfer or use it for
commercial gain or malicious harm can face penalties of up to $250K in
fines and 10 years in jail.

All patient information, authorizations, policies, procedures and
contracts with business associates must be retained for at least 6
years.

**IRS Circular 230** *USA*  
Affects - All Financial Services Organizations/Departments

The new Circular 230 regulations issued by the Treasury Department were
effective on June 20, 2005 in response to some situations in which tax
professionals issued tax advice or opinions to clients so that the
clients would have penalty protection, even though the advice or
opinions were based upon facts, assumptions, or representations that
were not reasonable. These new regulations established very high
standards that a tax advisor must meet if he or she wishes to provide a
client with written tax advice that may be relied upon for tax penalty
protection. Circular 230 prescribes standards of practice for lawyers
and accountants before the Internal Revenue Service, including ethical
and professional responsibilities.

The need for Disclaimers - As a result of the Circular 230 regulations,
any written tax advice (including tax advice included in an email or
other form of electronic written communication) must include a prominent
disclaimer. The disclaimer must be near the top of an opinion in a
typeface the same size or larger than the typeface of the tax advice.
Exclaimer Mail Utilities helps ensure regulation compliance. For
example, Circular 230 requires that the disclaimer must be inserted
prior to the body of the email, and at a larger font size. Exclaimer
Mail Utilities handles this requirement with ease.

**MiFID (Markets in Financial Instruments Directives)** *EU*  
Affects - EU financial markets - Investment banks, Portfolio Managers,
Stockbrokers, Broker Dealers, Corporate Finance Firms

MiFID – the Markets in Financial Instruments Directive – comes into
effect on 1 November 2007, when it will replace the existing Investment
Services Directive (ISD). MiFID extends the coverage of the current ISD
and introduces new and more extensive requirements that firms will have
to adapt to, in particular for their conduct of business and internal
organization.

Email is a prime medium for exchange and storage of company records.
Storage in the mail-server does not protect against falsification, nor
does it protect against accidental loss or malicious removal. A purpose
built email archive system will ensure that relevant data can be
maintained for the desired retention period and maintain integrity of
the records through tamper-proof mechanisms. Furthermore, the system
will provide easy search access to recover data if required by an
external auditor.

**PIPEDA (Personal Information Protection and Electronic Documents Act)**  
*Canada* Affects - This policy is applicable to anyone who is storing
any personal data.

The Personal Information Protection and Electronic Documents Act is a
Canadian law designed to ensure that personal information collected by
businesses will be kept secure and will only be collected, used and
given out under a strict set of circumstances. The Act, based on ten
privacy principles was developed by the Canadian Standards Association.

In order to comply with the PIPEDA an effective archiving system for
compliance is a must. Email is a public record, just like any other
document, it is vital that a system is in place to control the
increasing amount of email data. In addition to the ability to quickly
respond to compliance requests

**The Public Information Act, Texas State** *USA, Texas State*  
Affects - Anyone who is storing public records kept by government
agencies.

Texas Government Code, Chapter 552, gives anyone the right to access
government records; and an officer for public information and the
officer's agent may not ask why you want them. All government
information is presumed to be available to the public. Certain
exceptions may apply to the disclosure of the information. Governmental
bodies shall promptly release requested information that is not
confidential by law, either constitutional, statutory, or by judicial
decision, or information for which an exception to disclosure has not
been sought.

In order to comply with the Public Information Act, a law guaranteeing
individuals access to public records kept by government agencies, an
efficient archiving system for compliance is a must. Email is a public
record, just like any other document, it is vital that a system is in
place to control the increasing amount of email data. In addition to the
ability to quickly respond to compliance requests

**Sarbanes-Oxley 2002** *USA*  
Affects - All US public companies and many private organizations, and
any UK companies trading on US stock exchange.

Sarbanes Oxley is all about corporate governance. It came as a result of
the large corporate financial scandals involving Enron, WorldCom, Global
Crossing and Arthur Andersen. Effective in 2004, all publicly-traded
companies are required to submit an annual report of the effectiveness
of their internal accounting controls to the US Securities and Exchange
Commission (SEC). Essentially, SOX legislates what used to be IT
security best practices. The major provisions of the Sarbanes Oxley Act
(SOX) include criminal and civil penalties. Anyone who knowingly alters,
falsifies, destroys, or otherwise tampers with a document or record can
be fined and/or imprisoned for up to 20 years.

Specifically all relevant audit-related documentation must be retained
for a period of at least seven years. This includes contracts, policies,
authorizations, verifications, recommendations, performance reviews and
financial data. SOX also addresses the need for companies to effectively
manage risk in all its forms—including ensuring that data residing on
corporate computers is adequately archived and protected from damage or
tampering. To comply with these needs, an effective archiving system is
needed

**SEC Rule 17a-4/ NASD 3010 (Securities Exchange Act 1934)** *US, UK*  
Affects - All US Financial institutions and UK organizations trading on
the NYSE

Among the most visible record keeping regulations are those imposed by
SEC and related exchanges on communication between securities
traders/brokers and the public. SEC rules 17a-3 and 17a-4 require
broker-dealers to create, and preserve in an accessible manner, a
comprehensive record of each securities transaction they effect and of
their securities business in general.

The US Financial Services market is perhaps one of the most heavily
regulated markets in the world when it comes to document and email
archiving. All US financial organizations and any UK organizations that
trade on the NYSE are required to meet these regulations. The member,
broker, or dealer must have in place an audit system providing for
accountability regarding inputting of records required to be maintained
and preserved pursuant to Rule 17a-3 and Rule 17a-4 to electronic
storage media and inputting of any changes made to every original and
duplicate record maintained and preserved thereby.

a\) At all times, a member, broker, or dealer must be able to have the
results of such audit system available for examination by the staffs of
the Commission and the self-regulatory organizations of which the broker
or dealer is a member. b) The audit results must be preserved for the
time required for the audited records. The need to guarantee capture,
store and maintain messages in a non-erasable manner is a key
requirement that mail servers or indeed home grown archive systems
cannot deliver. Speed of retrieval is also a key factor when dealing
with Legal Discovery orders. Noncompliance is not an option with huge
fines in the region of several million dollars being leveled at
organizations.

**UK Companies Act 1985** *UK*  
Affects - All private and public companies

Every company must keep accounting records which sufficiently show and
explain the company’s transactions that (a) disclose with reasonable
accuracy, at any time, the financial position of the company at that
time, and (b) enable the directors to ensure that any balance sheet and
profit and loss account prepared under this Part complies with the
requirements of this Act. A company’s accounting records shall be kept
at its registered office or such other place as the directors think fit,
and shall at all times be open to inspection by the company’s officers.
From the date on which the record is made, private companies must retain
this information for 3 years and public companies must retain it for 6
years.

Email is a prime medium for exchange and storage of company records.
Storage in the mail-server does not protect against falsification, nor
does it protect against accidental loss or malicious removal. A purpose
built email archive system will ensure that relevant data can be
maintained for the desired retention period and maintain integrity of
the records through tamper-proof mechanisms. Furthermore, the system
will provide easy search access to recover data if required by an
external auditor.

**UK Companies Act 2006 (amended 2007)** *UK*  
Affects - All private and public companies

In addition to the requirements of the UK Companies Act 1985, every
company should list its company registration number, place of
registration and registered office address on its website as a result of
an update to the legislation of 1985. The information, which must be in
legible characters, should also appear on order forms and in emails.
Such information is already required on 'business letters' but the duty
is being extended to websites, order forms and electronic documents.

Need for Disclaimer - If your business is a private or public limited
company or a Limited Liability Partnership, the Companies Act 1985
requires all of your business emails (and your letterhead and order
forms) to include the following details in legible characters:

o Your company registration number; o Your place of registration (e.g.
Scotland or England & Wales) o Your registered office address

This information should also appear on your company's website. Failure
to comply with these requirements puts a company at risk of a fine of up
to £1000.

# SEE ALSO
[addresses(5)](https://github.com/mbhangui/indimail-mta/wiki/addresses.5),
[envelopes(5)](https://github.com/mbhangui/indimail-mta/wiki/envelopes.5),
[qmail-header(5)](https://github.com/mbhangui/indimail-mta/wiki/qmail-header.5),
[qmail-inject(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-inject.8),
[qmail-control(5)](https://github.com/mbhangui/indimail-mta/wiki/qmail-control.5),
[queue-fix(8)](https://github.com/mbhangui/indimail-mta/wiki/queue-fix.8),
[qmail-rm(1)](https://github.com/mbhangui/indimail-mta/wiki/qmail-rm.1),
[qmail-qread(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-qread.8),
[qmail-qmqpc(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-qmqpc.8),
[qmail-send(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-send.8),
[qmail-smtpd(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-smtpd.8),
[qmail-internals(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-internals.8),
[qmail-multi(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-multi.8),
[qmail-spamfilter(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-spamfilter.8),
[qmail-nullqueue(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-nullqueue.8),
[qmail-direct(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-direct.8),
[multi-queue(7)](https://github.com/mbhangui/indimail-mta/wiki/multi-queue.7),
fsync(2)
fdatasync(2)
mq_open(3)
[qmail-queue-clients(7)](https://github.com/mbhangui/indimail-mta/wiki/qmail-queue-clients.7)
