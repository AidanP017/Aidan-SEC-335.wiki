# Purpose
This entry reflects on the various techniques used to crack password hashes that I performed using my Kali workstation during Week 6.
***
# Reflection
## Grabbing Password Hashes
I found the process of grabbing password hashes to be very straightforward. The ```tail``` command was really useful for obtaining only a select number of hashes from files like **/etc/passwd** and **/etc/shadow** without being returned a bloated output.

## The Format of /etc/shadow
At first, understanding the format of the **/etc/shadow** file was difficult because I was not sure what the hashed values meant or that the ```$``` characters were used to separate its fields. However, the format made a lot more sense after conducting some research. Although the values are heavily hashed and can be lengthy, there is not a ton of parts to dissect. Usually, the main sections to take note of in cracking passwords are the name of the user, the hashing algorithm used, the number of rounds indicated, the salt of the hash or a random display of data that is randomly generated for each password, and the hashed password itself. This source from [Linuxize](https://linuxize.com/post/etc-shadow-file/) was extremely helpful for comprehending the format of the file and its elements.

## The unshadow Utility
The ```unshadow``` utility was very helpful for creating files with hashed passwords that can be cracked with the right tools such as John the Ripper (JtR) and Hashcat.

### JTR
Although an effective tool, JtR was initially confusing for me to use because I did not know if it was necessary to specify a wordlist in the command. However, my issue was that I needed to unzip a wordlist text file on the system and use it in the command to successfully crack the hashed passwords. No other roadblocks were apparent after resolving this issue.

### Hashcat
Hashcat was more easier for me to grasp in syntax and execution. I like that it is able to create its own file to store the results in, which includes the full hash and the cracked password. JtR was useful as well, but it felt like more steps were involved than with the Hashcat tool.

In general, password cracking was a clear process to understand but the JtR tool did present some hurdles.