# NAME

tai64nunix - Convert external TAI64N timestamps to fractional seconds
since epoch.

# SYNOPSIS

**tai64nunix**

# DESCRIPTION

**tai64nunix** reads lines from stdin. Expects the input stream to be a
sequence of lines beginning with @, a timestamp in external TAI64N
format, and a space. Replaces the @ and the timestamp with fractional
seconds since epoch (1970-01-01 00:00:00 UTC). The input time format is
the format written by **tai64n** and **multilog.** The output time
format is expected by qmailanalog.


    % echo @400000003d6387281f8fa4ac delivery 4: success: did_1+0+0/ | tai64nunix

    1029932830.529507500 delivery 4: success: did_1+0+0/

    %

# EXIT CODES

**tai64nunix** exits 0 when it sees end of input. It exits 111 without
an error message if it has trouble reading stdin or writing stdout.

# SEE ALSO
[supervise(8)](https://github.com/mbhangui/indimail-mta/wiki/8.supervise),
[svc(8)](https://github.com/mbhangui/indimail-mta/wiki/8.svc),
[svok(8)](https://github.com/mbhangui/indimail-mta/wiki/8.svok),
[svstat(8)](https://github.com/mbhangui/indimail-mta/wiki/8.svstat),
[svscanboot(8)](https://github.com/mbhangui/indimail-mta/wiki/8.svscanboot),
[svscan(8)](https://github.com/mbhangui/indimail-mta/wiki/8.svscan),
[readproctitle(8)](https://github.com/mbhangui/indimail-mta/wiki/8.readproctitle),
[fghack(8)](https://github.com/mbhangui/indimail-mta/wiki/8.fghack),
[pgrphack(8)](https://github.com/mbhangui/indimail-mta/wiki/8.pgrphack),
[multilog(8)](https://github.com/mbhangui/indimail-mta/wiki/8.multilog),
[tai64n(8)](https://github.com/mbhangui/indimail-mta/wiki/8.tai64n),
[tai64nlocal(8)](https://github.com/mbhangui/indimail-mta/wiki/8.tai64nlocal),
[setuidgid(8)](https://github.com/mbhangui/indimail-mta/wiki/8.setuidgid),
[envuidgid(8)](https://github.com/mbhangui/indimail-mta/wiki/8.envuidgid),
[envdir(8)](https://github.com/mbhangui/indimail-mta/wiki/8.envdir),
[softlimit(8)](https://github.com/mbhangui/indimail-mta/wiki/8.softlimit),
[setlock(8)](https://github.com/mbhangui/indimail-mta/wiki/8.setlock),
[matchup(1)](https://github.com/mbhangui/indimail-mta/wiki/1.matchup),
