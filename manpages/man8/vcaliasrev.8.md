# NAME

vcalias - convert .qmail to IndiMail *valias* database

vcaliasrev - convert IndiMail *valias* database to .qmail

# SYNOPSYS

**vcalias** *virtual_domain*

**vcaliasrev** *virtual_domain*

# DESCRIPTION

**vcalias** converts .qmail files to IndiMail's optimized valias
entries. These entries are maintained in the table **valias**. The
IndiMail's MDA **vdelivermail(8)** is capable of working with both
.qmail files as well as valias. Hence, .qmail and valias can coexist.
However care should be taken by the user not have duplicate entries
(i.e. Entries maintained as .qmail file as well as valias.

**vcaliasrev** does the reverse of vcalias. It converts from IndiMail's
valias entries to .qmail files. **vcaliasrev** is a shell script which
uses MySQL client to query the valias table and build the .qmail files.

# OPTIONS

*virtual_domain*  
Name of a virtual domain for which the .qmail files need to be converted
to valias.

# RETURN VALUES

0 for success, 1 for any failure.

# SEE ALSO
[valias(1)](https://github.com/mbhangui/indimail-mta/wiki/1.valias),
[vgroup(1)](https://github.com/mbhangui/indimail-mta/wiki/1.vgroup),
[vadduser(1)](https://github.com/mbhangui/indimail-mta/wiki/1.vadduser),
[vdelivermail(8)](https://github.com/mbhangui/indimail-mta/wiki/8.vdelivermail),
[vrenamedomain(1)](https://github.com/mbhangui/indimail-mta/wiki/1.vrenamedomain),
[vreorg(8)](https://github.com/mbhangui/indimail-mta/wiki/8.vreorg)
