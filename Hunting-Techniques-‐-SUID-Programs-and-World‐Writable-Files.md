# Purpose
This entry documents hunting techniques used for Set User ID (SUID) programs and world-writable files on a Rocky Linux system used in week 11 of the semester.
***
# SUID Programs
Generally, the ```find``` command is an effective command for searching SUID programs on a system. It can search for files and directories based on various criteria.

Example: ```find /var/www/html -name index.html```

However, what really gives substance to this command is its syntax options.

A specifier like ```-type f``` can be used to only search for files with the ```find``` command.

A specifier like ```-perm -4000``` can be used to find files with the SUID bit set in the search.

And a specifier like ```-print 2>/dev/null``` can be used to only print each file path while hiding errors that deny permission.

Using the ```stat``` command followed by the name of a SUID program also helps list details about the program including its permissions for access.

Example: **Access: (4755/-rwsr-xr-x)**
***
# World-Writable Files
For world-writable files, the ```find``` command is equally useful. As alluded to earlier, a specifier like ```-perm -4000``` finds files with the SUID bit set, or SUID programs. But this specifier is changeable based on the type of file permissions to indicate.

A specifier like ```-perm -o=w``` can be used to find world-writable files on the system or in a certain directory. Generally, this specifier finds files that have had ```chmod o+w``` executed on it. This specifier can be used in conjunction with other specifiers to find world-writable files in a particular way while suppressing error messages.

Using the specifier ```-name``` in the ```find``` command can also filter the search for results starting with a particular letter.

Example: ```-name 'a*'``` <-- This can be used with the ```find``` command to return a list of files that start with the letter **a**.

Other commands like ```stat``` can still be used to help verify results and permissions, making all of these techniques in tandem effective for hunting purposes.