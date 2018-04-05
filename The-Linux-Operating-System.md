**Linux Processes**

`ps`

Lists all processes currently running on a system

-u List the processes for specific user

-e List all processes running on the system

-H List all processes with indented output showing the hierarchy

-f Full format listing, including command arguments

`top`

Show statistics on the processor, RAM, and running processes

**Networking in Linux**

`ifconfig `
`ip addr show`

View your IP address configuration settings

127.0.0.1 Local loopback address

`ip route show`
`route`
`netstat -r`

View your default route (gateway) settings

`host`

Test DNS host name resolution, e.g.: host google.com

`ping`

Test network connectivity. e.g.: ping -c 3 linuxacademy.com

`/etc/hosts`

Local name resolution file for the local host and for small networks.

`/etc/resolv.conf` File that contains the IP address(es) of DNS servers the system should contact