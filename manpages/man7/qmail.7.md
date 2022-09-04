# NAME

qmail - overview of qmail documentation

# INTRODUCTION

**qmail** is a secure, reliable, efficient, simple message transfer
agent.

Users who want to control incoming messages should read
**dot-qmail**(5). Available commands for the **.qmail** file include
**qbiff**(1), **qreceipt**(1), **forward**(1), **rrforward**(1),
**bouncesaying**(1), and **condredirect**(1). Other helpful commands
include **qmaildirmake**(1), **maildir2mbox**(1), and
**qmaildirwatch**(1).

System administrators who want to control the entire **qmail** system
should start with **qmail-control**(5) and **qmail-start**(8) (
**qmail-start** also has documentation on qscheduler). There are three
queue-monitoring tools: **qmail-qread**(8), **qmail-qstat**(8), and
**qmail-tcpto**(8). Incoming SMTP connections are handled by
**qmail-smtpd**(8).

**qmail** offers two command-line message-sending interfaces:
**qmail-inject**(8) and **mailsubj**(1). For background information on
Internet mail messages, see **addresses**(5), **envelopes**(5),
**qmail-header**(5), and **forgeries**(7).

Miscellaneous documentation includes **qmail-limits**(7) and
**qmail-pop3d**(8).

This documentation describes version 1.03 of **qmail**.

# SEE ALSO
[addcr(1)](https://github.com/mbhangui/indimail-mta/wiki/addcr.1),
[argv0(1)](https://github.com/mbhangui/indimail-mta/wiki/argv0.1),
[bouncesaying(1)](https://github.com/mbhangui/indimail-mta/wiki/bouncesaying.1),
[columnt(1)](https://github.com/mbhangui/indimail-mta/wiki/columnt.1),
[condredirect(1)](https://github.com/mbhangui/indimail-mta/wiki/condredirect.1),
[date@(1)](https://github.com/mbhangui/indimail-mta/wiki/date@.1),
[delcr(1)](https://github.com/mbhangui/indimail-mta/wiki/delcr.1),
[except(1)](https://github.com/mbhangui/indimail-mta/wiki/except.1),
[fetchmail(1)](https://github.com/mbhangui/indimail-mta/wiki/fetchmail.1),
[fetchmailconf(1)](https://github.com/mbhangui/indimail-mta/wiki/fetchmailconf.1),
[finger@(1)](https://github.com/mbhangui/indimail-mta/wiki/finger@.1),
[fixcrio(1)](https://github.com/mbhangui/indimail-mta/wiki/fixcrio.1),
[forward(1)](https://github.com/mbhangui/indimail-mta/wiki/forward.1),
[http@(1)](https://github.com/mbhangui/indimail-mta/wiki/http@.1),
[maildir2mbox(1)](https://github.com/mbhangui/indimail-mta/wiki/maildir2mbox.1),
[maildirmake(1)](https://github.com/mbhangui/indimail-mta/wiki/maildirmake.1),
[maildirqmtp(1)](https://github.com/mbhangui/indimail-mta/wiki/maildirqmtp.1),
[maildirserial(1)](https://github.com/mbhangui/indimail-mta/wiki/maildirserial.1),
[maildirsmtp(1)](https://github.com/mbhangui/indimail-mta/wiki/maildirsmtp.1),
[qmaildirwatch(1)](https://github.com/mbhangui/indimail-mta/wiki/qmaildirwatch.1),
[mailsubj(1)](https://github.com/mbhangui/indimail-mta/wiki/mailsubj.1),
[matchup(1)](https://github.com/mbhangui/indimail-mta/wiki/matchup.1),
[mconnect(1)](https://github.com/mbhangui/indimail-mta/wiki/mconnect.1),
[preline(1)](https://github.com/mbhangui/indimail-mta/wiki/preline.1),
qbiff(1)
[qreceipt(1)](https://github.com/mbhangui/indimail-mta/wiki/qreceipt.1),
[rblsmtpd(1)](https://github.com/mbhangui/indimail-mta/wiki/rblsmtpd.1),
[recordio(1)](https://github.com/mbhangui/indimail-mta/wiki/recordio.1),
[serialqmtp(1)](https://github.com/mbhangui/indimail-mta/wiki/serialqmtp.1),
[serialsmtp(1)](https://github.com/mbhangui/indimail-mta/wiki/serialsmtp.1),
setlock(1)
[tcp-env(1)](https://github.com/mbhangui/indimail-mta/wiki/tcp-env.1),
[tcpcat(1)](https://github.com/mbhangui/indimail-mta/wiki/tcpcat.1),
[tcpclient(1)](https://github.com/mbhangui/indimail-mta/wiki/tcpclient.1),
[tcprules(1)](https://github.com/mbhangui/indimail-mta/wiki/tcprules.1),
[tcprulescheck(1)](https://github.com/mbhangui/indimail-mta/wiki/tcprulescheck.1),
[tcpserver(1)](https://github.com/mbhangui/indimail-mta/wiki/tcpserver.1),
[who@(1)](https://github.com/mbhangui/indimail-mta/wiki/who@.1),
[xqp(1)](https://github.com/mbhangui/indimail-mta/wiki/xqp.1),
[xrecipient(1)](https://github.com/mbhangui/indimail-mta/wiki/xrecipient.1),
[xsender(1)](https://github.com/mbhangui/indimail-mta/wiki/xsender.1),
[alloc(3)](https://github.com/mbhangui/indimail-mta/wiki/alloc.3),
[caldate(3)](https://github.com/mbhangui/indimail-mta/wiki/caldate.3),
[caldate_mjd(3)](https://github.com/mbhangui/indimail-mta/wiki/caldate_mjd.3),
[caltime(3)](https://github.com/mbhangui/indimail-mta/wiki/caltime.3),
[caltime_tai(3)](https://github.com/mbhangui/indimail-mta/wiki/caltime_tai.3),
[case(3)](https://github.com/mbhangui/indimail-mta/wiki/case.3),
[cdb(3)](https://github.com/mbhangui/indimail-mta/wiki/cdb.3),
[coe(3)](https://github.com/mbhangui/indimail-mta/wiki/coe.3),
[config(3)](https://github.com/mbhangui/indimail-mta/wiki/config.3),
[datetime(3)](https://github.com/mbhangui/indimail-mta/wiki/datetime.3),
[direntry(3)](https://github.com/mbhangui/indimail-mta/wiki/direntry.3),
[env(3)](https://github.com/mbhangui/indimail-mta/wiki/env.3),
error(3)
[error_str(3)](https://github.com/mbhangui/indimail-mta/wiki/error_str.3),
[error_temp(3)](https://github.com/mbhangui/indimail-mta/wiki/error_temp.3),
[fd_copy(3)](https://github.com/mbhangui/indimail-mta/wiki/fd_copy.3),
[fd_move(3)](https://github.com/mbhangui/indimail-mta/wiki/fd_move.3),
[fifo_make(3)](https://github.com/mbhangui/indimail-mta/wiki/fifo_make.3),
[getln(3)](https://github.com/mbhangui/indimail-mta/wiki/getln.3),
[getln2(3)](https://github.com/mbhangui/indimail-mta/wiki/getln2.3),
[leapsecs(3)](https://github.com/mbhangui/indimail-mta/wiki/leapsecs.3),
[mess822_date(3)](https://github.com/mbhangui/indimail-mta/wiki/mess822_date.3),
[now(3)](https://github.com/mbhangui/indimail-mta/wiki/now.3),
[sgetopt(3)](https://github.com/mbhangui/indimail-mta/wiki/sgetopt.3),
[stralloc(3)](https://github.com/mbhangui/indimail-mta/wiki/stralloc.3),
[subgetopt(3)](https://github.com/mbhangui/indimail-mta/wiki/subgetopt.3),
[tai(3)](https://github.com/mbhangui/indimail-mta/wiki/tai.3),
[tai_now(3)](https://github.com/mbhangui/indimail-mta/wiki/tai_now.3),
[tai_pack(3)](https://github.com/mbhangui/indimail-mta/wiki/tai_pack.3),
[wait(3)](https://github.com/mbhangui/indimail-mta/wiki/wait.3),
[addresses(5)](https://github.com/mbhangui/indimail-mta/wiki/addresses.5),
[dot-qmail(5)](https://github.com/mbhangui/indimail-mta/wiki/dot-qmail.5),
[envelopes(5)](https://github.com/mbhangui/indimail-mta/wiki/envelopes.5),
[maildir(5)](https://github.com/mbhangui/indimail-mta/wiki/maildir.5),
[mbox(5)](https://github.com/mbhangui/indimail-mta/wiki/mbox.5),
[qmail-control(5)](https://github.com/mbhangui/indimail-mta/wiki/qmail-control.5),
[qmail-header(5)](https://github.com/mbhangui/indimail-mta/wiki/qmail-header.5),
[qmail-log(5)](https://github.com/mbhangui/indimail-mta/wiki/qmail-log.5),
qmail-spamthrottle(5)
[qmail-users(5)](https://github.com/mbhangui/indimail-mta/wiki/qmail-users.5),
rfc-1321(5)
rfc-1893(5)
rfc-1894(5)
rfc-1985(5)
rfc-2104(5)
rfc-2821(5)
rfc-822(5)
[tcp-environ(5)](https://github.com/mbhangui/indimail-mta/wiki/tcp-environ.5),
[forgeries(7)](https://github.com/mbhangui/indimail-mta/wiki/forgeries.7),
[qmail-limits(7)](https://github.com/mbhangui/indimail-mta/wiki/qmail-limits.7),
[qmail(7)](https://github.com/mbhangui/indimail-mta/wiki/qmail.7),
[envdir(8)](https://github.com/mbhangui/indimail-mta/wiki/envdir.8),
[envuidgid(8)](https://github.com/mbhangui/indimail-mta/wiki/envuidgid.8),
[fghack(8)](https://github.com/mbhangui/indimail-mta/wiki/fghack.8),
[multilog(8)](https://github.com/mbhangui/indimail-mta/wiki/multilog.8),
[pgrphack(8)](https://github.com/mbhangui/indimail-mta/wiki/pgrphack.8),
[qmail-clean(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-clean.8),
[qmail-command(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-command.8),
[qmail-getpw(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-getpw.8),
[qmail-inject(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-inject.8),
[qmail-local(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-local.8),
[qmail-lspawn(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-lspawn.8),
[qmail-multi(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-multi.8),
[qmail-newmrh(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-newmrh.8),
[qmail-newu(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-newu.8),
qmail-pop3d(8)
qmail-popup(8)
[qmail-pw2u(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-pw2u.8),
[qmail-qmqpc(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-qmqpc.8),
[qmail-qmqpd(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-qmqpd.8),
[qmail-qmtpd(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-qmtpd.8),
[qmail-qread(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-qread.8),
qmail-qstat(8)
[qmail-queue(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-queue.8),
[qmail-remote(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-remote.8),
[qmail-rspawn(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-rspawn.8),
[qmail-send(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-send.8),
[qmail-showctl(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-showctl.8),
[qmail-smtpd(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-smtpd.8),
[qmail-start(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-start.8),
[qmail-tcpok(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-tcpok.8),
[qmail-tcpto(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-tcpto.8),
qmail-todo(0)
[qmail-todo(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-todo.8),
[readproctitle(8)](https://github.com/mbhangui/indimail-mta/wiki/readproctitle.8),
[setlock(8)](https://github.com/mbhangui/indimail-mta/wiki/setlock.8),
[setuidgid(8)](https://github.com/mbhangui/indimail-mta/wiki/setuidgid.8),
[softlimit(8)](https://github.com/mbhangui/indimail-mta/wiki/softlimit.8),
[splogger(8)](https://github.com/mbhangui/indimail-mta/wiki/splogger.8),
[supervise(8)](https://github.com/mbhangui/indimail-mta/wiki/supervise.8),
[svc(8)](https://github.com/mbhangui/indimail-mta/wiki/svc.8),
[svok(8)](https://github.com/mbhangui/indimail-mta/wiki/svok.8),
[svscan(8)](https://github.com/mbhangui/indimail-mta/wiki/svscan.8),
[svscanboot(8)](https://github.com/mbhangui/indimail-mta/wiki/svscanboot.8),
[svstat(8)](https://github.com/mbhangui/indimail-mta/wiki/svstat.8),
[tai64n(8)](https://github.com/mbhangui/indimail-mta/wiki/tai64n.8),
[tai64nlocal(8)](https://github.com/mbhangui/indimail-mta/wiki/tai64nlocal.8),
[tai64nunix(8)](https://github.com/mbhangui/indimail-mta/wiki/tai64nunix.8),
