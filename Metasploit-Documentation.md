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

1. The ```use``` Command --> This starts an exploit of choice with options that you can view. Viewing the options is handy for identifying your system information and understanding how to configure the payload.

```
use exploit/multi/http/<exploit_name> [this is an example location]
options
```

2. Changing the Options --> This enables the user to change the options associated with the payload before launching the exploit. This can include configuring the remote host (**RHOST**), the target path (**TARGETURI**), the port (**LPORT**), and the credentials of a user on the target system if accessible (**USERNAME** and **PASSWORD**).

```
set RHOSTS <IP>
set TARGETURI <path>
set LPORT <port>
set USERNAME <user>
set PASSWORD <password>
```

3. Starting the Exploit --> This is performed once all options have been configured. Exploitation sessions can be monitored, and a command like ```getuid``` can verify access to the system by returning its username.

```
exploit
sessions -i
sessions 1
```

4. Using the ```shell``` command --> While running an exploit, an interactive shell with the target machine can be opened to gain a greater foothold and gather more information.

```shell (this will also make running native commands more cleaner)```

Using the ```search``` function is also key when utilizing Metasploit. This makes the tool even more robust to use in practice.
***
# Reflection
Right off the bat, Metasploit was a great tool to use since it streamlined the process involved in hand-crafted exploitation practices. Its configuration still takes time and effort, but it felt more straightforward to approach especially with previous knowledge of the target systems under my belt. Everything about Metasploit is module-based, so you are realistically working under one umbrella compared to numerous tools, and I like that ease.

The tool's framework is also heavily customizable and user-friendly, but it does admittedly take a solid layer of understanding to grasp. I have not really had any experience with it in the past, but it is a tool that I would like to learn more about and apply if I am involved in professional penetration testing procedures.