# NAME

xqp - locate a message given its qp

# SYNTAX

**xqp** *qp*

# DESCRIPTION

**xqp** reads message lines and delivery lines printed by **matchup**.
It prints the lines that involve messages with long-term queue
identifier *qp*.

Long-term queue identifiers are not permanent identifiers. They are
based on process IDs; 15-bit process IDs can easily wrap around in less
than an hour on a busy system.

# SEE ALSO
[matchup(1)](https://github.com/mbhangui/indimail-mta/wiki/matchup.1)
