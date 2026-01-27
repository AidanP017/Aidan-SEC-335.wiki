# Purpose
This entry documents various scanning techniques involving NMAP that I performed using my Kali and Windows 10 workstations. This entry is more of a technical guide rather than an assignment overview, so it is a lot more linear.
***
# NMAP
## Scanning an IP Address on a Single Port
Scanning an IP address on a single port on Kali is achieved using the command ```sudo nmap <IP> -p <Port>```.

Although the command can be run without sudo privileges, it is recommended to run it with sudo privileges since elevated privileges will be required to get the fullest out of an NMAP scan.

Ideally, this type of scan will report that the host is up as well as the state and service of the port involved.

<img width="527" height="208" alt="image" src="https://github.com/user-attachments/assets/3b395b3f-c5bb-414f-91f4-314d1616a459" />

## Scanning for Version Detection
NMAP can also attempt to get specific version information on a system by using the -sV flag.

```sudo nmap -sV <IP> -p <Port>```

This is largely an extension of the previous command, but some additional information will be provided if available.

<img width="1080" height="338" alt="image" src="https://github.com/user-attachments/assets/73a0f964-2c53-4a41-8f8c-8551727e618c" />

## The -A Flag
This is one of the more detailed scans that can be performed using NMAP. It attempts to detect the operating system, its version, perform script scanning, and trace the route associated with the IP involved.

```sudo nmap -A <IP> -p <Port>```

<img width="883" height="671" alt="image" src="https://github.com/user-attachments/assets/43033438-94dd-41c0-9440-6ad81aed084d" />

## Scanning an IP Address on Multiple Ports
NMAP scans can also be conducted on an IP using multiple ports. The command is formatted similarly to the one for single ports, but does vary in the syntax for ports used. Ports can be separated by commas or established as a range with a hyphen.

```sudo nmap <IP> -p <Ports>```

**Examples**:
With Commas: ```sudo nmap 192.168.27.1 -p 1,2,3,4```
With a Hyphen: ```sudo nmap 192.168.27.1 -p 1-4```

<img width="622" height="281" alt="image" src="https://github.com/user-attachments/assets/25cd96cc-d86a-4baf-837d-e8d2bfa9e299" />

<img width="611" height="221" alt="image" src="https://github.com/user-attachments/assets/75a90036-9903-4957-8e79-078a9585ceda" />

> Note: Scanning an IP using multiple ports can also be performed with the -sV, -A, and other flags.