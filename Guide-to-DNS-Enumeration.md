# Purpose
This entry provides a guide for Domain Name System (DNS) enumeration techniques performed using Linux Bash. This may not be conclusive and may be added to over time.
***
# Scanning an IP Address While Targeting the DNS Port
Using a Bash script and proper command syntax, it is possible to scan an IP address while targeting a port such as the Transmission Control Protocol (TCP) port associated with DNS. Below is an example of a script that can be used.

```
#!/bin/bash

prefix="$1"
port="$2"

echo "ip, port"
for host in $(seq 1 254);
do
        IP="${prefix}.${host}"
        timeout .1 bash -c "echo >/dev/tcp/$IP/$port" 2>/dev/null && echo "${IP}, ${port}"
done
```

By running the script in a command, followed by specifying a network prefix and port, you can scan the network for DNS information.

Example: ```sudo bash dns-scanner.bash 192.168.5 53```

If you followed the script outline above, it would return the IP address and port associated with DNS similar to this output:

```
ip, port
192.168.5.19, 53
```
***
