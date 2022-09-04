# NAME

qmail-local - deliver or forward a mail message

# SYNOPSIS

**qmail-local** \[ **-nN** \] *user* *homedir* *local* *dash* *ext*
*domain* *sender* *defaultdelivery* *qqeh*

# DESCRIPTION

**qmail-local** reads a mail message and delivers it to *user* by the
procedure described in **dot-qmail(5)**.

The message's envelope recipient is *local@domain*. **qmail-local**
records *local@domain* in a new **Delivered-To** header field. If
exactly the same **Delivered-To: *local@domain*** already appears in the
header, **qmail-local** bounces the message, to prevent mail forwarding
loops. If *maxdeliveredto* is a value greater than the number of exact
*local@domain* matches then delivery progresses. If *maxdeliveredto* is
-1 then this stage goes unchecked.

The message's envelope sender is *sender*. **qmail-local** records
*sender* in a new **Return-Path** header field.

*homedir* is the user's home directory. It must be an absolute directory
name.

*dash* and *ext* identify the **.qmail*dashext*** file used by
**qmail-local**; see **dot-qmail(5)**. Normally *dash* is either empty
or a lone hyphen. If it is empty, **qmail-local** treats a nonexistent
**.qmail*ext*** the same way as an empty **.qmail*ext***: namely,
following the delivery instructions in *defaultdelivery*.

*qqeh* prepends the contents of *qqeh* to the message on standard input.

The standard input for **qmail-local** must be a seekable file, so that
**qmail-local** can read it more than once.

# OPTIONS

**-n**  
Instead of reading and delivering the message, print a description of
the delivery instructions.

**-N**  
(Default.) Read and deliver the message. **qmail-local** uses few
environment variables. These environment variables can be recipient
specific by using envrules. See **spawn-filter(8)** for more details.

When forwarding, due to instructions in a dot-qmail file,
**qmail-local** rewrites the sender using Sender Rewriting Scheme if
*SRS*** has been configured. see** **qmail-srs(5)** for information on
how to do this

If the environment variable USE_FSYNC or USE_FDATASYNC is set,
then**qmail-local** writes all data to disk ("flushes") all modified
in-core data of (i.e., modified buffer cache pages for) the new message
to the disk device (or other permanent storage device) so that all
changed information can be retrieved even if the system crashes or is
rebooted. This includes writing through or flushing a disk cache if
present. The call blocks until the device reports that the transfer has
completed. The system calls fsync(2) or fdatasync(2) are used to flush
data to disk. Though fdatasync(2) is faster than fsync(2), both these
calls impose a penalty on performance.

If the environment variable USE_SYNCDIR is enabled, **qmail-local**
forces BSD style directory syncing.

The environment variable USE_FSYNC, USE_FDATASYNC, USE_SYNCDIR is
controlled by qmail-send/qmail-todo

# CONTROL FILES

**qmail-local** by default looks at /etc/indimail/control for all
control files. This path can be changed by defining the CONTROLDIR
environment variable.

*localdomains*  
List of domains considered as local. If the user's home directory has a
file **.localdomains** or if the environment variable **LOCALDOMAINS**,
is defined **qmail-local** will deliver the mail only if it comes from
any of the domain listed in **localdomains**. This restricts users to
receive local mails only.

# EXIT CODES

0 if the delivery is completely successful, 5 if out of disk quota;
nonzero if any delivery instruction failed. Exit code 111 indicates
temporary failure.

# SEE ALSO
[dot-qmail(5)](https://github.com/mbhangui/indimail-mta/wiki/dot-qmail.5),
[qmail-srs(5)](https://github.com/mbhangui/indimail-mta/wiki/qmail-srs.5),
[envelopes(5)](https://github.com/mbhangui/indimail-mta/wiki/envelopes.5),
[qmail-command(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-command.8),
[qmail-queue(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-queue.8),
[qmail-send(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-send.8),
[spawn-filter(8)](https://github.com/mbhangui/indimail-mta/wiki/spawn-filter.8),
[qmail-lspawn(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-lspawn.8),
fsync(2)
