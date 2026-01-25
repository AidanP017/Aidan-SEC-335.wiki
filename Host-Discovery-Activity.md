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
A