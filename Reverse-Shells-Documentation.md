# Purpose
This entry details reverse shells and related techniques while reflecting on their usage.
***
# Reverse Shells
Reverse shells enable attackers to access a remote system by initiating a shell session from the target system. By taking advantage of the target system's vulnerabilities, attackers can use a command-line interface (CLI) to execute commands and operate in the realm of unauthorized access.

## Using a Bash Reverse Shell
By using a Rocky Linux VM in conjunction with a Kali Linux VM, I could create a Netcat (nc) connection on the latter VM to listen on TCP port 4449 and use the former VM to establish a native bash reverse shell to connect back to the listening VM. This would allow for interacting with the Rocky Linux VM over the Kali listening session.

Establishing this connection generally requires the IP of the listening VM, using the ```nc``` command to begin the connection, and running a bash command to start an interactive shell and connect its input and output to a TCP connection on the IP and port.

## Leveraging an Uploaded Web Shell
A remote web shell can also be uploaded and leveraged to connect back to a listener. For example, I could create a script like **reverse_shell.php** with a command to start an interactive shell upon access---whether in a web browser or a command prompt. This could be uploaded through a component like an FTP server with anonymous access to an IP that can be accessed.

```
sudo vi reverse_shell.php
sudo chmod 777 reverse_shell.php
ftp <IP>
bin
put reverse_shell.php
exit
```

With the listening connection established, it could be possible to access the script on the IP from a web browser or by utilizing the ```curl``` command directed to the URL.

## Using a PowerShell Reverse Shell
Windows PowerShell can also be used to establish a reverse shell connection, however this will likely require disabling Windows Defender and antivirus protection on the Windows system which will safeguard against penetration testing efforts.

Turning off these protections is accomplished by:

1. Navigating to **Virus & threat protection**
2. Selecting **Manage settings** under **Virus & threat protection settings**
3. Toggling off the switch for **Real-time protection**

From that point, it will be possible to use the Windows command prompt to execute a reverse shell connection in a similar vein as the Rocky Linux VM with the Kali VM.

## Reflection
I found the use of reverse shells to be a little more difficult than using the [Weevely tool](https://github.com/AidanP017/Aidan-SEC-335/wiki/Weevely-Documentation), but they started to make more sense the more I practiced with them. It was also helpful to use Wireshark for traffic analysis of reverse shell connections, particularly 4449/TCP connections involving commands entered through the **nc** session.

I found it easier to leverage an uploaded web shell script which I knew I could determine the permissions for, but it was not guaranteed to be a surefire smooth process. My biggest confusion with the reverse shell techniques was knowing how to properly create scripts for them, since especially Python scripts can be very strict about how they are formatted. Understanding how the listening and target IPs are distinguished was also initially confusing, but this did make sense with more research.

I think that it would be helpful for me to understand more clearly how scripts like those of Python and PHP work in the context of reverse shells, which was a trickier case with the former code. Otherwise, using reverse shell techniques was constructive and made as much sense as it needed to.