# Purpose
In this activity, the goal was to use our Kali VMs to perform password guessing and cracking techniques for an IP address hosting a web server with listings of bios.
***
# Referencing nslookup and NMAP
Referencing nslookup and [NMAP](https://github.com/AidanP017/Aidan-SEC-335/wiki/Guide-to-NMAP-Port-Scanning), I determined the hostname of the IP and any listening TCP services that include service versions.

# Utilizing cewl
Many password-guessing tools use wordlists and dictionaries to test combinations of usernames and passwords. The Custom Wordlist Generator (cewl) is a Kali tool that crawls websites and creates a custom wordlist, which was used for the bios pages that I was examining.

```
sudo apt install cewl
cewl -d 0 -w filename.txt <URL>
```

The second command shown above uses ```cewl``` with the ```-d``` and ```-w``` flags to set the link depth to 0, only crawl the single URL, and write the wordlist to a text file.

# Using rsmangler
Using the rsmangler tool, 