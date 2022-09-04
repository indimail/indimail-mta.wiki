# NAME

vdominfo - Display domain information for virtual domains

# SYNOPSYS

**vdominfo** \[ *domain_name* \]

# DESCRIPTION

**vdominfo** displays domain information for all domains (or for a
particular domain given on the command line). The information is given
as below

**Domain**  
The domain name (the real domain in case of an alias domain).

**uid**  
uid of the virtualdomain

**gid**  
gid of the virtualdomain

**Host ID**  
Hostid for the host where the domain is created.

**IP Addr**  
IP Address of the host.

**Domain Dir**  
Domain directory for the domain.

**Base Dir**  
User's base home directory for the domain.

**Users**  
No of users in this domain. (Not displayed for an alias domain)

**vlimits**  
If vlimits is enabled or disabled

**AliasDomains**  
List of alias domains for this domain.

# OPTIONS

**-a**  
Display all fields

**-n**  
Display domain name

**-u**  
Display uid fields.

**-g**  
Display gid fields

**-d**  
Display domain directory

**-b**  
Display user's base home directory

**-t**  
Display user count

**-l**  
Display alias domains.

**-p**  
Display SMTP ports

*domain_name*  
The name of the virtual domain.

# RETURN VALUE

0 for success, 1 for any failure.

# SEE ALSO
[printdir(1)](https://github.com/mbhangui/indimail-mta/wiki/1.printdir),
[vadddomain(1)](https://github.com/mbhangui/indimail-mta/wiki/1.vadddomain),
[vaddaliasdomain(1)](https://github.com/mbhangui/indimail-mta/wiki/1.vaddaliasdomain),
[vmoddomain(1)](https://github.com/mbhangui/indimail-mta/wiki/1.vmoddomain),
[vdeldomain(1)](https://github.com/mbhangui/indimail-mta/wiki/1.vdeldomain),
[vlimit(1)](https://github.com/mbhangui/indimail-mta/wiki/1.vlimit),
[dbinfo(8)](https://github.com/mbhangui/indimail-mta/wiki/8.dbinfo),
