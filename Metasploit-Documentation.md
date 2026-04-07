# Purpose
This entry details the usage of the Metasploit tool while reflecting on its use in practice.
***
# Metasploit
Metasploit is a tool used to develop and execute exploitation code against a remote target machine. It is used by security professionals to audit systems and network/security engineers to develop and test intrusion detection (IR) signatures. But it is also used by malicious persons to identify targets, pick exploits, and add payloads.

## Usage
The Metasploit terminal can be accessed on Kali Linux by simply running ```msfconsole```.

The tool uses modules to manage everything. They include **Auxiliary**, **Encoder**, **Exploit**, **Payload**, and **Post** modules.

1. Auxiliary --> Helps the attacker with tasks like port scanning, version detection, and network traffic analysis.

2. Encoder --> Programs for performing encryption.

3. Exploit --> Code that takes advantage of a vulnerability and allows the payload to be executed (ex. triggering buffer overflow or bypassing authentication).

4. Payload --> What must be done after a successful exploit (ex. establishing a remote connection, starting a meterpreter session, or executing shell commands).

5. Post --> Programs that can be executed after successful exploitation and remote connection (ex. collecting passwords, setting up keyloggers, or downloading files).

The main things to consider were:

1. The ```use``` Command --> This starts an exploit of choice with options that you can view.

```
use exploit/multi/http/<exploit_name> [this is an example location]
options
```

2. 