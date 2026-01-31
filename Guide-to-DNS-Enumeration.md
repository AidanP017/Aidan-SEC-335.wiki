# Purpose
This entry provides a guide for Domain Name System (DNS) enumeration techniques performed using Linux Bash. This may not be conclusive and may be added to over time.
***
# Techniques
## Scanning an IP Address While Targeting the DNS Port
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
## Performing a DNS Reverse Lookup
Using Bash, you can also perform a DNS reverse lookup on a specific DNS server.

Using the ```nslookup``` command, a reverse lookup can be performed by using a DNS server (say 192.168.5.19) to look up a host (say 192.168.5.18).

Example: ```nslookup 192.168.5.18 192.168.5.19```

Ideally, this command will return the host's IP in a reversed fashion (so 192.168.5.18 becomes 18.5.168.192) and the name of the DNS name server similar to this output:

```
18.5.168.192.in-addr.arpa  name = bios.shire.org.
```
***
## Using NMAP
Network Mapper (NMAP) can also be utilized to find DNS servers. For example, you can run a command like ```sudo nmap -Pn 192.168.5.0/24 -p 53 --open``` to scan a single TCP port across a network and only report ports that are open.

You can also use NMAP to perform a reverse lookup. Using a command like ```sudo nmap -sL --dns-servers 192.168.5.19 192.168.5.0/24```, you can list targets while specifying a DNS server. Ideally, this command will output results similar to the ```nslookup``` command above.
***
## 