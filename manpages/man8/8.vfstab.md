# NAME

vfstab - Filesystem balancing Utility

# SYNOPSYS

**vfstab** **-d** \| **-i** \| **-l** \| **-u** \| **-o** \| **-n**
*user_quota* **-q** *size_quota* **-m** *mdaHost* *Filesystem*

**vfstab** **-s** \[**-m** *mdaHost*\]

**vfstab** **-b**

# DESCRIPTION

**vfstab** is a utility for maintaining the FSTAB table. The FSTAB table
maintains the filesystems which can be used for serving the user
mailboxes. Normally when creating an user account (**vadduser**), the
environment variable BASE_PATH is used. This however is not optimal when
having multiple filesystems. In such case, the administrator can use the
-b option in **vadduser** to distribute the users across multiple
filesystems, taking into account the load of the different filesystems.
The load factor is computed by running vfstab with -b option
periodically through cron(1).

# OPTIONS

**-v**  
Sets verbose option

**-d **  
Delete local/remote file system

**-i**  
Insert local/remote file system

**-u**  
Update local/remote file system

**-o**  
Make local/remote file system offline/online

**-l**  
Add local file system. If -n and -q options are not given, the values
user_quota and size_quota are automatically calculated from the free
disk space available and by assuming an average size of the mailbox to
be the value of the environment variable AVG_USER_QUOTA

**-n**  
Max number of users to be added on this file system.

**-q**  
Max size of file system

**-m**  
Mailstore. The hostid of mailstore on which the user's mailbox lie.

**-s**  
Show filesystems configured in FSTAB table. If -m option is given,
displays the file system only for the specified Mail Delivery Host.

**-b**  
Balance filesystems by computing load.

*Filesystem*  
Name of a valid file system.

# RETURN VALUE

Returns 0 for success, 1 for any failure.
