# Purpose
In this activity, the goal was to use our Kali VMs to perform password cracking techniques for users on a system examined in the [Password Guessing activity](https://github.com/AidanP017/Aidan-SEC-335/wiki/Password-Guessing) from the previous week.
***
# Grabbing Password Hashes
Password hashes can be grabbed and ran with specific tools to crack them. By initiating an SSH connection and logging in as one of the users discovered last week, I could grab password hashes in files like **/etc/passwd** and **/etc/shadow** using the ```tail``` command.

**Example:** ```tail -n 3 /etc/passwd > ~/hashes.txt``` would grab the last three hashes in the **etc/passwd** file and save them to a text file called **hashes.txt**.
***
# The Format of /etc/shadow
The format of the **/etc/shadow** file is typically displayed with the username, algorithm, salt, and hashed password. Each line in the file corresponds to one user account on the system, with sections on the line being separated by ```$``` characters.

**Example:** alice:$6$rounds=1000$eli101...$9kmp...$zx2g...:::

```alice```: Represents the name of the user.

```$6$```: Indicates the type of hashing algorithm used.

```rounds=1000```: Indicates the number of iterations that the algorithm performs to generate a hash.

```eli101...```: Represents the salt of the hash.

```zx2g...:::```: Represents the hashed password.
***
#