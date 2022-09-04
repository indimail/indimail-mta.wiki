# NAME

vrenameuser - change email address of a virtual user to a new email
address

# SYNOPSYS

**vrenameuser** \[*options*\] *old_email_address* *new_email_address*

# DESCRIPTION

**vrenameuser** changes the email address of an existing virtual domain
user to a new email address. This can be used to either change the
username or to move the user to a new virtual domain lying on the same
host. vrenameuser changes only the pw_name and pw_domain component, and
doesn't change attributes like pw_gecos, pw_dir, etc. But can be used in
conjunction with vmoveuser, vmoduser it can be used to change the
homedir, gecos also. **vrenameuser** has setuid bit to root and can be
run by the root or indimail user.

# POST HANDLE

If the environment variable POST_HANDLE is set, **vrenameuser** executes
the program defined by the POST_HANDLE environment variable, passing
*old_email_address* and *new_email_address* as parameters. If
POST_HANDLE is not defined, the program/script
/usr/libexec/indimail/vrenameuser will be executed with
*old_email_address* and *new_email_address* as parameters.

# OPTIONS

**-V**  
Print Version Numbers

**-v**  
Set verbose mode

*old_email_address*  
Current email address of the user.

*new_email_address*  
Desired new email address for the user.

# RETURN VALUE

0 if successful, 1 in case of any failure.

# SEE ALSO
[vmoveuser(1)](https://github.com/mbhangui/indimail-mta/wiki/vmoveuser.1)
