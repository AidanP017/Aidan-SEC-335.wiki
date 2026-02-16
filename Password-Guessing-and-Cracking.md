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
Using the Hydra tool, I cracked the HTTP passwords for each bio to bypass authentication on protected directories on the web server. This involved using the list generated from ```rsmangler``` and running it with the ```hydra``` command against the directory on the web server that prompts for administrative credentials.

```hydra -l <user> -P mangled_list.txt <IP> http-get /admin/```

The above command uses ```hydra``` to guess the correct password for the individual user (marked with the ```-l``` flag) by reviewing every password in the text file (marked with the ```-P``` flag). The ```http-get /admin/``` portion indicates the syntax to obtain HTTP credentials to access the **/admin/** directory on the web server in relation to the specified user.

Ideally, it should be possible to enter the discovered HTTP credentials into the prompt for administrative access and accessing the **/admin/** page on the web server.
***
# Brute Force of System Accounts
The target server also had SSH login accounts for the same staff members but with usernames in the form of **firstname.lastname**.

Using the ```hydra``` command, I used the mangled wordlist as well as additional ones with different words to obtain the SSH credentials for each named user on the bio.

```hydra -l firstname.lastname -P mangled_list.txt <IP> -t 4 ssh```

This command uses ```hydra``` to guess the correct password for the individual user by reviewing each password in the text file, but this time with the intent of obtaining SSH credentials associated with the IP. The ```-t 4``` portion indicates that no more than 4 tasks will be performed per server to reduce exhaustion.

The ideal result of this command will reveal SSH credentials associated with each user that could be used to initiate an SSH connection with the IP if desired.