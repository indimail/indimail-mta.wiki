# NAME

indimail-mta - overview of indimail-mta documentation

# INTRODUCTION

**indimail-mta** is a rewrite of qmail which is a secure, reliable,
efficient, simple message transfer agent.

Users who want to control incoming messages should read
**dot-qmail**(5). Available commands for the **.qmail** file include
**qbiff**(1), **qreceipt**(1), **forward**(1), **rrforward**(1),
**bouncesaying**(1), and **condredirect**(1). Other helpful commands
include **qmaildirmake**(1), **maildir2mbox**(1), and
**qmaildirwatch**(1).

System administrators who want to control the entire **indimail-mta**
system should start with **svscan**(8), **supervise**(8),
**indimail-control**(5), **indimail-env**(5), **indimail-services**(7)
and **qmail-start**(8) / **slowq-start**(8) (**qmail-start** also has
documentation on **qscheduler**(8)). There is a web administration tool
**iwebadmin**(1) to carry out basic admin activities like user addition,
deletion, modification, basic mailing list adminisration, setting
forwards and autoresponders.

There are four queue-monitoring tools: **qmail-qread**(8),
**qmonitor**(8), **qtop**(8), and **qmail-tcpto**(8). Incoming SMTP
connections are handled by **qmail-smtpd**(8) running under
**tcpserver**(1). rblsmtpd(1) can be used to block mail from RBL-listed
sites.

**qmail** offers two command-line message-sending interfaces:
**qmail-inject**(8) and **mailsubj**(1). For background information on
Internet mail messages, see **addresses**(5), **envelopes**(5),
**qmail-header**(5), and **forgeries**(7).

Miscellaneous documentation includes **qmail-limits**(7) and
**qmail-pop3d**(8).

This documentation describes version 3.0.3 of **indimail-mta**.

# SEE ALSO
[addcr(1)](https://github.com/mbhangui/indimail-mta/wiki/addcr.1),
[addresses(5)](https://github.com/mbhangui/indimail-mta/wiki/addresses.5),
[alloc(3)](https://github.com/mbhangui/indimail-mta/wiki/alloc.3),
[argv0(1)](https://github.com/mbhangui/indimail-mta/wiki/argv0.1),
[batv(1)](https://github.com/mbhangui/indimail-mta/wiki/batv.1),
[bouncesaying(1)](https://github.com/mbhangui/indimail-mta/wiki/bouncesaying.1),
[caldate(3)](https://github.com/mbhangui/indimail-mta/wiki/caldate.3),
[caldate_mjd(3)](https://github.com/mbhangui/indimail-mta/wiki/caldate_mjd.3),
[caltime(3)](https://github.com/mbhangui/indimail-mta/wiki/caltime.3),
[caltime_tai(3)](https://github.com/mbhangui/indimail-mta/wiki/caltime_tai.3),
[case(3)](https://github.com/mbhangui/indimail-mta/wiki/case.3),
[cdb(3)](https://github.com/mbhangui/indimail-mta/wiki/cdb.3),
[cdb-database(8)](https://github.com/mbhangui/indimail-mta/wiki/cdb-database.8),
[cdbdump(1)](https://github.com/mbhangui/indimail-mta/wiki/cdbdump.1),
[cdbget(1)](https://github.com/mbhangui/indimail-mta/wiki/cdbget.1),
[cdbgetm(1)](https://github.com/mbhangui/indimail-mta/wiki/cdbgetm.1),
[cdbmake(1)](https://github.com/mbhangui/indimail-mta/wiki/cdbmake.1),
[cdbstats(1)](https://github.com/mbhangui/indimail-mta/wiki/cdbstats.1),
[cdbtest(1)](https://github.com/mbhangui/indimail-mta/wiki/cdbtest.1),
[cleanq(8)](https://github.com/mbhangui/indimail-mta/wiki/cleanq.8),
[coe(3)](https://github.com/mbhangui/indimail-mta/wiki/coe.3),
[columnt(1)](https://github.com/mbhangui/indimail-mta/wiki/columnt.1),
[condredirect(1)](https://github.com/mbhangui/indimail-mta/wiki/condredirect.1),
[config(3)](https://github.com/mbhangui/indimail-mta/wiki/config.3),
[create_services(8)](https://github.com/mbhangui/indimail-mta/wiki/create_services.8),
[ctrlenv(8)](https://github.com/mbhangui/indimail-mta/wiki/ctrlenv.8),
[date@(1)](https://github.com/mbhangui/indimail-mta/wiki/date@.1),
[datetime(3)](https://github.com/mbhangui/indimail-mta/wiki/datetime.3),
[delcr(1)](https://github.com/mbhangui/indimail-mta/wiki/delcr.1),
[direntry(3)](https://github.com/mbhangui/indimail-mta/wiki/direntry.3),
[dnsblcheck(1)](https://github.com/mbhangui/indimail-mta/wiki/dnsblcheck.1),
[dnscname(1)](https://github.com/mbhangui/indimail-mta/wiki/dnscname.1),
[dnsfq(1)](https://github.com/mbhangui/indimail-mta/wiki/dnsfq.1),
dnsip(1)
[dnsmxip(1)](https://github.com/mbhangui/indimail-mta/wiki/dnsmxip.1),
[dnsptr(1)](https://github.com/mbhangui/indimail-mta/wiki/dnsptr.1),
[dnstlsarr(1)](https://github.com/mbhangui/indimail-mta/wiki/dnstlsarr.1),
dnstxt(1)
[dot-qmail(5)](https://github.com/mbhangui/indimail-mta/wiki/dot-qmail.5),
[env(3)](https://github.com/mbhangui/indimail-mta/wiki/env.3),
[envdir(8)](https://github.com/mbhangui/indimail-mta/wiki/envdir.8),
[envelopes(5)](https://github.com/mbhangui/indimail-mta/wiki/envelopes.5),
[envuidgid(8)](https://github.com/mbhangui/indimail-mta/wiki/envuidgid.8),
error(3)
[error_str(3)](https://github.com/mbhangui/indimail-mta/wiki/error_str.3),
[error_temp(3)](https://github.com/mbhangui/indimail-mta/wiki/error_temp.3),
[except(1)](https://github.com/mbhangui/indimail-mta/wiki/except.1),
[fd_copy(3)](https://github.com/mbhangui/indimail-mta/wiki/fd_copy.3),
[fd_move(3)](https://github.com/mbhangui/indimail-mta/wiki/fd_move.3),
[fetchmail(1)](https://github.com/mbhangui/indimail-mta/wiki/fetchmail.1),
[fetchmailconf(1)](https://github.com/mbhangui/indimail-mta/wiki/fetchmailconf.1),
[fghack(8)](https://github.com/mbhangui/indimail-mta/wiki/fghack.8),
[fifo_make(3)](https://github.com/mbhangui/indimail-mta/wiki/fifo_make.3),
[finger@(1)](https://github.com/mbhangui/indimail-mta/wiki/finger@.1),
[fixcrio(1)](https://github.com/mbhangui/indimail-mta/wiki/fixcrio.1),
[forgeries(7)](https://github.com/mbhangui/indimail-mta/wiki/forgeries.7),
[forward(1)](https://github.com/mbhangui/indimail-mta/wiki/forward.1),
[getln2(3)](https://github.com/mbhangui/indimail-mta/wiki/getln2.3),
[getln(3)](https://github.com/mbhangui/indimail-mta/wiki/getln.3),
[http@(1)](https://github.com/mbhangui/indimail-mta/wiki/http@.1),
[indimail-control(5)](https://github.com/mbhangui/indimail-mta/wiki/indimail-control.5),
[indimail-env(5)](https://github.com/mbhangui/indimail-mta/wiki/indimail-env.5),
[indimail-services(7)](https://github.com/mbhangui/indimail-mta/wiki/indimail-services.7),
[ipmeprint(8)](https://github.com/mbhangui/indimail-mta/wiki/ipmeprint.8),
[ldap-checkpwd(8)](https://github.com/mbhangui/indimail-mta/wiki/ldap-checkpwd.8),
[leapsecs(3)](https://github.com/mbhangui/indimail-mta/wiki/leapsecs.3),
[maildir2mbox(1)](https://github.com/mbhangui/indimail-mta/wiki/maildir2mbox.1),
[maildir(5)](https://github.com/mbhangui/indimail-mta/wiki/maildir.5),
[maildirmake(1)](https://github.com/mbhangui/indimail-mta/wiki/maildirmake.1),
[maildirqmtp(1)](https://github.com/mbhangui/indimail-mta/wiki/maildirqmtp.1),
[maildirserial(1)](https://github.com/mbhangui/indimail-mta/wiki/maildirserial.1),
[maildirsmtp(1)](https://github.com/mbhangui/indimail-mta/wiki/maildirsmtp.1),
[mailsubj(1)](https://github.com/mbhangui/indimail-mta/wiki/mailsubj.1),
[make-recipients(1)](https://github.com/mbhangui/indimail-mta/wiki/make-recipients.1),
[matchup(1)](https://github.com/mbhangui/indimail-mta/wiki/matchup.1),
[mbox(5)](https://github.com/mbhangui/indimail-mta/wiki/mbox.5),
[mconnect(1)](https://github.com/mbhangui/indimail-mta/wiki/mconnect.1),
[mess822_date(3)](https://github.com/mbhangui/indimail-mta/wiki/mess822_date.3),
[mini-smtpd(8)](https://github.com/mbhangui/indimail-mta/wiki/mini-smtpd.8),
mlmatchup
[multilog(8)](https://github.com/mbhangui/indimail-mta/wiki/multilog.8),
[now(3)](https://github.com/mbhangui/indimail-mta/wiki/now.3),
[ofmipd(8)](https://github.com/mbhangui/indimail-mta/wiki/ofmipd.8),
[pgrphack(8)](https://github.com/mbhangui/indimail-mta/wiki/pgrphack.8),
[plugtest(1)](https://github.com/mbhangui/indimail-mta/wiki/plugtest.1),
[preline(1)](https://github.com/mbhangui/indimail-mta/wiki/preline.1),
qbiff(1)
qfrontend
[qhpsi(8)](https://github.com/mbhangui/indimail-mta/wiki/qhpsi.8),
[qmail-cdb(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-cdb.8),
[qmail-clean(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-clean.8),
[qmail-command(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-command.8),
[qmail-daned(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-daned.8),
[qmail-direct(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-direct.8),
[qmaildirwatch(1)](https://github.com/mbhangui/indimail-mta/wiki/qmaildirwatch.1),
qmail-dk(8)
[qmail-dkim(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-dkim.8),
[qmail-getpw(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-getpw.8),
[qmail-greyd(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-greyd.8),
[qmail-header(5)](https://github.com/mbhangui/indimail-mta/wiki/qmail-header.5),
[qmail-inject(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-inject.8),
[qmail-limits(7)](https://github.com/mbhangui/indimail-mta/wiki/qmail-limits.7),
[qmail-local(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-local.8),
[qmail-log(5)](https://github.com/mbhangui/indimail-mta/wiki/qmail-log.5),
[qmail-lspawn(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-lspawn.8),
[qmail-multi(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-multi.8),
[qmail-newu(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-newu.8),
[qmail-nullqueue(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-nullqueue.8),
qmail-pop3d(8)
qmail-popup(8)
[qmail-pw2u(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-pw2u.8),
[qmail-qmqpc(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-qmqpc.8),
[qmail-qmqpd(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-qmqpd.8),
[qmail-qmtpd(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-qmtpd.8),
[qmail-qread(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-qread.8),
[qmail-queue(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-queue.8),
[qmail-remote(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-remote.8),
[qmail-rspawn(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-rspawn.8),
[qmail-send(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-send.8),
[qmail-showctl(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-showctl.8),
[qmail-smtpd(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-smtpd.8),
[qmail-spamfilter(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-spamfilter.8),
qmail-spamthrottle(5)
[qmail-sql(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-sql.8),
[qmail-start(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-start.8),
[qmail-tcpok(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-tcpok.8),
[qmail-tcpto(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-tcpto.8),
[qmail-users(5)](https://github.com/mbhangui/indimail-mta/wiki/qmail-users.5),
[qmonitor(8)](https://github.com/mbhangui/indimail-mta/wiki/qmonitor.8),
[qmta-send(8)](https://github.com/mbhangui/indimail-mta/wiki/qmta-send.8),
[qreceipt(1)](https://github.com/mbhangui/indimail-mta/wiki/qreceipt.1),
[qscanq(8)](https://github.com/mbhangui/indimail-mta/wiki/qscanq.8),
[qscanq-stdin(8)](https://github.com/mbhangui/indimail-mta/wiki/qscanq-stdin.8),
[qscheduler(8)](https://github.com/mbhangui/indimail-mta/wiki/qscheduler.8),
[rblsmtpd(1)](https://github.com/mbhangui/indimail-mta/wiki/rblsmtpd.1),
[readproctitle(8)](https://github.com/mbhangui/indimail-mta/wiki/readproctitle.8),
[recordio(1)](https://github.com/mbhangui/indimail-mta/wiki/recordio.1),
rfc-1321(5)
rfc-1893(5)
rfc-1894(5)
rfc-1985(5)
rfc-2104(5)
rfc-2821(5)
rfc-822(5)
[run-cleanq(8)](https://github.com/mbhangui/indimail-mta/wiki/run-cleanq.8),
[serialqmtp(1)](https://github.com/mbhangui/indimail-mta/wiki/serialqmtp.1),
[serialsmtp(1)](https://github.com/mbhangui/indimail-mta/wiki/serialsmtp.1),
setlock(1)
[setlock(8)](https://github.com/mbhangui/indimail-mta/wiki/setlock.8),
[setqload(8)](https://github.com/mbhangui/indimail-mta/wiki/setqload.8),
[setuidgid(8)](https://github.com/mbhangui/indimail-mta/wiki/setuidgid.8),
[sgetopt(3)](https://github.com/mbhangui/indimail-mta/wiki/sgetopt.3),
[slowq-send(8)](https://github.com/mbhangui/indimail-mta/wiki/slowq-send.8),
[slowq-start(8)](https://github.com/mbhangui/indimail-mta/wiki/slowq-start.8),
[softlimit(8)](https://github.com/mbhangui/indimail-mta/wiki/softlimit.8),
[spawn-filter(8)](https://github.com/mbhangui/indimail-mta/wiki/spawn-filter.8),
[splogger(8)](https://github.com/mbhangui/indimail-mta/wiki/splogger.8),
[sql-database(8)](https://github.com/mbhangui/indimail-mta/wiki/sql-database.8),
[stralloc(3)](https://github.com/mbhangui/indimail-mta/wiki/stralloc.3),
[subgetopt(3)](https://github.com/mbhangui/indimail-mta/wiki/subgetopt.3),
[supervise(8)](https://github.com/mbhangui/indimail-mta/wiki/supervise.8),
[surblfilter(8)](https://github.com/mbhangui/indimail-mta/wiki/surblfilter.8),
[surblqueue(8)](https://github.com/mbhangui/indimail-mta/wiki/surblqueue.8),
[svc(8)](https://github.com/mbhangui/indimail-mta/wiki/svc.8),
[svctool(8)](https://github.com/mbhangui/indimail-mta/wiki/svctool.8),
[svok(8)](https://github.com/mbhangui/indimail-mta/wiki/svok.8),
[svscan(8)](https://github.com/mbhangui/indimail-mta/wiki/svscan.8),
[svscanboot(8)](https://github.com/mbhangui/indimail-mta/wiki/svscanboot.8),
[svstat(8)](https://github.com/mbhangui/indimail-mta/wiki/svstat.8),
[sys-checkpwd(8)](https://github.com/mbhangui/indimail-mta/wiki/sys-checkpwd.8),
[tai(3)](https://github.com/mbhangui/indimail-mta/wiki/tai.3),
[tai64n(8)](https://github.com/mbhangui/indimail-mta/wiki/tai64n.8),
[tai64nlocal(8)](https://github.com/mbhangui/indimail-mta/wiki/tai64nlocal.8),
[tai64nunix(8)](https://github.com/mbhangui/indimail-mta/wiki/tai64nunix.8),
[tai_now(3)](https://github.com/mbhangui/indimail-mta/wiki/tai_now.3),
[tai_pack(3)](https://github.com/mbhangui/indimail-mta/wiki/tai_pack.3),
[tcpcat(1)](https://github.com/mbhangui/indimail-mta/wiki/tcpcat.1),
[tcpclient(1)](https://github.com/mbhangui/indimail-mta/wiki/tcpclient.1),
[tcp-env(1)](https://github.com/mbhangui/indimail-mta/wiki/tcp-env.1),
[tcp-environ(5)](https://github.com/mbhangui/indimail-mta/wiki/tcp-environ.5),
[tcprules(1)](https://github.com/mbhangui/indimail-mta/wiki/tcprules.1),
[tcprulescheck(1)](https://github.com/mbhangui/indimail-mta/wiki/tcprulescheck.1),
[tcpserver(1)](https://github.com/mbhangui/indimail-mta/wiki/tcpserver.1),
[test-recipients(1)](https://github.com/mbhangui/indimail-mta/wiki/test-recipients.1),
[todo-proc(8)](https://github.com/mbhangui/indimail-mta/wiki/todo-proc.8),
[udplogger(8)](https://github.com/mbhangui/indimail-mta/wiki/udplogger.8),
[wait(3)](https://github.com/mbhangui/indimail-mta/wiki/wait.3),
[who@(1)](https://github.com/mbhangui/indimail-mta/wiki/who@.1),
whois
[xqp(1)](https://github.com/mbhangui/indimail-mta/wiki/xqp.1),
[xrecipient(1)](https://github.com/mbhangui/indimail-mta/wiki/xrecipient.1),
[xsender(1)](https://github.com/mbhangui/indimail-mta/wiki/xsender.1),
