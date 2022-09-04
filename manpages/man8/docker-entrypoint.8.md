# NAME

docker-entrypoint - entry point for docker/podman images

# SYNOPSYS

**docker-entrypoint** \[ *options* \]

# DESCRIPTION

**docker-entrypoint** is an entry point script for docker / podmain
indimail/indimail-mta images. It gets automatically invoked when you
start a docker/podman image. Depending on the image (indimail-mta,
indimail or indimail image with Roundcube Mail, it is passed a specific
option on the command line. It is not meant to be executed by the user

# OPTIONS

**indimail**  
Start svscan in /service directory and create a link /etc/mnttab to
/proc/mounts

**webmail**  
Start svscan in /service directory and create a link /etc/mnttab to
/proc/mounts. ALso starts the httpd and php-fpm service

# SEE ALSO
docker(1)
podman(1)
[svscan(8)](https://github.com/mbhangui/indimail-mta/wiki/svscan.8),
[svstat(8)](https://github.com/mbhangui/indimail-mta/wiki/svstat.8),
[svc(8)](https://github.com/mbhangui/indimail-mta/wiki/svc.8),
[supervise(8)](https://github.com/mbhangui/indimail-mta/wiki/supervise.8),
