# NAME

vpriv - Set privilege for admin user to run IndiMail commands

# SYNOPSYS

**vpriv** \[*options*\] *user* *CommandLineSwitches*

# DESCRIPTION

**vpriv** sets privileges for users to run IndiMail programs with a set
of command line options. The users can be created with the
**mgmtpass(8)** program. This allows access control on programs run by
**adminclient(8)**. **vpriv** can be run by the root or indimai user
user, or if the user has the indimail gid as a supplementary group.

# OPTIONS

**-s**  
Shows all allowed programs and command line switches enabled for the
user 'user'.

**-d** *program*  
Removes all access to program 'program' for user 'user'

**-i** *program*  
Adds the program 'program' in the access control list for the given
user. Further access is given by the CommandLineSwitches argument.

**-m** *program*  
Modifies the command line switches for the program 'program'

**-D**  
Removes all access to all programs for the user 'user'

**-a**  
Adds all IndiMail programs to the access control list of the user 'user'
with all possible command line arguments.

Access control list applies only to programs run through the
**adminclient(8)** program. The access control list is checked by the
indisrvr program after successful authentication.

# RETURN VALUE

0 for success and 1 for failure in which case all diagnostics are
printed on stdout.

# SEE ALSO
[adminclient(8)](https://github.com/indimail/indimail-mta/wiki/adminclient.8),
[indisrvr(8)](https://github.com/indimail/indimail-mta/wiki/indisrvr.8),
[mgmtpass(8)](https://github.com/indimail/indimail-mta/wiki/mgmtpass.8),
