# NAME

printdir - display directory structure layout for a virtual domain

# SYNOPSYS

**printdir** *domain_name*

# DESCRIPTION

**printdir** displays the Directory Structure Layout's hashed component.
The hashed component is used by **vadduser** to construct the home
directory. Hashing enables faster directory lookups. The information for
the directory structure is maintained in the **dir_control** MySQL
tables. **printdir** has setuid bit to root and runs as indimail user.

# OPTIONS

*domain_name*  
The name of the virtual domain.

# RETURN VALUE

0 for success, 1 for any failure.

# SEE ALSO
[vdominfo(1)](https://github.com/mbhangui/indimail-mta/wiki/1.vdominfo),
[vadddomain(1)](https://github.com/mbhangui/indimail-mta/wiki/1.vadddomain),
[vadduser(1)](https://github.com/mbhangui/indimail-mta/wiki/1.vadduser),
[vdeluser(1)](https://github.com/mbhangui/indimail-mta/wiki/1.vdeluser),
[vmoveuser(1)](https://github.com/mbhangui/indimail-mta/wiki/1.vmoveuser),
[vrenameuser(1)](https://github.com/mbhangui/indimail-mta/wiki/1.vrenameuser),
[vreorg(8)](https://github.com/mbhangui/indimail-mta/wiki/8.vreorg),
[vuserinfo(1)](https://github.com/mbhangui/indimail-mta/wiki/1.vuserinfo),
