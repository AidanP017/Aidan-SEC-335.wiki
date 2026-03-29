# Purpose
This entry documents hunting techniques used for Set User ID (SUID) programs and world-writable files on a Rocky Linux system used in week 11 of the semester.
**
# SUID Programs
Generally, the ```find``` command is an effective command for searching SUID programs on a system. It can search for files and directories based on various criteria.

For example: ```find /var/www/html -name index.html```

However, what really gives substance to this command is its syntax options.

A specifier like ```-type f``` can be used to only search for files with the ```find``` command.

A specifier like ```-perm -4000``` can be used to find files with the SUID bit set in the search.

And a specifier like ```-print 2>/dev/null``` can be used to only print each file path while hiding errors that deny permission.

Using the ```stat``` command followed by a name of a SUID program also helps list details about the program including its permissions for access.

For example: **Access: (4755/-rwsr-xr-x)**
**
# World-Writable Files
A

