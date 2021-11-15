## View File Permissions

`ls -l`

##SUID

SUID is set user ID, which lets users execute a program with permissions of a specific user. You can do this so a user can execute a program as root. 

SUID can be seen with an "s" in permissions, such as:

-rwsr-xr-x-

### To find SUID enabled files

`find / -perm /4000 2>/dev/null`


## World-Writeable Files

Files that can be written to by anyone. 

### To find world-writeable files

`find / -perm -o+w -type f 2>/dev/null`

