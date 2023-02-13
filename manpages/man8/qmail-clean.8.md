# NAME

qmail-clean - clean up the queue directory

# SYNOPSIS

**qmail-clean**

# DESCRIPTION

**qmail-clean** reads a cleanup command from descriptor 0, performs the
cleanup, prints the results to descriptor 1, and repeats.
**qmail-clean** uses the enivronment **CONFSPLIT** as the run time
directory split value. If not set it uses the value 151. A value larger
than 151 for **CONFSPLIT** is silently ignored.

**qmail-clean** can process a queue created with *todo* and *intd* with
subdirectory split by setting the **BIGTODO** environment variable.

**qmail-clean** runs as *qmailq* user, *qmail* group and with
supplementary groups defined for *qmailq* user if the environment
variable **USE_SETGROUPS** is set for **qmail-start**(8).

# SEE ALSO
[qmail-send(8)](https://github.com/mbhangui/indimail-mta/wiki/qmail-send.8),
[todo-proc(8)](https://github.com/mbhangui/indimail-mta/wiki/todo-proc.8),
