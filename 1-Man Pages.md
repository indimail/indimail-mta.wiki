# INTRODUCTION

This page documents 363 manuals for indimail, indimail-mta and associated software, and 158 manuals for API. They are listed under the below standard man page sections. These manuals have been converted from the original UNIX man pages using [pandoc](https://pandoc.org/). This page and the conversion to markdown have been done using a script named `man2md`. If your project has large number of man pages, you can use man2md to generate the markdown formatted pages and upload them to github. It is provided 'as is' with no implied warranty. You will have to modify it for your project

 [Section 1 - General Commands](#section-1---general-commands)  
 [Section 8 - System Administration Commands and Daemons](#section-8---system-administration-commands-and-daemons)  
 [Section 5 - File Formats and Conventions](#section-5---file-formats-and-conventions)  
 [Section 7 - Miscellaneous](#section-7---miscellaneous)  
 [Section 3 - Library Functions](#section-3---library-functions)
 [man2md source code](#man2md-source-code)

## Section 1 - General Commands

### daemontools
9 manuals  

[inotify (1)](https://github.com/mbhangui/indimail-mta/wiki/1.inotify) - monitor file system events  
[multipipe (1)](https://github.com/mbhangui/indimail-mta/wiki/1.multipipe) - supervise a pipeline of commands  
[qfilelog (1)](https://github.com/mbhangui/indimail-mta/wiki/1.qfilelog) - log messages to a single file  
[qlogselect (1)](https://github.com/mbhangui/indimail-mta/wiki/1.qlogselect) - selectively copy entries from a qmail log file  
[spipe (1)](https://github.com/mbhangui/indimail-mta/wiki/1.spipe) - supervise a pipeline of commands  
[svps (1)](https://github.com/mbhangui/indimail-mta/wiki/1.svps) - prints the status of all services started by svscan  
[tai2tai64n (1)](https://github.com/mbhangui/indimail-mta/wiki/1.tai2tai64n) - convert TAI timestamps to TAI64N  
[tai64n2tai (1)](https://github.com/mbhangui/indimail-mta/wiki/1.tai64n2tai) - convert TAI64N timestamps to TAI  
[teepipe (1)](https://github.com/mbhangui/indimail-mta/wiki/1.teepipe) - copy stdin to a program and stdout  
  
### ucspi-tcp
18 manuals  

[addcr (1)](https://github.com/mbhangui/indimail-mta/wiki/1.addcr) - inserts a CR (015) before each LF (012)  
[argv0 (1)](https://github.com/mbhangui/indimail-mta/wiki/1.argv0) - runs a program with a specified 0th argument.  
[date@ (1)](https://github.com/mbhangui/indimail-mta/wiki/1.date@) - prints the date on a remote host.  
[delcr (1)](https://github.com/mbhangui/indimail-mta/wiki/1.delcr) - removes a CR (015) at the end of each line of input, if a CR is present.  
[dotls (1)](https://github.com/mbhangui/indimail-mta/wiki/1.dotls) - Generic TLS/SSL protocol wrapper for non-TLS programs  
[finger@ (1)](https://github.com/mbhangui/indimail-mta/wiki/1.finger@) - gets user information from a remote host.  
[fixcrio (1)](https://github.com/mbhangui/indimail-mta/wiki/1.fixcrio) - inserts missing CRs at the ends of lines.  
[http@ (1)](https://github.com/mbhangui/indimail-mta/wiki/1.http@) - gets a web page from a remote host.  
[mconnect (1)](https://github.com/mbhangui/indimail-mta/wiki/1.mconnect) - connects to a remote SMTP server.  
[mconnect-io (1)](https://github.com/mbhangui/indimail-mta/wiki/1.mconnect-io) - connects to a remote SMTP server.  
[rblsmtpd (1)](https://github.com/mbhangui/indimail-mta/wiki/1.rblsmtpd) - blocks mail from RBL-listed sites for any SMTP server that can run under tcpserver (1)  
[recordio (1)](https://github.com/mbhangui/indimail-mta/wiki/1.recordio) - records the input and output of a program.  
[tcpcat (1)](https://github.com/mbhangui/indimail-mta/wiki/1.tcpcat) - prints data from a remote host.  
[tcpclient (1)](https://github.com/mbhangui/indimail-mta/wiki/1.tcpclient) - creates an outgoing TCP IPv4 or IPv6 connection.  
[tcprules (1)](https://github.com/mbhangui/indimail-mta/wiki/1.tcprules) - compiles rules for tcpserver (1).  
[tcprulescheck (1)](https://github.com/mbhangui/indimail-mta/wiki/1.tcprulescheck) - checks tcprules  
[tcpserver (1)](https://github.com/mbhangui/indimail-mta/wiki/1.tcpserver) - accepts incoming TCP connections.  
[who@ (1)](https://github.com/mbhangui/indimail-mta/wiki/1.who@) - prints the list of active users on a remote host.  
  
### indimail-mta
92 manuals  

[822addr (1)](https://github.com/mbhangui/indimail-mta/wiki/1.822addr) - extract 822 headers with values from email.  
[822body (1)](https://github.com/mbhangui/indimail-mta/wiki/1.822body) - print the body of a mail message  
[822bodyfilter (1)](https://github.com/mbhangui/indimail-mta/wiki/1.822bodyfilter) - filter message body through a program.  
[822date (1)](https://github.com/mbhangui/indimail-mta/wiki/1.822date) - print the date in a mail message  
[822field (1)](https://github.com/mbhangui/indimail-mta/wiki/1.822field) - print the value of a header field in a mail message  
[822fields (1)](https://github.com/mbhangui/indimail-mta/wiki/1.822fields) - extract 822 field values from email headers.  
[822header (1)](https://github.com/mbhangui/indimail-mta/wiki/1.822header) - print the header of a mail message  
[822headerfilter (1)](https://github.com/mbhangui/indimail-mta/wiki/1.822headerfilter) - filter message header through a program.  
[822headerok (1)](https://github.com/mbhangui/indimail-mta/wiki/1.822headerok) - Check if email message header is 822-compliant.  
[822print (1)](https://github.com/mbhangui/indimail-mta/wiki/1.822print) - print a mail message  
[822received (1)](https://github.com/mbhangui/indimail-mta/wiki/1.822received) - print the Received fields in a mail message  
[autoresponder (1)](https://github.com/mbhangui/indimail-mta/wiki/1.autoresponder) - Rate and time limited autoresponder for qmail/indimail  
[batv (1)](https://github.com/mbhangui/indimail-mta/wiki/1.batv) - Bounce Address Tag Validation Tester for indimail-mta  
[bouncesaying (1)](https://github.com/mbhangui/indimail-mta/wiki/1.bouncesaying) - perhaps bounce each incoming message  
[cdbdump (1)](https://github.com/mbhangui/indimail-mta/wiki/1.cdbdump) - read cdb in stdin and print database in cdbmake format.  
[cdbget (1)](https://github.com/mbhangui/indimail-mta/wiki/1.cdbget) - search for records in cdb  
[cdbgetm (1)](https://github.com/mbhangui/indimail-mta/wiki/1.cdbgetm) - search for multiple records matching a key in cdb  
[cdbmake (1)](https://github.com/mbhangui/indimail-mta/wiki/1.cdbmake) - write cdb by reading series of encoded records on input  
[cdbstats (1)](https://github.com/mbhangui/indimail-mta/wiki/1.cdbstats) - read cdb on stdin and print statistics  
[cdbtest (1)](https://github.com/mbhangui/indimail-mta/wiki/1.cdbtest) - read cdb on stdin and test it.  
[checkaddr (1)](https://github.com/mbhangui/indimail-mta/wiki/1.checkaddr) - match address in 822addr output  
[checkdomain (1)](https://github.com/mbhangui/indimail-mta/wiki/1.checkdomain) - match domain in 822addr output  
[cidr (1)](https://github.com/mbhangui/indimail-mta/wiki/1.cidr) - convert an ip Range to CIDR  
[columnt (1)](https://github.com/mbhangui/indimail-mta/wiki/1.columnt) - align columns in a table  
[condredirect (1)](https://github.com/mbhangui/indimail-mta/wiki/1.condredirect) - perhaps redirect mail to another address  
[condtomaildir (1)](https://github.com/mbhangui/indimail-mta/wiki/1.condtomaildir) - feed message to program and perhaps store message  
[datemail (1)](https://github.com/mbhangui/indimail-mta/wiki/1.datemail) - insert local time in RFC 822 Date header before injecting mail  
[dnsblcheck (1)](https://github.com/mbhangui/indimail-mta/wiki/1.dnsblcheck) - check ip address in DNS blacklist database  
[dnscname (1)](https://github.com/mbhangui/indimail-mta/wiki/1.dnscname) - do CNAME dns lookup for a FQDN  
[dnsfq (1)](https://github.com/mbhangui/indimail-mta/wiki/1.dnsfq) - retrieve AAAA and A records for a fqdn  
[dnsmxip (1)](https://github.com/mbhangui/indimail-mta/wiki/1.dnsmxip) - retrieve mail exchanger records for a fqdn  
[dnsptr (1)](https://github.com/mbhangui/indimail-mta/wiki/1.dnsptr) - do a PTR lookup and display retrieved fqdn  
[dnstlsarr (1)](https://github.com/mbhangui/indimail-mta/wiki/1.dnstlsarr) - DANE/TLSA RR Tester. Display TLSA RR record for a host  
[dot-forward (1)](https://github.com/mbhangui/indimail-mta/wiki/1.dot-forward) - read a dot-forward file under qmail  
[drate (1)](https://github.com/mbhangui/indimail-mta/wiki/1.drate) - rate control email delivery for domains  
[except (1)](https://github.com/mbhangui/indimail-mta/wiki/1.except) - reverse the exit code of a program  
[fastforward (1)](https://github.com/mbhangui/indimail-mta/wiki/1.fastforward) - forward mail according to a cdb database  
[filterto (1)](https://github.com/mbhangui/indimail-mta/wiki/1.filterto) - perhaps redirect mail to another address  
[forward (1)](https://github.com/mbhangui/indimail-mta/wiki/1.forward) - forward new mail to one or more addresses.  
[ifaddr (1)](https://github.com/mbhangui/indimail-mta/wiki/1.ifaddr) - check if address appears in a field in a message.  
[iftocc (1)](https://github.com/mbhangui/indimail-mta/wiki/1.iftocc) - check for blind carbon copies  
[iftoccfrom (1)](https://github.com/mbhangui/indimail-mta/wiki/1.iftoccfrom) - check if recipient is listed in To, CC or From field in a message  
[inewaliases (1)](https://github.com/mbhangui/indimail-mta/wiki/1.inewaliases) - create a forwarding database from /etc/aliases  
[maildir2mbox (1)](https://github.com/mbhangui/indimail-mta/wiki/1.maildir2mbox) - move mail from a maildir to an mbox  
[maildircmd (1)](https://github.com/mbhangui/indimail-mta/wiki/1.maildircmd) - pipe a maildir through a command  
[maildirdeliver (1)](https://github.com/mbhangui/indimail-mta/wiki/1.maildirdeliver) - deliver a mail message to a maildir  
[maildirqmtp (1)](https://github.com/mbhangui/indimail-mta/wiki/1.maildirqmtp) - send a maildir through QMTP  
[maildirserial (1)](https://github.com/mbhangui/indimail-mta/wiki/1.maildirserial) - send a maildir through a client  
[maildirsize (1)](https://github.com/mbhangui/indimail-mta/wiki/1.maildirsize) - print Maildir++ quota usage of a Maildir  
[maildirsmtp (1)](https://github.com/mbhangui/indimail-mta/wiki/1.maildirsmtp) - send a maildir through SMTP  
[mailsubj (1)](https://github.com/mbhangui/indimail-mta/wiki/1.mailsubj) - send a mail message with a subject line  
[matchup (1)](https://github.com/mbhangui/indimail-mta/wiki/1.matchup) - collect information on messages and deliveries  
[mbox2maildir (1)](https://github.com/mbhangui/indimail-mta/wiki/1.mbox2maildir) - move mail from a mbox to a maildir  
[new-inject (1)](https://github.com/mbhangui/indimail-mta/wiki/1.new-inject) - preprocess a mail message  
[newinclude (1)](https://github.com/mbhangui/indimail-mta/wiki/1.newinclude) - create a binary mailing list from an :include: file  
[plugtest (1)](https://github.com/mbhangui/indimail-mta/wiki/1.plugtest) - test qmail-smtpd plugins  
[predate (1)](https://github.com/mbhangui/indimail-mta/wiki/1.predate) - prepend RFC 822 compliant Date header to data  
[preline (1)](https://github.com/mbhangui/indimail-mta/wiki/1.preline) - prepend lines to message  
[printforward (1)](https://github.com/mbhangui/indimail-mta/wiki/1.printforward) - print the instructions in a forwarding database  
[printmaillist (1)](https://github.com/mbhangui/indimail-mta/wiki/1.printmaillist) - print the contents of a binary mailing list  
[qaes (1)](https://github.com/mbhangui/indimail-mta/wiki/1.qaes) - qmail/IndiMail AES Encryption/Decryption Utility  
[qarf (1)](https://github.com/mbhangui/indimail-mta/wiki/1.qarf) - qmail/IndiMail Abuse Report Format Generator  
[qbase64 (1)](https://github.com/mbhangui/indimail-mta/wiki/1.qbase64) - base64 encode/decode data and print to standard output  
[qdane (1)](https://github.com/mbhangui/indimail-mta/wiki/1.qdane) - qmail DANE/TLSA RR verification daemon  
[qfrontend (1)](https://github.com/mbhangui/indimail-mta/wiki/1.qfrontend) - frontend for executing qmail-qfilter filters  
[qmail-cat (1)](https://github.com/mbhangui/indimail-mta/wiki/1.qmail-cat) - concatenate files and print on the standard output  
[qmail-qfilter (1)](https://github.com/mbhangui/indimail-mta/wiki/1.qmail-qfilter) - front end for qmail-multi that does filtering  
[qmail-rm (1)](https://github.com/mbhangui/indimail-mta/wiki/1.qmail-rm) - remove mails from Queue  
[qmaildirmake (1)](https://github.com/mbhangui/indimail-mta/wiki/1.qmaildirmake) - create a maildir for incoming mail  
[qmaildirwatch (1)](https://github.com/mbhangui/indimail-mta/wiki/1.qmaildirwatch) - look for new mail in a maildir  
[qnotify (1)](https://github.com/mbhangui/indimail-mta/wiki/1.qnotify) - respond to Message Disposition Notifications  
[qreceipt (1)](https://github.com/mbhangui/indimail-mta/wiki/1.qreceipt) - respond to delivery notice requests  
[qtop (1)](https://github.com/mbhangui/indimail-mta/wiki/1.qtop) - display queue load for indimail-mta (qscheduler) running in IPC mode  
[relaytest (1)](https://github.com/mbhangui/indimail-mta/wiki/1.relaytest) - test if a host is an open relay  
[replier (1)](https://github.com/mbhangui/indimail-mta/wiki/1.replier) - In dot-qmail, run a program to reply to an address  
[replier-config (1)](https://github.com/mbhangui/indimail-mta/wiki/1.replier-config) - The replier-config Program  
[rrforward (1)](https://github.com/mbhangui/indimail-mta/wiki/1.rrforward) - round-robin message delivery  
[rrt (1)](https://github.com/mbhangui/indimail-mta/wiki/1.rrt) - respond to Return Receipts  
[serialcmd (1)](https://github.com/mbhangui/indimail-mta/wiki/1.serialcmd) - Pipe files through a command  
[serialqmtp (1)](https://github.com/mbhangui/indimail-mta/wiki/1.serialqmtp) - blast files across QMTP  
[serialsmtp (1)](https://github.com/mbhangui/indimail-mta/wiki/1.serialsmtp) - blast files across SMTP  
[setforward (1)](https://github.com/mbhangui/indimail-mta/wiki/1.setforward) - create a forwarding database  
[setmaillist (1)](https://github.com/mbhangui/indimail-mta/wiki/1.setmaillist) - create a binary mailing list  
[spfquery (1)](https://github.com/mbhangui/indimail-mta/wiki/1.spfquery) - SPF query tool  
[srsfilter (1)](https://github.com/mbhangui/indimail-mta/wiki/1.srsfilter) - in dot-qmail filter messages using SRS  
[swaks (1)](https://github.com/mbhangui/indimail-mta/wiki/1.swaks) - SMTP transaction tester  
[tcp-env (1)](https://github.com/mbhangui/indimail-mta/wiki/1.tcp-env) - set up TCP-related environment variables  
[uacl (1)](https://github.com/mbhangui/indimail-mta/wiki/1.uacl) - test qmail-smtpd access list  
[udpclient (1)](https://github.com/mbhangui/indimail-mta/wiki/1.udpclient) - log messages via UDP  
[xqp (1)](https://github.com/mbhangui/indimail-mta/wiki/1.xqp) - locate a message given its qp  
[xrecipient (1)](https://github.com/mbhangui/indimail-mta/wiki/1.xrecipient) - locate all deliveries to one recipient  
[xsender (1)](https://github.com/mbhangui/indimail-mta/wiki/1.xsender) - locate all messages from one sender  
  
### indimail-virtualdomains
47 manuals  

[altermime (1)](https://github.com/mbhangui/indimail-mta/wiki/1.altermime) - MIME encoded email pack alteration tool  
[crc (1)](https://github.com/mbhangui/indimail-mta/wiki/1.crc) - checksum files  
[crcdiff (1)](https://github.com/mbhangui/indimail-mta/wiki/1.crcdiff) - compare two crc lists and report the difference  
[flash (1)](https://github.com/mbhangui/indimail-mta/wiki/1.flash) - Secure Host Interface - A menu shell with hotkeys and process group management  
[formail (1)](https://github.com/mbhangui/indimail-mta/wiki/1.formail) - mail (re)formatter  
[fortune (1)](https://github.com/mbhangui/indimail-mta/wiki/1.fortune) - print a random, hopefully interesting, adage  
[incrmesg (1)](https://github.com/mbhangui/indimail-mta/wiki/1.incrmesg) - Display incremental messages in log files  
[incrypt (1)](https://github.com/mbhangui/indimail-mta/wiki/1.incrypt) - command line implementation of crypt(3)  
[initsvc (1)](https://github.com/mbhangui/indimail-mta/wiki/1.initsvc) - Enable / Disable IndiMail services  
[ischema (1)](https://github.com/mbhangui/indimail-mta/wiki/1.ischema) - indimail schema updater  
[ismaildup (1)](https://github.com/mbhangui/indimail-mta/wiki/1.ismaildup) - Duplicate Email eliminator  
[iwebadmin (1)](https://github.com/mbhangui/indimail-mta/wiki/1.iwebadmin) - CGI program for indimail administration frontend  
[lockfile (1)](https://github.com/mbhangui/indimail-mta/wiki/1.lockfile) - conditional semaphore-file creator  
[logclient (1)](https://github.com/mbhangui/indimail-mta/wiki/1.logclient) - Send incremental messages in log files to a log server  
[mpack (1)](https://github.com/mbhangui/indimail-mta/wiki/1.mpack) - pack a file in MIME format  
[munpack (1)](https://github.com/mbhangui/indimail-mta/wiki/1.munpack) - unpack messages in MIME or split-uuencode format  
[printdir (1)](https://github.com/mbhangui/indimail-mta/wiki/1.printdir) - display directory structure layout for a virtual domain  
[procmail (1)](https://github.com/mbhangui/indimail-mta/wiki/1.procmail) - autonomous mail processor  
[randstr (1)](https://github.com/mbhangui/indimail-mta/wiki/1.randstr) - fetch a random text string from a specified file  
[ripmime (1)](https://github.com/mbhangui/indimail-mta/wiki/1.ripmime) - email attachment / decomposition tool.  
[ripole (1)](https://github.com/mbhangui/indimail-mta/wiki/1.ripole) - extracts attachments from OLE2 data files (ie, M$ Office docs)  
[rot (1)](https://github.com/mbhangui/indimail-mta/wiki/1.rot) - Encruypt/Decrypt using rot13  
[strfile (1)](https://github.com/mbhangui/indimail-mta/wiki/1.strfile) - create a random access file for storing strings  
[unstr (1)](https://github.com/mbhangui/indimail-mta/wiki/1.unstr) - dump strings in pointer order  
[vaddaliasdomain (1)](https://github.com/mbhangui/indimail-mta/wiki/1.vaddaliasdomain) - Create an domain aliased to an existing virtual domain  
[vadddomain (1)](https://github.com/mbhangui/indimail-mta/wiki/1.vadddomain) - Create a virtual domain  
[vadduser (1)](https://github.com/mbhangui/indimail-mta/wiki/1.vadduser) - Add a new user to a virtual domain  
[valias (1)](https://github.com/mbhangui/indimail-mta/wiki/1.valias) - add/modify/delete alias for virtual users  
[vatrn (1)](https://github.com/mbhangui/indimail-mta/wiki/1.vatrn) - Enable ATRN domain for On Demand Mail Relay (ODMR)  
[vbulletin (1)](https://github.com/mbhangui/indimail-mta/wiki/1.vbulletin) - instant bulletin for IndiMail  
[vcfilter (1)](https://github.com/mbhangui/indimail-mta/wiki/1.vcfilter) - create, modify, delete vfilters  
[vdeldomain (1)](https://github.com/mbhangui/indimail-mta/wiki/1.vdeldomain) - Delete a virtual domain  
[vdeluser (1)](https://github.com/mbhangui/indimail-mta/wiki/1.vdeluser) - remove a user from a virtual domain  
[vdominfo (1)](https://github.com/mbhangui/indimail-mta/wiki/1.vdominfo) - Display domain information for virtual domains  
[vgroup (1)](https://github.com/mbhangui/indimail-mta/wiki/1.vgroup) - create distribution groups for set of users in a virtual domain  
[vipmap (1)](https://github.com/mbhangui/indimail-mta/wiki/1.vipmap) - maps an ip address to a virtual domain  
[vlimit (1)](https://github.com/mbhangui/indimail-mta/wiki/1.vlimit) - Set / Modify Domain wide Limits  
[vmoddomain (1)](https://github.com/mbhangui/indimail-mta/wiki/1.vmoddomain) - Modify delivery instruction for a virtual domain or set domain limits  
[vmoduser (1)](https://github.com/mbhangui/indimail-mta/wiki/1.vmoduser) - Modify virtual user attributes  
[vmoveuser (1)](https://github.com/mbhangui/indimail-mta/wiki/1.vmoveuser) - move homedir of a virtual user to a new path  
[vpasswd (1)](https://github.com/mbhangui/indimail-mta/wiki/1.vpasswd) - change passwd for virtual domain user  
[vrenamedomain (1)](https://github.com/mbhangui/indimail-mta/wiki/1.vrenamedomain) - rename a virtual domain or an alias_domain to a new name  
[vrenameuser (1)](https://github.com/mbhangui/indimail-mta/wiki/1.vrenameuser) - change email address of a virtual user to a new email address  
[vserverinfo (1)](https://github.com/mbhangui/indimail-mta/wiki/1.vserverinfo) - Display server info of a node in a IndiMail cluster  
[vsetuserquota (1)](https://github.com/mbhangui/indimail-mta/wiki/1.vsetuserquota) - Set quota for a user in a virtual domain  
[vtable (1)](https://github.com/mbhangui/indimail-mta/wiki/1.vtable) - create MySQL table from text file templates  
[vuserinfo (1)](https://github.com/mbhangui/indimail-mta/wiki/1.vuserinfo) - display attributes for a virtual user  
  
### indimail-spamfilter
8 manuals  

[bf\_compact (1)](https://github.com/mbhangui/indimail-mta/wiki/1.bf_compact) - shell script to compact a bogofilter directory  
[bf\_copy (1)](https://github.com/mbhangui/indimail-mta/wiki/1.bf_copy) - shell script to copy a bogofilter working directory  
[bf\_tar (1)](https://github.com/mbhangui/indimail-mta/wiki/1.bf_tar) - shell script to write a tar file of a bogofilter directory to stdout  
[bogofilter (1)](https://github.com/mbhangui/indimail-mta/wiki/1.bogofilter) - fast Bayesian spam filter  
[bogolexer (1)](https://github.com/mbhangui/indimail-mta/wiki/1.bogolexer) - Utility program for separating email messages into tokens  
[bogotune (1)](https://github.com/mbhangui/indimail-mta/wiki/1.bogotune) - find optimum parameter settings for bogofilter  
[bogoupgrade (1)](https://github.com/mbhangui/indimail-mta/wiki/1.bogoupgrade) - upgrades bogofilter database to current version  
[bogoutil (1)](https://github.com/mbhangui/indimail-mta/wiki/1.bogoutil) - Dumps, loads, and maintains bogofilter database files  
  
### courier-imap
12 manuals  

[couriertcpd (1)](https://github.com/mbhangui/indimail-mta/wiki/1.couriertcpd) - the Courier mail server TCP server daemon  
[couriertls (1)](https://github.com/mbhangui/indimail-mta/wiki/1.couriertls) - the Courier mail server TLS/SSL protocol wrapper  
[mailbot (1)](https://github.com/mbhangui/indimail-mta/wiki/1.mailbot) - A MIME-aware autoresponder utility  
[maildiracl (1)](https://github.com/mbhangui/indimail-mta/wiki/1.maildiracl) - manage access control lists  
[maildirkw (1)](https://github.com/mbhangui/indimail-mta/wiki/1.maildirkw) - set maildir message keywords  
[maildirmake (1)](https://github.com/mbhangui/indimail-mta/wiki/1.maildirmake) - create maildirs and maildir folders  
[maildirwatch (1)](https://github.com/mbhangui/indimail-mta/wiki/1.maildirwatch) - wait for changes to a maildir  
[maildrop (1)](https://github.com/mbhangui/indimail-mta/wiki/1.maildrop) - mail delivery filter/agent  
[makedat (1)](https://github.com/mbhangui/indimail-mta/wiki/1.makedat) - create GDBM/DB files for maildrop  
[reformail (1)](https://github.com/mbhangui/indimail-mta/wiki/1.reformail) - E-mail reformatting tool  
[sharedindexinstall (1)](https://github.com/mbhangui/indimail-mta/wiki/1.sharedindexinstall) - Installs the shared index files  
[sharedindexsplit (1)](https://github.com/mbhangui/indimail-mta/wiki/1.sharedindexsplit) - Splits a shared index file into multiple ones  
  
### fetchmail
2 manuals  

[fetchmail (1)](https://github.com/mbhangui/indimail-mta/wiki/1.fetchmail) - fetch mail from a POP, IMAP, ETRN, or ODMR-capable server  
[fetchmailconf (1)](https://github.com/mbhangui/indimail-mta/wiki/1.fetchmailconf) - fetch mail from a POP, IMAP, ETRN, or ODMR-capable server  
  
### libsrs2
1 manual  

[srs (1)](https://github.com/mbhangui/indimail-mta/wiki/1.srs) - command line interface to libsrs2  
  
## Section 8 - System Administration Commands and Daemons

### daemontools
22 manuals  

[docker-entrypoint (8)](https://github.com/mbhangui/indimail-mta/wiki/8.docker-entrypoint) - entry point for docker/podman images  
[envdir (8)](https://github.com/mbhangui/indimail-mta/wiki/8.envdir) - runs another program with environment modified according to files in a specified directory.  
[envuidgid (8)](https://github.com/mbhangui/indimail-mta/wiki/8.envuidgid) - runs another program with environment variables indicating a specified account's uid and gid.  
[fghack (8)](https://github.com/mbhangui/indimail-mta/wiki/8.fghack) - is an anti-backgrounding tool.  
[logselect (8)](https://github.com/mbhangui/indimail-mta/wiki/8.logselect) - select parts of logs created by multilog(8)  
[minisvc (8)](https://github.com/mbhangui/indimail-mta/wiki/8.minisvc) - daemontools mini Service Configuration Tool  
[multilog (8)](https://github.com/mbhangui/indimail-mta/wiki/8.multilog) - reads a sequence of lines from stdin and appends selected lines to any number of logs.  
[pgrphack (8)](https://github.com/mbhangui/indimail-mta/wiki/8.pgrphack) - runs a program in a separate process group.  
[qmailctl (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmailctl) - control / query indimail startup / shutdown  
[readproctitle (8)](https://github.com/mbhangui/indimail-mta/wiki/8.readproctitle) - maintains an automatically rotated log in memory for inspection by ps (1).  
[setlock (8)](https://github.com/mbhangui/indimail-mta/wiki/8.setlock) - runs another program with a file locked.  
[setuidgid (8)](https://github.com/mbhangui/indimail-mta/wiki/8.setuidgid) - runs another program under a specified account's uid and gid.  
[softlimit (8)](https://github.com/mbhangui/indimail-mta/wiki/8.softlimit) - runs another program with new resource limits.  
[supervise (8)](https://github.com/mbhangui/indimail-mta/wiki/8.supervise) - starts and monitors a service.  
[svc (8)](https://github.com/mbhangui/indimail-mta/wiki/8.svc) - controls services monitored by supervise(8).  
[svok (8)](https://github.com/mbhangui/indimail-mta/wiki/8.svok) - checks whether supervise(8) is running.  
[svscan (8)](https://github.com/mbhangui/indimail-mta/wiki/8.svscan) - starts and monitors a collection of services  
[svscanboot (8)](https://github.com/mbhangui/indimail-mta/wiki/8.svscanboot) - starts svscan (8) in the service directories, with output and error messages logged through multilog (8).  
[svstat (8)](https://github.com/mbhangui/indimail-mta/wiki/8.svstat) - prints the status of services monitored by supervise (8).  
[tai64n (8)](https://github.com/mbhangui/indimail-mta/wiki/8.tai64n) - puts a precise timestamp on each line.  
[tai64nlocal (8)](https://github.com/mbhangui/indimail-mta/wiki/8.tai64nlocal) - converts precise TAI64N timestamps to a human-readable format.  
[tai64nunix (8)](https://github.com/mbhangui/indimail-mta/wiki/8.tai64nunix) - Convert external TAI64N timestamps to fractional seconds since epoch.  
  
### indimail-mta
71 manuals  

[cdb-database (8)](https://github.com/mbhangui/indimail-mta/wiki/8.cdb-database) - prepare cdb assignments for ctrlenv  
[cleanq (8)](https://github.com/mbhangui/indimail-mta/wiki/8.cleanq) - clean up qscanq work directory  
[ctrlenv (8)](https://github.com/mbhangui/indimail-mta/wiki/8.ctrlenv) - runs another program with environment modified, according to a match in control file having key value pairs, where key can be any ...  
[dk-filter (8)](https://github.com/mbhangui/indimail-mta/wiki/8.dk-filter) - sign/verify using DK/DKIM (SSP/ADSP optionally) and deliver a mail message for delivery  
[dknewkey (8)](https://github.com/mbhangui/indimail-mta/wiki/8.dknewkey) - create a new domain key  
[dktest (8)](https://github.com/mbhangui/indimail-mta/wiki/8.dktest) - exercise the domainkeys library  
[greydaemon (8)](https://github.com/mbhangui/indimail-mta/wiki/8.greydaemon) - greylisting daemon  
[irmail (8)](https://github.com/mbhangui/indimail-mta/wiki/8.irmail) - handle remote mail received via uucp  
[isendmail (8)](https://github.com/mbhangui/indimail-mta/wiki/8.isendmail) - IndiMail to Sendmail compatibility interface  
[ldap-checkpwd (8)](https://github.com/mbhangui/indimail-mta/wiki/8.ldap-checkpwd) - LDAP checkpassword Interface  
[mini-smtpd (8)](https://github.com/mbhangui/indimail-mta/wiki/8.mini-smtpd) - receive mail via SMTP  
[mlmatchup (8)](https://github.com/mbhangui/indimail-mta/wiki/8.mlmatchup) - collect information on messages and deliveries through multilog  
[ofmipd (8)](https://github.com/mbhangui/indimail-mta/wiki/8.ofmipd) - accept outgoing mail through OFMIP  
[ofmipname (8)](https://github.com/mbhangui/indimail-mta/wiki/8.ofmipname) - build a name-address database for ofmipd  
[qhpsi (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qhpsi) - queue a mail message for delivery  
[qmail-cdb (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-cdb) - prepare data in cdb format for qmail .  
[qmail-clean (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-clean) - clean up the queue directory  
[qmail-command (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-command) - user-specified mail delivery program  
[qmail-daned (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-daned) - TLSA Record Checker for IndiMail  
[qmail-direct (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-direct) - deliver mail message directly to Maildir  
[qmail-dk (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-dk) - sign/verify using domainkeys and queue a mail message for delivery  
[qmail-dkim (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-dkim) - sign/verify using DKIM (SSP/ADSP optionally) and queue a mail message for delivery  
[qmail-getpw (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-getpw) - give addresses to users  
[qmail-greyd (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-greyd) - greylisting daemon for IndiMail, qmail and netqmail  
[qmail-inject (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-inject) - preprocess and send a mail message  
[qmail-internals (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-internals) - Overview of qmail internals  
[qmail-local (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-local) - deliver or forward a mail message  
[qmail-lspawn (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-lspawn) - schedule local deliveries  
[qmail-multi (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-multi) - queue multiplexor and filter  
[qmail-newmrh (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-newmrh) - prepare morercpthosts for qmail-smtpd  
[qmail-newu (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-newu) - prepare address assignments for qmail-lspawn  
[qmail-nullqueue (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-nullqueue) - dissapear a mail  
[qmail-popbull (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-popbull) - insert bulletins  
[qmail-poppass (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-poppass) - change passwords from across the network using the setpassword interface  
[qmail-pw2u (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-pw2u) - build address assignments from a passwd file  
[qmail-qmqpc (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-qmqpc) - queue a mail message via QMQP  
[qmail-qmqpd (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-qmqpd) - receive mail via QMQP  
[qmail-qmtpd (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-qmtpd) - receive mail via QMTP  
[qmail-qread (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-qread) - list outgoing messages and recipients  
[qmail-queue (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-queue) - queue a mail message for delivery  
[qmail-remote (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-remote) - send mail via SMTP / ESMTP or QMTP  
[qmail-rspawn (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-rspawn) - schedule remote deliveries  
[qmail-send (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-send) - deliver mail messages from the queue with rate control  
[qmail-showctl (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-showctl) - analyze indimail configuration, services and queues  
[qmail-smtpd (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-smtpd) - receive mail via SMTP  
[qmail-spamfilter (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-spamfilter) - spam filter for indimail  
[qmail-sql (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-sql) - prepare data in MySQL for qmail-smtpd(8) .  
[qmail-start (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-start) - turn on mail delivery with fixed number of queues or load dependent dynamic queues  
[qmail-tcpok (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-tcpok) - clear TCP timeout table  
[qmail-tcpto (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-tcpto) - print TCP timeout table  
[qmail-todo (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-todo) - process todo messages from the queue  
[qmonitor (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmonitor) - monitor queue loads and increase it dynamically  
[qmta-send (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmta-send) - standalone mail delivery  
[qscanq (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qscanq) - qmail virus scanner  
[qscanq-stdin (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qscanq-stdin) - qmail virus scanner  
[qscheduler (8)](https://github.com/mbhangui/indimail-mta/wiki/8.qscheduler) - turn on mail delivery with fixed number of queues or load dependent dynamic queues  
[queue-fix (8)](https://github.com/mbhangui/indimail-mta/wiki/8.queue-fix) - Create or Repair a qmail queue structure  
[recipient-cdb (8)](https://github.com/mbhangui/indimail-mta/wiki/8.recipient-cdb) - prepare recipients for qmail-smtpd  
[run-cleanq (8)](https://github.com/mbhangui/indimail-mta/wiki/8.run-cleanq) - request cleanq to be run  
[setqload (8)](https://github.com/mbhangui/indimail-mta/wiki/8.setqload) - set queue load manually to dynamically add a new queue  
[slowq-send (8)](https://github.com/mbhangui/indimail-mta/wiki/8.slowq-send) - deliver mail messages from the queue with rate control  
[slowq-start (8)](https://github.com/mbhangui/indimail-mta/wiki/8.slowq-start) - turn on mail delivery  
[spawn-filter (8)](https://github.com/mbhangui/indimail-mta/wiki/8.spawn-filter) - qmail-local / qmail-remote interceptor  
[splogger (8)](https://github.com/mbhangui/indimail-mta/wiki/8.splogger) - make entries in syslog  
[sql-database (8)](https://github.com/mbhangui/indimail-mta/wiki/8.sql-database) - prepare data in MySQL for ctrlenv(8) .  
[sslerator (8)](https://github.com/mbhangui/indimail-mta/wiki/8.sslerator) - TLS/SSL protocol wrapper  
[surblfilter (8)](https://github.com/mbhangui/indimail-mta/wiki/8.surblfilter) - qmail SURBL blocklist interface  
[surblqueue (8)](https://github.com/mbhangui/indimail-mta/wiki/8.surblqueue) - qmail SURBL blocklist interface  
[svctool (8)](https://github.com/mbhangui/indimail-mta/wiki/8.svctool) - IndiMail/indimail-mta Service Configuration Tool  
[sys-checkpwd (8)](https://github.com/mbhangui/indimail-mta/wiki/8.sys-checkpwd) - indimail-mta checkpassword program for authentication  
[udplogger (8)](https://github.com/mbhangui/indimail-mta/wiki/8.udplogger) - receive log message from UDP clients and print on stdout  
  
### indimail-virtualdomains
40 manuals  

[nssd (8)](https://github.com/mbhangui/indimail-mta/wiki/8.nssd) - NSS daemon for IndiMail  
[InLookup (8)](https://github.com/mbhangui/indimail-mta/wiki/8.InLookup) - Connection Pooling server for Name Lookups  
[adminclient (8)](https://github.com/mbhangui/indimail-mta/wiki/8.adminclient) - Client for running IndiMail programs remotely  
[chowkidar (8)](https://github.com/mbhangui/indimail-mta/wiki/8.chowkidar) - SPAM Guard for IndiMail  
[clearopensmtp (8)](https://github.com/mbhangui/indimail-mta/wiki/8.clearopensmtp) - remove stale IP's authorized for pop before SMTP  
[dbinfo (8)](https://github.com/mbhangui/indimail-mta/wiki/8.dbinfo) - Dbinfo Structure Administration  
[hostcntrl (8)](https://github.com/mbhangui/indimail-mta/wiki/8.hostcntrl) - add, modify, delete hostcntrl entries  
[hostsync (8)](https://github.com/mbhangui/indimail-mta/wiki/8.hostsync) - Synchronize user additions/deletions across cluster  
[indisrvr (8)](https://github.com/mbhangui/indimail-mta/wiki/8.indisrvr) - IndiMail administration server  
[inlookup (8)](https://github.com/mbhangui/indimail-mta/wiki/8.inlookup) - Connection Pooling server for Name Lookups  
[inquerytest (8)](https://github.com/mbhangui/indimail-mta/wiki/8.inquerytest) - Test InLookup Queries  
[install\_tables (8)](https://github.com/mbhangui/indimail-mta/wiki/8.install_tables) - create All IndiMail MySQL tables using builtin templates  
[ipchange (8)](https://github.com/mbhangui/indimail-mta/wiki/8.ipchange) - Modify IP Address records in IndiMail Database  
[logalert (8)](https://github.com/mbhangui/indimail-mta/wiki/8.logalert) - watch files for specific patterns  
[logsrv (8)](https://github.com/mbhangui/indimail-mta/wiki/8.logsrv) - monitor log messages  
[mgmtpass (8)](https://github.com/mbhangui/indimail-mta/wiki/8.mgmtpass) - Create, Modify Admin Passwords for IndiMail administration  
[osh (8)](https://github.com/mbhangui/indimail-mta/wiki/8.osh) - operator shell, a privileged restricted shell  
[pam-multi (8)](https://github.com/mbhangui/indimail-mta/wiki/8.pam-multi) - PAM module supporting multiple configurable methods  
[postdel (8)](https://github.com/mbhangui/indimail-mta/wiki/8.postdel) - deliver mail to a user in a virtual domain using postfix  
[proxyimap (8)](https://github.com/mbhangui/indimail-mta/wiki/8.proxyimap) - IMAP Proxy  
[proxypop3 (8)](https://github.com/mbhangui/indimail-mta/wiki/8.proxypop3) - POP3 Proxy  
[resetquota (8)](https://github.com/mbhangui/indimail-mta/wiki/8.resetquota) - resets/corrects maildirquota for a Maildir  
[rpclog (8)](https://github.com/mbhangui/indimail-mta/wiki/8.rpclog) - RPC based log collector  
[showbytes (8)](https://github.com/mbhangui/indimail-mta/wiki/8.showbytes) - monitor log messages  
[tcplookup (8)](https://github.com/mbhangui/indimail-mta/wiki/8.tcplookup) - TCP/IP frontend for inlookup  
[updaterules (8)](https://github.com/mbhangui/indimail-mta/wiki/8.updaterules) - Rebuild tcp.smtp.cdb with list of static ip stored in tcprules  
[vacation (8)](https://github.com/mbhangui/indimail-mta/wiki/8.vacation) - auto responder for virtual domain user  
[vcalias (8)](https://github.com/mbhangui/indimail-mta/wiki/8.vcalias) - convert .qmail to IndiMail valias database  
[vcaliasrev (8)](https://github.com/mbhangui/indimail-mta/wiki/8.vcaliasrev) - convert IndiMail valias database to .qmail  
[vchkpass (8)](https://github.com/mbhangui/indimail-mta/wiki/8.vchkpass) - checkpassword program for IndiMail authentication  
[vdelivermail (8)](https://github.com/mbhangui/indimail-mta/wiki/8.vdelivermail) - deliver mails to users in a virtual domain  
[vdeloldusers (8)](https://github.com/mbhangui/indimail-mta/wiki/8.vdeloldusers) - remove inactive users  
[vfilter (8)](https://github.com/mbhangui/indimail-mta/wiki/8.vfilter) - Filter capable MDA for IndiMail  
[vfstab (8)](https://github.com/mbhangui/indimail-mta/wiki/8.vfstab) - Filesystem balancing Utility  
[vhostid (8)](https://github.com/mbhangui/indimail-mta/wiki/8.vhostid) - Add, Modify, Delete, Display IndiMail hostid mapping  
[vpriv (8)](https://github.com/mbhangui/indimail-mta/wiki/8.vpriv) - Set privilege for admin user to run IndiMail commands  
[vproxy (8)](https://github.com/mbhangui/indimail-mta/wiki/8.vproxy) - Generic Proxy  
[vreorg (8)](https://github.com/mbhangui/indimail-mta/wiki/8.vreorg) - Recreate Directory Structure Layout for a virtual domain  
[vsetpass (8)](https://github.com/mbhangui/indimail-mta/wiki/8.vsetpass) - change passwords from across the network using the setpassword interface  
[vsmtp (8)](https://github.com/mbhangui/indimail-mta/wiki/8.vsmtp) - Setup artificial routes for qmail-remote  
  
### courier-imap
9 manuals  

[deliverquota (8)](https://github.com/mbhangui/indimail-mta/wiki/8.deliverquota) - deliver to a maildir with a quota  
[imapd (8)](https://github.com/mbhangui/indimail-mta/wiki/8.imapd) - The Courier IMAP server  
[imaplogin (8)](https://github.com/mbhangui/indimail-mta/wiki/8.imaplogin) - The Courier IMAP server  
[makeimapaccess (8)](https://github.com/mbhangui/indimail-mta/wiki/8.makeimapaccess) - Build IMAP server access file  
[mkdhparams (8)](https://github.com/mbhangui/indimail-mta/wiki/8.mkdhparams) - create DH parameter file  
[mkimapdcert (8)](https://github.com/mbhangui/indimail-mta/wiki/8.mkimapdcert) - create a test SSL certificate for IMAP over SSL  
[mkpop3dcert (8)](https://github.com/mbhangui/indimail-mta/wiki/8.mkpop3dcert) - create a test SSL certificate for POP3 over SSL  
[pop3d (8)](https://github.com/mbhangui/indimail-mta/wiki/8.pop3d) - The Courier POP3 server  
[pop3login (8)](https://github.com/mbhangui/indimail-mta/wiki/8.pop3login) - The Courier POP3 server  
  
### libdkim
1 manual  

[dkim (8)](https://github.com/mbhangui/indimail-mta/wiki/8.dkim) - exercise the domainkeys library  
  
## Section 5 - File Formats and Conventions

### indimail-mta
14 manuals  

[qmtp (5)](https://github.com/mbhangui/indimail-mta/wiki/5.qmtp) - Quick Mail Transfer Protocol  
[addresses (5)](https://github.com/mbhangui/indimail-mta/wiki/5.addresses) - formats for Internet mail addresses  
[dot-qmail (5)](https://github.com/mbhangui/indimail-mta/wiki/5.dot-qmail) - control the delivery of mail messages  
[envelopes (5)](https://github.com/mbhangui/indimail-mta/wiki/5.envelopes) - sender/recipient lists attached to messages  
[indimail-env (5)](https://github.com/mbhangui/indimail-mta/wiki/5.indimail-env) - indimail-mta environment variables  
[maildir (5)](https://github.com/mbhangui/indimail-mta/wiki/5.maildir) - directory for incoming mail messages  
[mbox (5)](https://github.com/mbhangui/indimail-mta/wiki/5.mbox) - file containing mail messages  
[qmail-control (5)](https://github.com/mbhangui/indimail-mta/wiki/5.qmail-control) - qmail configuration files  
[qmail-header (5)](https://github.com/mbhangui/indimail-mta/wiki/5.qmail-header) - format of a mail message  
[qmail-log (5)](https://github.com/mbhangui/indimail-mta/wiki/5.qmail-log) - the qmail activity record  
[qmail-srs (5)](https://github.com/mbhangui/indimail-mta/wiki/5.qmail-srs) - qmail srs configuration files  
[qmail-users (5)](https://github.com/mbhangui/indimail-mta/wiki/5.qmail-users) - assign mail addresses to users  
[rewriting (5)](https://github.com/mbhangui/indimail-mta/wiki/5.rewriting) - syntactic changes to mail-address host names  
[tcp-environ (5)](https://github.com/mbhangui/indimail-mta/wiki/5.tcp-environ) - TCP-related environment variables  
  
### indimail-virtualdomains
4 manuals  

[nssd.conf (5)](https://github.com/mbhangui/indimail-mta/wiki/5.nssd.conf) - NSS database configuration for nssd  
[procmailex (5)](https://github.com/mbhangui/indimail-mta/wiki/5.procmailex) - procmail rcfile examples  
[procmailrc (5)](https://github.com/mbhangui/indimail-mta/wiki/5.procmailrc) - procmail rcfile  
[procmailsc (5)](https://github.com/mbhangui/indimail-mta/wiki/5.procmailsc) - procmail weighted scoring technique  
  
## Section 7 - Miscellaneous

### indimail-mta
4 manuals  

[forgeries (7)](https://github.com/mbhangui/indimail-mta/wiki/7.forgeries) - how easy it is to forge mail  
[multi-queue (7)](https://github.com/mbhangui/indimail-mta/wiki/7.multi-queue) - indimail's multi queue architecture  
[qmail (7)](https://github.com/mbhangui/indimail-mta/wiki/7.qmail) - overview of qmail documentation  
[qmail-limits (7)](https://github.com/mbhangui/indimail-mta/wiki/7.qmail-limits) - artificial limits in the qmail system  
  
### indimail-virtualdomains
1 manual  

[indimail (7)](https://github.com/mbhangui/indimail-mta/wiki/7.indimail) - A Multi-host distributed Mail Server  
  
### courier-imap
8 manuals  

[authindi (7)](https://github.com/mbhangui/indimail-mta/wiki/7.authindi) - Courier Authentication Library  
[authlib (7)](https://github.com/mbhangui/indimail-mta/wiki/7.authlib) - Courier Authentication Library  
[authpam (7)](https://github.com/mbhangui/indimail-mta/wiki/7.authpam) - Courier Authentication Library  
[authshadow (7)](https://github.com/mbhangui/indimail-mta/wiki/7.authshadow) - Courier Authentication Library  
[maildirquota (7)](https://github.com/mbhangui/indimail-mta/wiki/7.maildirquota) - voluntary Maildir quotas  
[maildropex (7)](https://github.com/mbhangui/indimail-mta/wiki/7.maildropex) - maildrop filtering language examples  
[maildropfilter (7)](https://github.com/mbhangui/indimail-mta/wiki/7.maildropfilter) - maildrop's filtering language  
[maildropgdbm (7)](https://github.com/mbhangui/indimail-mta/wiki/7.maildropgdbm) - GDBM/DB support in maildrop  
  
## Section 3 - Library Functions

### indimail-mta
4 manuals  

[qerror (3)](https://github.com/mbhangui/indimail-mta/wiki/3.qerror) - syscall error codes  
[greylist (3)](https://github.com/mbhangui/indimail-mta/wiki/3.greylist) - query qmail-greyd for greylisted records  
[plugin\_init (3)](https://github.com/mbhangui/indimail-mta/wiki/3.plugin_init) - Template for Dynamic SMTP Plugins  
[tlsacheck (3)](https://github.com/mbhangui/indimail-mta/wiki/3.tlsacheck) - query qmail-daned for TLSA domain verification  
  
### indimail-virtualdomains
1 manual  

[login\_tasks (3)](https://github.com/mbhangui/indimail-mta/wiki/3.login_tasks) - perform set of important tasks on login  
  
### libqmail
153 manuals  

[add\_of (3)](https://github.com/mbhangui/indimail-mta/wiki/3.add_of) - add two integers, check for arithmetic overflow  
[alloc (3)](https://github.com/mbhangui/indimail-mta/wiki/3.alloc) - allocate memory  
[array (3)](https://github.com/mbhangui/indimail-mta/wiki/3.array) - The array library interface  
[array\_allocate (3)](https://github.com/mbhangui/indimail-mta/wiki/3.array_allocate) - make sure array has at least n elements allocated  
[array\_bytes (3)](https://github.com/mbhangui/indimail-mta/wiki/3.array_bytes) - get number of allocated members in array  
[array\_cat (3)](https://github.com/mbhangui/indimail-mta/wiki/3.array_cat) - append one array to another  
[array\_cat0 (3)](https://github.com/mbhangui/indimail-mta/wiki/3.array_cat0) - append 0 byte to an array  
[array\_catb (3)](https://github.com/mbhangui/indimail-mta/wiki/3.array_catb) - append bytes to an array  
[array\_cate (3)](https://github.com/mbhangui/indimail-mta/wiki/3.array_cate) - append subset of one array to another array  
[array\_cats (3)](https://github.com/mbhangui/indimail-mta/wiki/3.array_cats) - append C string to an array  
[array\_cats0 (3)](https://github.com/mbhangui/indimail-mta/wiki/3.array_cats0) - append C string to an array  
[array\_equal (3)](https://github.com/mbhangui/indimail-mta/wiki/3.array_equal) - compare two arrays for equality  
[array\_fail (3)](https://github.com/mbhangui/indimail-mta/wiki/3.array_fail) - switch array to have failed  
[array\_get (3)](https://github.com/mbhangui/indimail-mta/wiki/3.array_get) - get pointer to nth element in array  
[array\_length (3)](https://github.com/mbhangui/indimail-mta/wiki/3.array_length) - get number of allocated members in array  
[array\_reset (3)](https://github.com/mbhangui/indimail-mta/wiki/3.array_reset) - deallocate array  
[array\_start (3)](https://github.com/mbhangui/indimail-mta/wiki/3.array_start) - get pointer to first element in array  
[array\_trunc (3)](https://github.com/mbhangui/indimail-mta/wiki/3.array_trunc) - reduce number of initialized bytes  
[array\_truncate (3)](https://github.com/mbhangui/indimail-mta/wiki/3.array_truncate) - reduce number of initialized bytes  
[assign (3)](https://github.com/mbhangui/indimail-mta/wiki/3.assign) - assign an integer value, check for truncation  
[byte (3)](https://github.com/mbhangui/indimail-mta/wiki/3.byte) - The byte library interface  
[caldate (3)](https://github.com/mbhangui/indimail-mta/wiki/3.caldate) - calendar dates  
[caldate\_mjd (3)](https://github.com/mbhangui/indimail-mta/wiki/3.caldate_mjd) - manipulate calendar dates  
[caltime (3)](https://github.com/mbhangui/indimail-mta/wiki/3.caltime) - calendar dates and times  
[caltime\_tai (3)](https://github.com/mbhangui/indimail-mta/wiki/3.caltime_tai) - convert calendar dates and times  
[case (3)](https://github.com/mbhangui/indimail-mta/wiki/3.case) - convert ASCII uppercase bytes to lowercase  
[cdb (3)](https://github.com/mbhangui/indimail-mta/wiki/3.cdb) - read from a constant database  
[coe (3)](https://github.com/mbhangui/indimail-mta/wiki/3.coe) - set close-on-exec flag for a descriptor  
[commands (3)](https://github.com/mbhangui/indimail-mta/wiki/3.commands) - read and obey n-terminated commands  
[config (3)](https://github.com/mbhangui/indimail-mta/wiki/3.config) - read optional configuration data  
[constmap (3)](https://github.com/mbhangui/indimail-mta/wiki/3.constmap) - create, search constant search maps  
[datetime (3)](https://github.com/mbhangui/indimail-mta/wiki/3.datetime) - convert between TAI labels and seconds  
[direntry (3)](https://github.com/mbhangui/indimail-mta/wiki/3.direntry) - read directory entries  
[env (3)](https://github.com/mbhangui/indimail-mta/wiki/3.env) - manage the environment  
[error\_str (3)](https://github.com/mbhangui/indimail-mta/wiki/3.error_str) - names for syscall error codes  
[error\_temp (3)](https://github.com/mbhangui/indimail-mta/wiki/3.error_temp) - identify soft syscall error codes  
[fd\_copy (3)](https://github.com/mbhangui/indimail-mta/wiki/3.fd_copy) - duplicate a descriptor  
[fd\_move (3)](https://github.com/mbhangui/indimail-mta/wiki/3.fd_move) - renumber a descriptor  
[fifo\_make (3)](https://github.com/mbhangui/indimail-mta/wiki/3.fifo_make) - create a named pipe  
[fmt\_8long (3)](https://github.com/mbhangui/indimail-mta/wiki/3.fmt_8long) - write an octal ASCII representation of an unsigned long integer  
[fmt\_asn1derlength (3)](https://github.com/mbhangui/indimail-mta/wiki/3.fmt_asn1derlength) - encode unsigned integer like ASN.1 DER length  
[fmt\_asn1dertag (3)](https://github.com/mbhangui/indimail-mta/wiki/3.fmt_asn1dertag) - encode unsigned integer like ASN.1 DER tag  
[fmt\_double (3)](https://github.com/mbhangui/indimail-mta/wiki/3.fmt_double) - write an ASCII representation of a double  
[fmt\_fill (3)](https://github.com/mbhangui/indimail-mta/wiki/3.fmt_fill) - append spaces to a string  
[fmt\_int (3)](https://github.com/mbhangui/indimail-mta/wiki/3.fmt_int) - write an ASCII representation of an integer  
[fmt\_long (3)](https://github.com/mbhangui/indimail-mta/wiki/3.fmt_long) - write an ASCII representation of a long integer  
[fmt\_minus (3)](https://github.com/mbhangui/indimail-mta/wiki/3.fmt_minus) - write '-' for negative integers  
[fmt\_pad (3)](https://github.com/mbhangui/indimail-mta/wiki/3.fmt_pad) - pad a string with spaces.  
[fmt\_plusminus (3)](https://github.com/mbhangui/indimail-mta/wiki/3.fmt_plusminus) - write '+' or '-'  
[fmt\_ulonglong (3)](https://github.com/mbhangui/indimail-mta/wiki/3.fmt_ulonglong) - write an ASCII representation of an unsigned long long integer  
[fmt\_utf8 (3)](https://github.com/mbhangui/indimail-mta/wiki/3.fmt_utf8) - encode 31-bit unsigned integer using UTF-8 rules  
[getln (3)](https://github.com/mbhangui/indimail-mta/wiki/3.getln) - read one line of data  
[getln2 (3)](https://github.com/mbhangui/indimail-mta/wiki/3.getln2) - read one line of data  
[grpscan (3)](https://github.com/mbhangui/indimail-mta/wiki/3.grpscan) - return array of groups to which the user belongs  
[iarray\_allocate (3)](https://github.com/mbhangui/indimail-mta/wiki/3.iarray_allocate) - get pointer to nth element in iarray  
[iarray\_free (3)](https://github.com/mbhangui/indimail-mta/wiki/3.iarray_free) - free iarray data structure  
[iarray\_get (3)](https://github.com/mbhangui/indimail-mta/wiki/3.iarray_get) - get pointer to nth element in iarray  
[iarray\_init (3)](https://github.com/mbhangui/indimail-mta/wiki/3.iarray_init) - initialize iarray data structure  
[imult16 (3)](https://github.com/mbhangui/indimail-mta/wiki/3.imult16) - integer multiplication with overflow checking  
[imult32 (3)](https://github.com/mbhangui/indimail-mta/wiki/3.imult32) - integer multiplication with overflow checking  
[imult64 (3)](https://github.com/mbhangui/indimail-mta/wiki/3.imult64) - integer multiplication with overflow checking  
[leapsecs (3)](https://github.com/mbhangui/indimail-mta/wiki/3.leapsecs) - handle UTC leap seconds  
[mess822 (3)](https://github.com/mbhangui/indimail-mta/wiki/3.mess822) - parse a mail message header in RFC 822 format  
[mess822\_addr (3)](https://github.com/mbhangui/indimail-mta/wiki/3.mess822_addr) - extract addresses from an RFC 822 field  
[mess822\_date (3)](https://github.com/mbhangui/indimail-mta/wiki/3.mess822_date) - print a timestamp in RFC 822 format  
[mess822\_fold (3)](https://github.com/mbhangui/indimail-mta/wiki/3.mess822_fold) - wrap lines in an RFC 822 field  
[mess822\_quote (3)](https://github.com/mbhangui/indimail-mta/wiki/3.mess822_quote) - encode mail addresses in an RFC 822 field  
[mess822\_token (3)](https://github.com/mbhangui/indimail-mta/wiki/3.mess822_token) - tokenize an RFC 822 field  
[mess822\_when (3)](https://github.com/mbhangui/indimail-mta/wiki/3.mess822_when) - extract a timestamp from an RFC 822 field  
[now (3)](https://github.com/mbhangui/indimail-mta/wiki/3.now) - get current time, in seconds  
[qgetgrent (3)](https://github.com/mbhangui/indimail-mta/wiki/3.qgetgrent) - get group file entry  
[qgetpwent (3)](https://github.com/mbhangui/indimail-mta/wiki/3.qgetpwent) - get password file entry  
[qgetservbyport (3)](https://github.com/mbhangui/indimail-mta/wiki/3.qgetservbyport) - get service entry  
[qgetgrent\_r (3)](https://github.com/mbhangui/indimail-mta/wiki/3.qgetgrent_r) - get group file entry reentrantly  
[qgetgrnam (3)](https://github.com/mbhangui/indimail-mta/wiki/3.qgetgrnam) - get group file entry  
[qgetpwent\_r (3)](https://github.com/mbhangui/indimail-mta/wiki/3.qgetpwent_r) - get passwd file entry reentrantly  
[qgetpwnam (3)](https://github.com/mbhangui/indimail-mta/wiki/3.qgetpwnam) - get password file entry  
[qgetservbyname (3)](https://github.com/mbhangui/indimail-mta/wiki/3.qgetservbyname) - get service entry  
[qgetservbyname\_r (3)](https://github.com/mbhangui/indimail-mta/wiki/3.qgetservbyname_r) - get service entry (reentrant)  
[qgetservbyport\_r (3)](https://github.com/mbhangui/indimail-mta/wiki/3.qgetservbyport_r) - get service entry (reentrant)  
[qgetservent (3)](https://github.com/mbhangui/indimail-mta/wiki/3.qgetservent) - get service entry  
[qgetservent\_r (3)](https://github.com/mbhangui/indimail-mta/wiki/3.qgetservent_r) - get service entry (reentrant)  
[qtime (3)](https://github.com/mbhangui/indimail-mta/wiki/3.qtime) - transform date and time to ASCII  
[range\_ptrinbuf (3)](https://github.com/mbhangui/indimail-mta/wiki/3.range_ptrinbuf) - range check pointer in buffer  
[range\_str2inbuf (3)](https://github.com/mbhangui/indimail-mta/wiki/3.range_str2inbuf) - range check for string in buffer  
[range\_str4inbuf (3)](https://github.com/mbhangui/indimail-mta/wiki/3.range_str4inbuf) - range check for string in buffer  
[range\_strinbuf (3)](https://github.com/mbhangui/indimail-mta/wiki/3.range_strinbuf) - range check for string in buffer  
[range\_validbuf (3)](https://github.com/mbhangui/indimail-mta/wiki/3.range_validbuf) - range check buffer  
[rewritehost (3)](https://github.com/mbhangui/indimail-mta/wiki/3.rewritehost) - make syntactic changes to host names  
[scan\_8long (3)](https://github.com/mbhangui/indimail-mta/wiki/3.scan_8long) - parse an unsigned long integer in octal ASCII representation  
[scan\_double (3)](https://github.com/mbhangui/indimail-mta/wiki/3.scan_double) - parse a floating point number in decimal ASCII representation  
[scan\_int (3)](https://github.com/mbhangui/indimail-mta/wiki/3.scan_int) - parse an integer in decimal ASCII representation  
[scan\_long (3)](https://github.com/mbhangui/indimail-mta/wiki/3.scan_long) - parse an long integer in decimal ASCII representation  
[scan\_plusminus (3)](https://github.com/mbhangui/indimail-mta/wiki/3.scan_plusminus) - parse '+' or '-'  
[scan\_uint (3)](https://github.com/mbhangui/indimail-mta/wiki/3.scan_uint) - parse an unsigned integer in decimal ASCII representation  
[scan\_ulong (3)](https://github.com/mbhangui/indimail-mta/wiki/3.scan_ulong) - parse an unsigned long integer in decimal ASCII representation  
[scan\_ulonglong (3)](https://github.com/mbhangui/indimail-mta/wiki/3.scan_ulonglong) - parse an unsigned long integer in decimal ASCII representation  
[scan\_ushort (3)](https://github.com/mbhangui/indimail-mta/wiki/3.scan_ushort) - parse an unsigned short integer in decimal ASCII representation  
[scan\_xlong (3)](https://github.com/mbhangui/indimail-mta/wiki/3.scan_xlong) - parse an unsigned long integer in hexadecimal ASCII representation  
[setuser\_privileges (3)](https://github.com/mbhangui/indimail-mta/wiki/3.setuser_privileges) - set user identity  
[setuserid (3)](https://github.com/mbhangui/indimail-mta/wiki/3.setuserid) - set user identity  
[sgetopt (3)](https://github.com/mbhangui/indimail-mta/wiki/3.sgetopt) - get option character from command line  
[str\_chr (3)](https://github.com/mbhangui/indimail-mta/wiki/3.str_chr) - find character in ASCIIZ string  
[str\_copy (3)](https://github.com/mbhangui/indimail-mta/wiki/3.str_copy) - copy an ASCIIZ string  
[str\_diff (3)](https://github.com/mbhangui/indimail-mta/wiki/3.str_diff) - compare two ASCIIZ strings  
[str\_diffn (3)](https://github.com/mbhangui/indimail-mta/wiki/3.str_diffn) - compare two ASCIIZ strings  
[str\_len (3)](https://github.com/mbhangui/indimail-mta/wiki/3.str_len) - find length of ASCIIZ string  
[str\_rchr (3)](https://github.com/mbhangui/indimail-mta/wiki/3.str_rchr) - find character in ASCIIZ string  
[str\_start (3)](https://github.com/mbhangui/indimail-mta/wiki/3.str_start) - compare prefixes of strings  
[str\_str (3)](https://github.com/mbhangui/indimail-mta/wiki/3.str_str) - locate a substring  
[str\_tok (3)](https://github.com/mbhangui/indimail-mta/wiki/3.str_tok) - extract tokens from strings  
[stralloc (3)](https://github.com/mbhangui/indimail-mta/wiki/3.stralloc) - dynamically allocated strings  
[sub\_of (3)](https://github.com/mbhangui/indimail-mta/wiki/3.sub_of) - subtract two integers, check for arithmetic overflow  
[subgetopt (3)](https://github.com/mbhangui/indimail-mta/wiki/3.subgetopt) - get option character from command line  
[substdio (3)](https://github.com/mbhangui/indimail-mta/wiki/3.substdio) - the Sub-Standard Input/Output Library  
[substdio\_copy (3)](https://github.com/mbhangui/indimail-mta/wiki/3.substdio_copy) - copy an entire input to output  
[substdio\_in (3)](https://github.com/mbhangui/indimail-mta/wiki/3.substdio_in) - substdio input routines  
[substdio\_out (3)](https://github.com/mbhangui/indimail-mta/wiki/3.substdio_out) - substdio output routines  
[tai (3)](https://github.com/mbhangui/indimail-mta/wiki/3.tai) - manipulate times with 1-second precision  
[tai\_add (3)](https://github.com/mbhangui/indimail-mta/wiki/3.tai_add) - add two struct tai  
[tai\_approx (3)](https://github.com/mbhangui/indimail-mta/wiki/3.tai_approx) - return double-precision approximation  
[tai\_less (3)](https://github.com/mbhangui/indimail-mta/wiki/3.tai_less) - compare two struct tai  
[tai\_now (3)](https://github.com/mbhangui/indimail-mta/wiki/3.tai_now) - get current time, with 1-second precision  
[tai\_pack (3)](https://github.com/mbhangui/indimail-mta/wiki/3.tai_pack) - convert TAI64 labels to external format  
[tai\_sub (3)](https://github.com/mbhangui/indimail-mta/wiki/3.tai_sub) - subtract two struct tai  
[tai\_unpack (3)](https://github.com/mbhangui/indimail-mta/wiki/3.tai_unpack) - convert to external TAI64 format  
[taia (3)](https://github.com/mbhangui/indimail-mta/wiki/3.taia) - manipulate times with 1-attosecond precision  
[taia\_addsec (3)](https://github.com/mbhangui/indimail-mta/wiki/3.taia_addsec) - add n seconds to a struct taia  
[taia\_now (3)](https://github.com/mbhangui/indimail-mta/wiki/3.taia_now) - get current time, with 1-attosecond precision  
[taia\_pack (3)](https://github.com/mbhangui/indimail-mta/wiki/3.taia_pack) - convert TAI64NA labels to external format  
[taia\_unpack (3)](https://github.com/mbhangui/indimail-mta/wiki/3.taia_unpack) - convert to external TAI64NA format  
[uint16\_pack (3)](https://github.com/mbhangui/indimail-mta/wiki/3.uint16_pack) - write an unsigned little-endian 16-bit integer  
[uint16\_pack\_big (3)](https://github.com/mbhangui/indimail-mta/wiki/3.uint16_pack_big) - write an unsigned big-endian 16-bit integer  
[uint16\_read (3)](https://github.com/mbhangui/indimail-mta/wiki/3.uint16_read) - read an unsigned little-endian 16-bit integer  
[uint16\_read\_big (3)](https://github.com/mbhangui/indimail-mta/wiki/3.uint16_read_big) - read an unsigned big-endian 16-bit integer  
[uint16\_unpack (3)](https://github.com/mbhangui/indimail-mta/wiki/3.uint16_unpack) - read an unsigned little-endian 16-bit integer  
[uint16\_unpack\_big (3)](https://github.com/mbhangui/indimail-mta/wiki/3.uint16_unpack_big) - read an unsigned big-endian 16-bit integer  
[uint32\_pack (3)](https://github.com/mbhangui/indimail-mta/wiki/3.uint32_pack) - write an unsigned little-endian 32-bit integer  
[uint32\_pack\_big (3)](https://github.com/mbhangui/indimail-mta/wiki/3.uint32_pack_big) - write an unsigned big-endian 32-bit integer  
[uint32\_read (3)](https://github.com/mbhangui/indimail-mta/wiki/3.uint32_read) - read an unsigned little-endian 32-bit integer  
[uint32\_read\_big (3)](https://github.com/mbhangui/indimail-mta/wiki/3.uint32_read_big) - read an unsigned big-endian 32-bit integer  
[uint32\_unpack (3)](https://github.com/mbhangui/indimail-mta/wiki/3.uint32_unpack) - read an unsigned little-endian 32-bit integer  
[uint32\_unpack\_big (3)](https://github.com/mbhangui/indimail-mta/wiki/3.uint32_unpack_big) - read an unsigned big-endian 32-bit integer  
[uint64\_pack (3)](https://github.com/mbhangui/indimail-mta/wiki/3.uint64_pack) - write an unsigned little-endian 64-bit integer  
[uint64\_pack\_big (3)](https://github.com/mbhangui/indimail-mta/wiki/3.uint64_pack_big) - write an unsigned big-endian 64-bit integer  
[uint64\_read (3)](https://github.com/mbhangui/indimail-mta/wiki/3.uint64_read) - read an unsigned little-endian 64-bit integer  
[uint64\_read\_big (3)](https://github.com/mbhangui/indimail-mta/wiki/3.uint64_read_big) - read an unsigned big-endian 64-bit integer  
[uint64\_unpack (3)](https://github.com/mbhangui/indimail-mta/wiki/3.uint64_unpack) - read an unsigned little-endian 64-bit integer  
[uint64\_unpack\_big (3)](https://github.com/mbhangui/indimail-mta/wiki/3.uint64_unpack_big) - read an unsigned big-endian 64-bit integer  
[umult16 (3)](https://github.com/mbhangui/indimail-mta/wiki/3.umult16) - integer multiplication with overflow checking  
[umult32 (3)](https://github.com/mbhangui/indimail-mta/wiki/3.umult32) - integer multiplication with overflow checking  
[umult64 (3)](https://github.com/mbhangui/indimail-mta/wiki/3.umult64) - integer multiplication with overflow checking  
[wait (3)](https://github.com/mbhangui/indimail-mta/wiki/3.wait) - check child process status  
  
# MISCELLANEOUS

## man2md Source Code

```
#!/bin/sh
# man2md: Convert entire set of indimail man pages to github markdown
# this script cycles through all of indimail's source directories
# and uses the make command to install just the man pages
# it then uses sorcery to convert them into github markdown
# License: GPLv2

# $Id: man2md,v 1.1 2022-09-02 18:04:17+05:30 Cprogrammer Exp mbhangui $

# $Log: man2md,v $
# Revision 1.1  2022-09-02 18:04:17+05:30  Cprogrammer
# Initial revision
#

install_man_pages()
{
	/bin/rm -rf $base/wikis/man
	mkdir -p $base/wikis/man/usr/share/man
	for i in 1 3 5 7 8
	do
		mkdir -p $base/wikis/man/man"$i"
	done
	cd $base/wikis/man/usr/share/man
	for i in 1 3 5 7 8
	do
		ln -s $base/wikis/man/man"$i"
	done
	for i in daemontools ucspi-tcp indimail-mta
	do
		cd $base/indimail-mta/$i-x
		./installer $base/wikis/man < MAN > /dev/null
	done
	for i in libdkim libsrs2
	do
		cd $base/indimail-mta/$i-x
		make -s DESTDIR=$base/wikis/man install-man >/dev/null
	done
	cd $base/libqmail
	make DESTDIR=$base/wikis/man install-man >/dev/null
	for i in indimail altermime flash fortune iwebadmin \
		logalert mpack nssd pam-multi procmail ripmime fetchmail
	do
		cd $base/indimail-virtualdomains/$i-x
		make -s DESTDIR=$base/wikis/man install-man >/dev/null
	done
	cd $base/indimail-virtualdomains/indimail-spamfilter-x/doc
	make -s DESTDIR=$base/wikis/man install-man >/dev/null

	for i in authlib imap liblock maildir maildrop rfc2045 \
		rfc822 tcpd
	do
		cd $base/indimail-virtualdomains/courier-imap-x/libs/$i
		make -s DESTDIR=$base/wikis/man install-man >/dev/null
	done
	cd $base/wikis/man
	for i in $(find . -type f -exec grep -l "^\.so" {} \;)
	do
		fn=$(basename $i)
		file=$(cat $i |awk '{print $2}')
		/bin/rm -f $i
		fdir=$(dirname $file)
		cd $base/wikis/man/$fdir
		ln $base/wikis/man/$file $fn
		cd $base/wikis/man
	done
	/bin/rm -f $base/wikis/man/man5/rfc-*
	cd $base/wikis
}

base=/usr/local/src
url="https://github.com/mbhangui/indimail-mta/wiki"
/bin/rm -rf manpages
echo "Installing man pages"
install_man_pages
/bin/rm -f man/man7/IndiMail.7
for i in 1 3 5 7 8
do
	mkdir -p manpages/man"$i"
done

echo "Converting manpages to markdown"
find $base/wikis/man -type f -print | while read line
do
	fn=$(basename $line | sed -e 's{.[0-9]${{')
	md_dir=$(dirname $line | sed -e 's/man/manpages/')
	section=$(echo $line|cut -d. -f2)
	printf "\rConverting %-30s" $(basename $line)
	pandoc --from man --to gfm < $line > $md_dir/$section.$fn.md
done
printf "\r%-30s\n" "Done"

echo "Creating man db index"
env MANPATH=/usr/local/src/wikis/man mandb -qps ./man

echo "Creating manpages.md"
for i in 1 3 5 7 8
do
	/bin/rm -f daemontools.$i.md ucspi-tcp.$i.md indimail-mta.$i.md indimail-virtualdomains.$i.md \
		indimail-spamfilter.$i.md courier-imap.$i.md libdkim.$i.md libsrs2.$i.md libqmail.$i.md \
		fetchmail.$i.md unknown.$i.md
done
for i in 1 3 5 7 8
do
	env MANPATH=/usr/local/src/wikis/man man -k "" | grep "($i)" | while read line
	do
		set $line
		topic1=$1
		echo "$line" | grep "$1 ($i)" >/dev/null
		if [ $? -ne 0 ] ; then
			continue
		fi
		topic2=$(echo $1 | sed -e 's{_{\\_{g')
		if [ $? -ne 0 ] ; then
			break
		fi
		shift 3
		if [ -f $base/indimail-mta/daemontools-x/$topic1.$i ] ; then
			echo "[$topic2 ($i)]($url/$i.$topic1) - $*  " >> daemontools.$i.md
			continue
		elif [ -f $base/indimail-mta/ucspi-tcp-x/$topic1.$i ] ; then
			echo "[$topic2 ($i)]($url/$i.$topic1) - $*  " >> ucspi-tcp.$i.md
			continue
		elif [ -f $base/indimail-mta/indimail-mta-x/$topic1.$i ] ; then
			echo "[$topic2 ($i)]($url/$i.$topic1) - $*  " >> indimail-mta.$i.md
			continue
		elif [ -f $base/indimail-mta/libdkim-x/$topic1.$i ] ; then
			echo "[$topic2 ($i)]($url/$i.$topic1) - $*  " >> libdkim.$i.md
			continue
		elif [ -f $base/indimail-mta/libsrs2-x/$topic1.$i ] ; then
			echo "[$topic2 ($i)]($url/$i.$topic1) - $*  " >> libsrs2.$i.md
			continue
		elif [ -f $base/libqmail/base/$topic1.$i ] ; then
			echo "[$topic2 ($i)]($url/$i.$topic1) - $*  " >> libqmail.$i.md
			continue
		elif [ -f $base/libqmail/array/$topic1.$i ] ; then
			echo "[$topic2 ($i)]($url/$i.$topic1) - $*  " >> libqmail.$i.md
			continue
		elif [ -f $base/libqmail/mult/$topic1.$i ] ; then
			echo "[$topic2 ($i)]($url/$i.$topic1) - $*  " >> libqmail.$i.md
			continue
		elif [ -f $base/libqmail/textcode/$topic1.$i ] ; then
			echo "[$topic2 ($i)]($url/$i.$topic1) - $*  " >> libqmail.$i.md
			continue
		elif [ -f $base/indimail-virtualdomains/indimail-x/$topic1.$i ] ; then
			echo "[$topic2 ($i)]($url/$i.$topic1) - $*  " >> indimail-virtualdomains.$i.md
			continue
		elif [ -f $base/indimail-virtualdomains/altermime-x/$topic1.$i ] ; then
			echo "[$topic2 ($i)]($url/$i.$topic1) - $*  " >> indimail-virtualdomains.$i.md
			continue
		elif [ -f $base/indimail-virtualdomains/ripmime-x/$topic1.$i ] ; then
			echo "[$topic2 ($i)]($url/$i.$topic1) - $*  " >> indimail-virtualdomains.$i.md
			continue
		elif [ -f $base/indimail-virtualdomains/flash-x/$topic1.$i ] ; then
			echo "[$topic2 ($i)]($url/$i.$topic1) - $*  " >> indimail-virtualdomains.$i.md
			continue
		elif [ -f $base/indimail-virtualdomains/fortune-x/$topic1.man ] ; then
			echo "[$topic2 ($i)]($url/$i.$topic1) - $*  " >> indimail-virtualdomains.$i.md
			continue
		elif [ -f $base/indimail-virtualdomains/mpack-x/$topic1.$i ] ; then
			echo "[$topic2 ($i)]($url/$i.$topic1) - $*  " >> indimail-virtualdomains.$i.md
			continue
		elif [ -f $base/indimail-virtualdomains/iwebadmin-x/$topic1.$i ] ; then
			echo "[$topic2 ($i)]($url/$i.$topic1) - $*  " >> indimail-virtualdomains.$i.md
			continue
		elif [ -f $base/indimail-virtualdomains/logalert-x/$topic1.$i ] ; then
			echo "[$topic2 ($i)]($url/$i.$topic1) - $*  " >> indimail-virtualdomains.$i.md
			continue
		elif [ -f $base/indimail-virtualdomains/nssd-x/$topic1.$i ] ; then
			echo "[$topic2 ($i)]($url/$i.$topic1) - $*  " >> indimail-virtualdomains.$i.md
			continue
		elif [ -f $base/indimail-virtualdomains/pam-multi-x/$topic1.$i ] ; then
			echo "[$topic2 ($i)]($url/$i.$topic1) - $*  " >> indimail-virtualdomains.$i.md
			continue
		elif [ -f $base/indimail-virtualdomains/procmail-x/$topic1.$i ] ; then
			echo "[$topic2 ($i)]($url/$i.$topic1) - $*  " >> indimail-virtualdomains.$i.md
			continue
		elif [ -f $base/indimail-virtualdomains/indimail-spamfilter-x/doc/$topic1.$i ] ; then
			echo "[$topic2 ($i)]($url/$i.$topic1) - $*  " >> indimail-spamfilter.$i.md
			continue
		elif [ -f $base/indimail-virtualdomains/fetchmail-x/$topic1.man ] ; then
			echo "[$topic2 ($i)]($url/$i.$topic1) - $*  " >> fetchmail.$i.md
			continue
		fi
		found=0
		for j in authlib imap liblock maildir maildrop rfc2045 rfc822 tcpd
		do
			if [ -f $base/indimail-virtualdomains/courier-imap-x/libs/$j/$topic1.$i ] ; then
				echo "[$topic2 ($i)]($url/$i.$topic1) - $*  " >> courier-imap.$i.md
				found=1
				break
			fi
		done
		if [ $found -eq 1 ] ; then
			continue
		fi
		echo "[$topic2 ($i)]($url/$i.$topic1) - $*  " >> unknown.$i.md
	done
done
/bin/rm -f manpages.md
total_count=$(wc -l *.[1,5,7,8].md | grep total| awk '{print $1}')
api_count=$(wc -l *.3.md | grep total| awk '{print $1}')
(
echo "# INTRODUCTION"
echo ""
echo "This page documents $total_count manuals for indimail, indimail-mta and associated software, and $api_count manuals for API. They are listed under the below standard man page sections. These manuals have been converted from the original UNIX man pages using [pandoc](https://pandoc.org/). This page and the conversion to markdown have been done using a script named \`man2md\`. If your project has large number of man pages, you can use man2md to generate the markdown formatted pages and upload them to github. It is provided 'as is' with no implied warranty. You will have to modify it for your project"
echo ""
echo " [Section 1 - General Commands](#section-1---general-commands)  "
echo " [Section 8 - System Administration Commands and Daemons](#section-8---system-administration-commands-and-daemons)  "
echo " [Section 5 - File Formats and Conventions](#section-5---file-formats-and-conventions)  "
echo " [Section 7 - Miscellaneous](#section-7---miscellaneous)  "
echo " [Section 3 - Library Functions](#section-3---library-functions)"
echo " [man2md source code](#man2md-source-code)"
echo ""
for i in 1 8 5 7 3
do
	echo -n "## Section $i - "
	case $i in
		1)
		echo "General Commands"
		;;
		3)
		echo "Library Functions"
		;;
		5)
		echo "File Formats and Conventions"
		;;
		7)
		echo "Miscellaneous"
		;;
		8)
		echo "System Administration Commands and Daemons"
		;;
	esac
	echo ""
	for j in daemontools ucspi-tcp indimail-mta indimail-virtualdomains \
		indimail-spamfilter courier-imap fetchmail libdkim libsrs2 libqmail
	do
		if [ -s $j.$i.md ] ; then
			count=$(wc -l $j.$i.md | awk '{print $1}')
			echo "### $j"
			if [ $count -eq 1 ] ; then
				echo "$count manual  "
			else
				echo "$count manuals  "
			fi
			echo ""
			cat $j.$i.md
			echo "  "
		fi
		rm -f $j.$i.md
	done
done
echo "# MISCELLANEOUS"
echo ""
echo "## man2md Source Code"
echo ""
echo "\`\`\`"
cat $0
echo "\`\`\`"
) > manpages.md
found=0
for i in 1 3 5 7 8
do
	if [ -f unknown.$i.md ] ; then
		echo "WARNING!!! Could not classify below manual/manualss in section $i"
		cat unknown.$i.md
		found=1
	fi
done
if [ $found -eq 0 ] ; then
	echo "Hip Hip Hurray"
	/bin/rm -rf man
fi
```
