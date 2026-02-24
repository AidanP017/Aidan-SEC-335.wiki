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

This source from [Linuxize](https://linuxize.com/post/etc-shadow-file/) was particularly useful for understanding how the algorithm within the **/etc/shadow** file relates to the flags that may need to be passed to the program.
***
# The unshadow Utility
The **unshadow** utility is useful for creating files that can be used to crack password hashes. For example, ```unshadow hashes.txt > unshadowed.txt``` would use the **unshadow** utility on **hashes.txt** to create a useable file for cracking the password hashes in the form of **unshadowed.txt**.
***
# Cracking With John the Ripper (JtR)
Using JtR, you can crack the hashes in **unshadowed.txt**.

The basic command to use JtR is ```john <file>```, however you can also specify wordlists to use in cracking the hashes.

For example, ```john --wordlist=wordlist.txt --rules unshadowed.txt``` would use JtR to crack the hashes in **unshadowed.txt** by referencing entries in **wordlist.txt**.

After JtR finishes cracking the hashes, **unshadowed.txt** can be viewed again to see the results but with the command ```john --show unshadowed.txt``` instead of the ```cat``` command.
***
# Cracking with hashcat
The ```hashcat``` tool is arguably superior to JtR for cracking password hashes. The below syntax is often advised when using this tool as a command.

```hashcat -m 1800 -a 0 -o cracked.txt unshadowed.txt small.txt```

```hashcat```: The command itself.

```-m 1800```: Indicates the algorithm or method used that produced the hash (i.e. SHA-512).

```-a 0```: Indicates the attack method in which the hash will be cracked (i.e. dictionary attack).

```-o cracked.txt```: Specifies to write the results to this file.

```unshadowed.txt```: Specifies the file containing the hashes to crack.

```small.txt```: Specifies the wordlist used in the attack.

> Note: The text files used will vary based on the files involved, but the syntax command for the tool above is a helpful rule of thumb in using ```hashcat```.