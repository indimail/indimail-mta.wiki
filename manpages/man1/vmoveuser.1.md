# NAME

vmoveuser - move homedir of a virtual user to a new path

# SYNOPSYS

**vmoveuser** *email_addr* *new_homedir*

# DESCRIPTION

**vmoveuser** changes the current homedir path to *new_homedir*, moving
all existing files to the new path. **vmoveuser** has setuid bit to root
and can be run by the root or indimail user.

# POST HANDLE

If the environment variable POST_HANDLE is set, **vmoveuser** executes
the program defined by the POST_HANDLE environment variable, passing
*email_addr*, *old_homedir* and *new_homedir* as parameters. If
POST_HANDLE is not defined, the program/script
/usr/libexec/indimail/vmoveuser will be executed with *email_addr*,
*old_homedir* and *new_homedir* as parameters.

# OPTIONS

*email_addr*  
Fully qualified email address (username + virtual domain component).

*new_homedir*  
Path to which the homedir of the user needs to be assigned to

# RETURN VALUES

0 for success, 1 for any failure.

# SEE ALSO
[vrenameuser(1)](https://github.com/mbhangui/indimail-mta/wiki/vrenameuser.1)
