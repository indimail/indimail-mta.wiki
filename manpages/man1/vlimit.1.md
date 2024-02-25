# NAME

vlimit - Set / Modify Domain wide Limits

# SYNOPSYS

**vlimit** \[ *options* \] *domain*

# OPTIONS

**-v**  
display the indimail version number

**-S**  
show current settings

**-D**  
delete limits for this domain, i.e. switch to default limits)

**-Q** *quota*  
set domain quota limit. You can use the suffix k/K, m/M, g/G to specify
the quota in Kb, Mb, or Gb.

**-M** *count*  
set domain max msg count limit

**-q** *quota*  
set default user quota limit. You can use the suffix k/K, m/M, g/G to
specify the quota in Kb, Mb, or Gb. Specify **NOQUOTA** if you want to
have unlimited quota.

**-m** *count*  
set default user max msg count limit

**-P** *count*  
set max amount of pop accounts limit

**-A** *count*  
set max amount of aliases limit

**-F** *count*  
set max amount of forwards limit

**-R** *count*  
set max amount of autoresponders

**-L** *count*  
set max amount of mailing lists

the following options are bit flags in the gid int field

**-g** *gid_flags* set flags, see below

gid_flags: u set no dialup flag d set no password changing flag p set no
pop access flag s set no smtp access flag w set no web mail access flag
i set no imap access flag r set no external relay flag x clear all flags

the following options are bit flags for non postmaster admins

**-p** *perm_flags*  
set pop account flags

**-a** *perm_flags*  
set alias flags

**-f** *perm_flags*  
set forward flags

**-r** *perm_flags*  
set autoresponder flags

**-l** *perm_flags*  
set mailing list flags

**-u** *perm_flags*  
set mailing list users flags

**-o** *perm_flags*  
set mailing list moderators flags

**-x** *perm_flags*  
set domain quota flags

**-z** *perm_flags*  
set default quota flags

perm_flags: a set deny all flag c set deny create flag m set deny modify
flag d set deny delete flag

# RETURN VALUE

0 if all steps were successful. 1 if any error occurred

# NOTES

domain limits is work in progress and not fully implemented. For
**vlimit** to work, domain limits need to be enabled for a domain using
**vmoddomain(1)**.

# SEE ALSO
[vmoddomain(1)](https://github.com/indimail/indimail-mta/wiki/vmoddomain.1),
[vmoduser(1)](https://github.com/indimail/indimail-mta/wiki/vmoduser.1),
