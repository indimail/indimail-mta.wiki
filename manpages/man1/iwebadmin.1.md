# NAME

iwebadmin - CGI program for indimail administration frontend

# SYNOPSYS

*webadmin* \[*options*\]

# DESCRIPTION

**iwebadmin** provides a web interface for managing an IndiMail system
with virtual domains. It provides admin for adding/deleting users,
Aliases, Forwards, ezmlm Mailing lists and Autoresponders. It also
features automatic International language support via the language
settings on their browser.

iwebadmin is configured to run under a web server. See README on
instructions to set this up. It uses configuration file
/etc/indimail/iwebadmin-conf to set various options as given below.

*no-fortune*  
Unset disply of fortune cookies on the main page

*no-ezmlm*  
Disable ezmlm mailing list feature

*no-ezmlm-idx*  
Disable ezmlm-idx mailing list feature

*debug*  
Sets iwebadmin in debug mode

*scram-sha-1*  
Sets password for SCRAM-SHA-1

*scram-sha-256*  
Sets password for SCRAM-SHA-256

*iter-count=xxxx*  
Sets iteration count for SCRAM passwords where xxxx is the iteration
count. Defaults to 4096.

*salt=xxxxxxxxxxxxxxxx*  
Sets a fixed 16bytes base64 encoded salt for SCRAM password generation

*mrtg-url*  
Sets the link for IndiMail MRTG Graphs. It can be a fully specified link
or a relatve path to the document root.

# FILES

/usr/share/doc/iwebadmin/AUTHORS /usr/share/doc/iwebadmin/COPYING
/usr/share/doc/iwebadmin/README-hooks.md
/usr/share/doc/iwebadmin/README.md
