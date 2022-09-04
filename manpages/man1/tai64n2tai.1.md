# NAME

tai64n2tai - convert TAI64N timestamps to TAI

# SYNOPSIS

**tai64n2tai**

# DESCRIPTION

**tai64n2tai** reads lines from standard input. If a line does not begin
with a TAI64N label, **tai64n2tai** writes it out without change.
Otherwise, **tai64n2tai** converts the timestamp to TAI format, and
writes out the converted timestamp followed by the rest of the original
line. The older TAI format is used by some older programs such as
qmail-analog.

# SEE ALSO
multilog
tai64n
tai64nunix
tai64nlocal
tai2tai64n
