# Purpose
For this activity, the goal was to enumerate hosts in the target network of 10.0.5.0/24 using various techniques including Ping, Fping, NMAP, Bash, and Wireshark.
***
# Ping
Ping is a universally common command used to communicate with another host. To enumerate a host with this command, I started a Wireshark capture followed by running ```ping 10.0.5.21``` in a terminal. By filtering for ICMP traffic in Wireshark, I was able to find the request and response for the ping that I initiated.

<img width="970" height="442" alt="image" src="https://github.com/user-attachments/assets/aadb9b9d-9b28-4277-b766-d05eff833e7f" />

In addition, I created a Bash script to ping IPs in the range of 10.0.5.2-50 and output the active ones to a file called **sweep.txt**.

<img width="837" height="491" alt="image" src="https://github.com/user-attachments/assets/849e8a5d-0346-49c7-8b3c-2193a4c39ac6" />

***
# Fping
Fping is a more high-performance option for pinging devices that can send requests to multiple hosts simultaneously. To enumerate multiple hosts, I created a Bash script similar to the first one but instead to function with the ```fping``` command. Although the output did not vary, the script involved different parameters to match---namely defining a base IP excluding the last 8 bits and filtering the range to output only what is desired of the active IPs to the **sweep2.txt** file.

<img width="454" height="480" alt="image" src="https://github.com/user-attachments/assets/bd9b9b4d-c437-42e1-9bbc-191eeabb7632" />

***
# NMAP
NMAP is perhaps the most widely used tool for scanning hosts. Here, it was used in conjunction with Wireshark to scan 10.0.5.21 and report that it is up.

<img width="973" height="442" alt="image" src="https://github.com/user-attachments/assets/9ec8245c-8d99-4d7b-9a5f-0fcf90ed2915" />

The results of the Wireshark scan showed no destination port could be determined since ICMP does not use source and destination ports but rather “Type” and “Code” fields for identification. On the other hand, it uses the ICMP protocol similar to the Ping and Fping tests to communicate with the hosts.

To wrap up, I created a Bash script to conduct an NMAP scan of 10.0.5.2-50 with the ```-sn``` flag and output the list of IP addresses to a file called **sweep3.txt**. This script ended up looking similar to my Fping script, however I defined my parameter for my range of IPs differently as well as how I filtered the output. Still, the end results were the same with the addition of 10.0.5.31.

<img width="598" height="501" alt="image" src="https://github.com/user-attachments/assets/60cba332-c84e-479e-974e-d69dbec5d8da" />

***
# Troubleshooting
Although I did not encounter any major issues, I did run into some confusions with how to format my NMAP commands. I did not recall that there was a distinction between the ```sn``` and ```sN``` flags, so that was important to tell apart. At the same time, the ```-oN``` flag at the end of my command to scan the host was meaningless without an argument, so referencing the ```nmap -h``` information was helpful for formatting my commands correctly. I also appreciated the note about running any NMAP scan with sudo privileges so that was it gets the most out of the scan, especially when elevated privileges are needed.