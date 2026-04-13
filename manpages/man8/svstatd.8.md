# NAME

svstatd - remote supervise service status server

rsvc - connect to remote svstatd server to get status of a supervised
service

# SYNOPSYS

**svstatd**

**tcpclient** -a *wait_time* *IP* *port* **rsvc** *dir* *s* \[*cmd*
*container_id*\]

# DESCRIPTION

**svstatd** reads the standard input and expects the service directory
*dir* and service name *s*. It then execs **svstat**(8) to get the
status of the **supervise**(8) service *s* running in *dir*. The service
can also be running inside a **docker**(1) or **podman**(1) container on
the host. You can use the **tcpclient**(8) script **rsvc**(1) to query
the status of any service where **svstated** is running. Here
*wait_time* refers to **tcpclient**(8) data timeout. The script returns
0 if service is up, 1 if service is down. Any other exit value means a
system/network error.

**svstatd** can be run under **tcpserver**(1) to implement, a remote
service status for supervise services, by **rsvc** clients running on a
different host.

The following example creates this service on port 3002.

      /bin/tcpserver -hPR 0 3002 /usr/sbin/svstatd

One can use **rsvc** to get the status of any remote supervise service
on host with IP address *192.168.2.100* as shown below

      /bin/tcpclient -a 5 192.168.2.100 3002 /usr/bin/rsvc /service qmail-smtpd.25

If you have supverise running in a docker container with ID
*container_id*, then you can use the following command to check the
status of any supervise service in directory *service* like this

      # docker
      /bin/tcpclient -a 5 192.168.2.100 3002 /usr/sbin/rsvc /service
      s docker container_id

      or

      # podman
      /bin/tcpclient -a 5 192.168.2.100 3002 /usr/sbin/rsvc /service
      s podman container_id

# SEE ALSO
rsvc(1)
[tcpclient(1)](https://github.com/indimail/indimail-mta/wiki/tcpclient.1),
[tcpserver(1)](https://github.com/indimail/indimail-mta/wiki/tcpserver.1),
[supervise(8)](https://github.com/indimail/indimail-mta/wiki/supervise.8),
[svstat(8)](https://github.com/indimail/indimail-mta/wiki/svstat.8),
docker(1)
podman(1)
