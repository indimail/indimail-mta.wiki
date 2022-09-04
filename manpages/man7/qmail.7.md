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
[addcr(1)](https://github.com/mbhangui/indimail-mta/wiki/1.addcr),
[argv0(1)](https://github.com/mbhangui/indimail-mta/wiki/1.argv0),
[bouncesaying(1)](https://github.com/mbhangui/indimail-mta/wiki/1.bouncesaying),
[columnt(1)](https://github.com/mbhangui/indimail-mta/wiki/1.columnt),
[condredirect(1)](https://github.com/mbhangui/indimail-mta/wiki/1.condredirect),
[date@(1)](https://github.com/mbhangui/indimail-mta/wiki/1.date@),
[delcr(1)](https://github.com/mbhangui/indimail-mta/wiki/1.delcr),
[except(1)](https://github.com/mbhangui/indimail-mta/wiki/1.except),
[fetchmail(1)](https://github.com/mbhangui/indimail-mta/wiki/1.fetchmail),
[fetchmailconf(1)](https://github.com/mbhangui/indimail-mta/wiki/1.fetchmailconf),
[finger@(1)](https://github.com/mbhangui/indimail-mta/wiki/1.finger@),
[fixcrio(1)](https://github.com/mbhangui/indimail-mta/wiki/1.fixcrio),
[forward(1)](https://github.com/mbhangui/indimail-mta/wiki/1.forward),
[http@(1)](https://github.com/mbhangui/indimail-mta/wiki/1.http@),
[maildir2mbox(1)](https://github.com/mbhangui/indimail-mta/wiki/1.maildir2mbox),
[maildirmake(1)](https://github.com/mbhangui/indimail-mta/wiki/1.maildirmake),
[maildirqmtp(1)](https://github.com/mbhangui/indimail-mta/wiki/1.maildirqmtp),
[maildirserial(1)](https://github.com/mbhangui/indimail-mta/wiki/1.maildirserial),
[maildirsmtp(1)](https://github.com/mbhangui/indimail-mta/wiki/1.maildirsmtp),
[qmaildirwatch(1)](https://github.com/mbhangui/indimail-mta/wiki/1.qmaildirwatch),
[mailsubj(1)](https://github.com/mbhangui/indimail-mta/wiki/1.mailsubj),
[matchup(1)](https://github.com/mbhangui/indimail-mta/wiki/1.matchup),
[mconnect(1)](https://github.com/mbhangui/indimail-mta/wiki/1.mconnect),
[preline(1)](https://github.com/mbhangui/indimail-mta/wiki/1.preline),
qbiff(1)
[qreceipt(1)](https://github.com/mbhangui/indimail-mta/wiki/1.qreceipt),
[rblsmtpd(1)](https://github.com/mbhangui/indimail-mta/wiki/1.rblsmtpd),
[recordio(1)](https://github.com/mbhangui/indimail-mta/wiki/1.recordio),
[serialqmtp(1)](https://github.com/mbhangui/indimail-mta/wiki/1.serialqmtp),
[serialsmtp(1)](https://github.com/mbhangui/indimail-mta/wiki/1.serialsmtp),
setlock(1)
[tcp-env(1)](https://github.com/mbhangui/indimail-mta/wiki/1.tcp-env),
[tcpcat(1)](https://github.com/mbhangui/indimail-mta/wiki/1.tcpcat),
[tcpclient(1)](https://github.com/mbhangui/indimail-mta/wiki/1.tcpclient),
[tcprules(1)](https://github.com/mbhangui/indimail-mta/wiki/1.tcprules),
[tcprulescheck(1)](https://github.com/mbhangui/indimail-mta/wiki/1.tcprulescheck),
[tcpserver(1)](https://github.com/mbhangui/indimail-mta/wiki/1.tcpserver),
[who@(1)](https://github.com/mbhangui/indimail-mta/wiki/1.who@),
[xqp(1)](https://github.com/mbhangui/indimail-mta/wiki/1.xqp),
[xrecipient(1)](https://github.com/mbhangui/indimail-mta/wiki/1.xrecipient),
[xsender(1)](https://github.com/mbhangui/indimail-mta/wiki/1.xsender),
[alloc(3)](https://github.com/mbhangui/indimail-mta/wiki/3.alloc),
[caldate(3)](https://github.com/mbhangui/indimail-mta/wiki/3.caldate),
[caldate_mjd(3)](https://github.com/mbhangui/indimail-mta/wiki/3.caldate_mjd),
[caltime(3)](https://github.com/mbhangui/indimail-mta/wiki/3.caltime),
[caltime_tai(3)](https://github.com/mbhangui/indimail-mta/wiki/3.caltime_tai),
[case(3)](https://github.com/mbhangui/indimail-mta/wiki/3.case),
[cdb(3)](https://github.com/mbhangui/indimail-mta/wiki/3.cdb),
[coe(3)](https://github.com/mbhangui/indimail-mta/wiki/3.coe),
[config(3)](https://github.com/mbhangui/indimail-mta/wiki/3.config),
[datetime(3)](https://github.com/mbhangui/indimail-mta/wiki/3.datetime),
[direntry(3)](https://github.com/mbhangui/indimail-mta/wiki/3.direntry),
[env(3)](https://github.com/mbhangui/indimail-mta/wiki/3.env),
error(3)
[error_str(3)](https://github.com/mbhangui/indimail-mta/wiki/3.error_str),
[error_temp(3)](https://github.com/mbhangui/indimail-mta/wiki/3.error_temp),
[fd_copy(3)](https://github.com/mbhangui/indimail-mta/wiki/3.fd_copy),
[fd_move(3)](https://github.com/mbhangui/indimail-mta/wiki/3.fd_move),
[fifo_make(3)](https://github.com/mbhangui/indimail-mta/wiki/3.fifo_make),
[getln(3)](https://github.com/mbhangui/indimail-mta/wiki/3.getln),
[getln2(3)](https://github.com/mbhangui/indimail-mta/wiki/3.getln2),
[leapsecs(3)](https://github.com/mbhangui/indimail-mta/wiki/3.leapsecs),
[mess822_date(3)](https://github.com/mbhangui/indimail-mta/wiki/3.mess822_date),
[now(3)](https://github.com/mbhangui/indimail-mta/wiki/3.now),
[sgetopt(3)](https://github.com/mbhangui/indimail-mta/wiki/3.sgetopt),
[stralloc(3)](https://github.com/mbhangui/indimail-mta/wiki/3.stralloc),
[subgetopt(3)](https://github.com/mbhangui/indimail-mta/wiki/3.subgetopt),
[tai(3)](https://github.com/mbhangui/indimail-mta/wiki/3.tai),
[tai_now(3)](https://github.com/mbhangui/indimail-mta/wiki/3.tai_now),
[tai_pack(3)](https://github.com/mbhangui/indimail-mta/wiki/3.tai_pack),
[wait(3)](https://github.com/mbhangui/indimail-mta/wiki/3.wait),
[addresses(5)](https://github.com/mbhangui/indimail-mta/wiki/5.addresses),
[dot-qmail(5)](https://github.com/mbhangui/indimail-mta/wiki/5.dot-qmail),
[envelopes(5)](https://github.com/mbhangui/indimail-mta/wiki/5.envelopes),
[maildir(5)](https://github.com/mbhangui/indimail-mta/wiki/5.maildir),
[mbox(5)](https://github.com/mbhangui/indimail-mta/wiki/5.mbox),
[qmail-control(5)](https://github.com/mbhangui/indimail-mta/wiki/5.qmail-control),
[qmail-header(5)](https://github.com/mbhangui/indimail-mta/wiki/5.qmail-header),
[qmail-log(5)](https://github.com/mbhangui/indimail-mta/wiki/5.qmail-log),
qmail-spamthrottle(5)
[qmail-users(5)](https://github.com/mbhangui/indimail-mta/wiki/5.qmail-users),
rfc-1321(5)
rfc-1893(5)
rfc-1894(5)
rfc-1985(5)
rfc-2104(5)
rfc-2821(5)
rfc-822(5)
[tcp-environ(5)](https://github.com/mbhangui/indimail-mta/wiki/5.tcp-environ),
[forgeries(7)](https://github.com/mbhangui/indimail-mta/wiki/7.forgeries),
[qmail-limits(7)](https://github.com/mbhangui/indimail-mta/wiki/7.qmail-limits),
[qmail(7)](https://github.com/mbhangui/indimail-mta/wiki/7.qmail),
[envdir(8)](https://github.com/mbhangui/indimail-mta/wiki/8.envdir),
[envuidgid(8)](https://github.com/mbhangui/indimail-mta/wiki/8.envuidgid),
[fghack(8)](https://github.com/mbhangui/indimail-mta/wiki/8.fghack),
[multilog(8)](https://github.com/mbhangui/indimail-mta/wiki/8.multilog),
[pgrphack(8)](https://github.com/mbhangui/indimail-mta/wiki/8.pgrphack),
[qmail-clean(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-clean),
[qmail-command(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-command),
[qmail-getpw(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-getpw),
[qmail-inject(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-inject),
[qmail-local(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-local),
[qmail-lspawn(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-lspawn),
[qmail-multi(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-multi),
[qmail-newmrh(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-newmrh),
[qmail-newu(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-newu),
qmail-pop3d(8)
qmail-popup(8)
[qmail-pw2u(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-pw2u),
[qmail-qmqpc(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-qmqpc),
[qmail-qmqpd(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-qmqpd),
[qmail-qmtpd(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-qmtpd),
[qmail-qread(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-qread),
qmail-qstat(8)
[qmail-queue(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-queue),
[qmail-remote(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-remote),
[qmail-rspawn(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-rspawn),
[qmail-send(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-send),
[qmail-showctl(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-showctl),
[qmail-smtpd(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-smtpd),
[qmail-start(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-start),
[qmail-tcpok(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-tcpok),
[qmail-tcpto(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-tcpto),
qmail-todo(0)
[qmail-todo(8)](https://github.com/mbhangui/indimail-mta/wiki/8.qmail-todo),
[readproctitle(8)](https://github.com/mbhangui/indimail-mta/wiki/8.readproctitle),
[setlock(8)](https://github.com/mbhangui/indimail-mta/wiki/8.setlock),
[setuidgid(8)](https://github.com/mbhangui/indimail-mta/wiki/8.setuidgid),
[softlimit(8)](https://github.com/mbhangui/indimail-mta/wiki/8.softlimit),
[splogger(8)](https://github.com/mbhangui/indimail-mta/wiki/8.splogger),
[supervise(8)](https://github.com/mbhangui/indimail-mta/wiki/8.supervise),
[svc(8)](https://github.com/mbhangui/indimail-mta/wiki/8.svc),
[svok(8)](https://github.com/mbhangui/indimail-mta/wiki/8.svok),
[svscan(8)](https://github.com/mbhangui/indimail-mta/wiki/8.svscan),
[svscanboot(8)](https://github.com/mbhangui/indimail-mta/wiki/8.svscanboot),
[svstat(8)](https://github.com/mbhangui/indimail-mta/wiki/8.svstat),
[tai64n(8)](https://github.com/mbhangui/indimail-mta/wiki/8.tai64n),
[tai64nlocal(8)](https://github.com/mbhangui/indimail-mta/wiki/8.tai64nlocal),
[tai64nunix(8)](https://github.com/mbhangui/indimail-mta/wiki/8.tai64nunix),
