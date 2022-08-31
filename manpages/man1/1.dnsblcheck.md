# NAME

dnsblcheck - check ip address in DNS blacklist database

# SYNOPSIS

**dnsblcheck** -d *server* *IP*

# DESCRIPTION

**dnsblcheck** checks existence of *IP* in the database of DNS blacklist
server *server*.

# OPTIONS

**-d** *server*  
Hostname or IP address of DNS blacklist server

# RETURN VALUES

**dnsblacklist** returns 0 if IP is not blacklisted, 1 if blacklisted.
It returns 100 for wrong usage and 111 for temporary system failures.
