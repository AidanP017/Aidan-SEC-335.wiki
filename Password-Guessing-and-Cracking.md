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
Using the rsmangler tool, I took my wordlists and mangled them by adding various characters and flags. The goal was to mangle my wordlists to produce an HTTP password associated with the first name for each bio.

```rsmangler --min 9 --max 12 --file filename.txt --output filename2.txt```

The above command uses ```rsmangler``` to mangle the wordlist in **filename.txt** to **filename2.txt** with a minimum of 9 characters and a maximum of 12 characters.
***
# The dirb Command
The ```dirb``` command was also useful for obtaining more information on the website such as hidden directories. For example, you can test ```dirb http://<IP>/ -r``` to perform a non-recursive scan on a URL and look for said hidden directories if able to be displayed.
***
# Cracking the HTTP Password

Hydra and Medusa
