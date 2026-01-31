# Purpose
This entry reflects on the various Domain Name System (DNS) enumeration techniques that I performed using my Kali workstation during Week 3.
***
# Reflection
DNS enumeration is a very beneficial tool for penetration testers looking to obtain information about hostnames, IP addresses, namespaces, and naming conventions. With the appropriate resolution, penetration testers can focus their attack efforts for various means.

DNS enumeration techniques vary and can be used to scan against an IP while targeting a TCP port associated with DNS or perform a reverse lookup for a DNS server. With Network Mapper (NMAP), you can also exercise similar techniques and format results to be listed in a certain way or sent to files for reference.

The DNS enumeration activity for this week involved performing such techniques on Kali workstations. Overall, performing DNS enumeration was clear and a helpful tool for obtaining different types of system information. I found the many ways that you can format results using commands like ```awk``` and ```grep``` to be extremely useful. Using this [guide](https://github.com/AidanP017/Aidan-SEC-335/wiki/Guide-to-DNS-Enumeration) will also be a great resource for performing these techniques.