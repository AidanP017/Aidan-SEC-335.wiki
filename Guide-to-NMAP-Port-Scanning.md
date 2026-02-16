# Purpose
This entry provides a guide for port scanning techniques performed using NMAP. This is not conclusive and will be added to over time.
***
# Techniques
## Scanning an IP Address on a Single Port
Scanning an IP address on a single port on Kali is achieved using the command ```sudo nmap <IP> -p <Port>```.

Although the command can be run without sudo privileges, it is recommended to run it with sudo privileges since elevated privileges will be required to get the fullest out of an NMAP scan.

Ideally, this type of scan will report that the host is up as well as the state and service of the port involved.

<img width="587" height="227" alt="image" src="https://github.com/user-attachments/assets/304a952a-8088-404e-acbc-2fd5863e4609" />

## Scanning for Version Detection
NMAP can also attempt to get specific version information on a system by using the -sV flag.

```sudo nmap -sV <IP> -p <Port>```

This is largely an extension of the previous command, but some additional information will be provided if available.

<img width="1208" height="372" alt="image" src="https://github.com/user-attachments/assets/f4fe5d45-1d57-40e3-8a9c-7975e61af491" />

## The -A Flag
This is one of the more detailed scans that can be performed using NMAP. It attempts to detect the operating system, its version, perform script scanning, and trace the route associated with the IP involved.

```sudo nmap -A <IP> -p <Port>```

<img width="991" height="751" alt="image" src="https://github.com/user-attachments/assets/9ec0d659-75a7-4568-b4c0-6cf1248adc4a" />

## Scanning an IP Address on Multiple Ports
NMAP scans can also be conducted on an IP using multiple ports. The command is formatted similarly to the one for single ports, but does vary in the syntax for ports used. Ports can be separated by commas or established as a range with a hyphen.

Command: ```sudo nmap <IP> -p <Ports>```

Example With Commas: ```sudo nmap 192.168.27.1 -p 1,2,3,4```

Example With a Hyphen: ```sudo nmap 192.168.27.1 -p 1-4```

<img width="622" height="281" alt="image" src="https://github.com/user-attachments/assets/25cd96cc-d86a-4baf-837d-e8d2bfa9e299" />

<img width="611" height="221" alt="image" src="https://github.com/user-attachments/assets/75a90036-9903-4957-8e79-078a9585ceda" />

> Note: Scanning an IP using multiple ports can also be performed with the -sV, -A, and other flags.

## Scanning Using Top Ports
NMAP scans can be conducted for an interval of top ports, which is especially useful for uncovering service versions.

You can use the same ```sudo nmap -sV <IP>``` but include the ```--top-ports``` portion and specify an integer of the top ports to scan with.

**Example:** ```sudo nmap -sV --top-ports 100 192.168.27.1```