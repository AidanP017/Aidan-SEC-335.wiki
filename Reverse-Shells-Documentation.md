# Purpose
This entry details reverse shells and related techniques while reflecting on their usage.
***
# Reverse Shells
Reverse shells enable attackers to access a remote system by initiating a shell session from the target system. By taking advantage of the target system's vulnerabilities, attackers can use a command-line interface (CLI) to execute commands and operate in the realm of unauthorized access.

## Usage
## Using a Bash Reverse Shell
By using a Rocky Linux VM in conjunction with a Kali Linux VM, I could create a Netcat (nc) connection on the latter VM to listen on TCP port 4449 and use the former VM to establish a native bash reverse shell to connect back to the listening VM. This would allow for interacting with the Rocky Linux VM over the Kali listening session.

Establishing this connection generally requires the IP of the listening VM, using the ```nc``` command to begin the connection, and running a bash command to start an interactive shell and connect its input and output to a TCP connection on the IP and port.


## Reflection
I liked being able to use Wireshark to capture 4449/TCP connections to capture commands entered through the nc session, so long as the TCP stream made them visible.