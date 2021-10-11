## How to get password hashes:

- Linux password hashes can be found in /etc/shadow. As root, you can cat the file.  

## Shadow file format

- The shadow file format is as follows:
![](https://www.cyberciti.biz/faqs/uploaded_images/shadow-file-718705.png)

1. **Username :** It is your login name.
2. **Password :** It is your encrypted password. The password should be minimum 8-12 characters long including special characters, digits, lower case alphabetic and more. Usually password format is set to $id$salt$hashed, The $id is the algorithm used On GNU/Linux as follows:
     $1$ is MD5
     $2a$ is Blowfish
     $2y$ is Blowfish
     $5$ is SHA-256
     $6$ is SHA-512
3. **Last password change (lastchanged) :** Days since Jan 1, 1970 that password was last changed
4. **Minimum :** The minimum number of days required between password changes i.e. the number of days left before the user is allowed to change his/her password
5. **Maximum :** The maximum number of days the password is valid (after that user is forced to change his/her password)
6. **Warn :** The number of days before password is to expire that user is warned that his/her password must be changed
7. **Inactive :** The number of days after password expires that account is disabled
8. **Expire :** days since Jan 1, 1970 that account is disabled i.e. an absolute date specifying when the login may no longer be used.

## Using unshadow

unshadow allows you to combine /etc/passwd and /etc/shadow results to be cracked. The syntax is as follows:

`unshadow <passwd> <shadow>`

## Using John the Ripper

From the unshadow file, you want to run:

`sudo john {optional: --wordlist=<wordlist>} <unshadow file>`

*Running without a specified wordlist will run JtR's default wordlist.

To show passwords/progress:

` sudo john <unshadow file> --show `

## Using Hashcat

Hashcat is another cracking tool, and the syntax is below:

`hashcat -m 1800 -a 0 -o <output file> <unshadow> <wordlist>`

-m: hash type

-a: attack mode

-o: outfile for recovered hash


## Reflection on Lab:

It took me a little while to get used to running John. I had an issue where I ran rockyou, but I did `--wordlist <wordlist>` instead of `--wordlist=<wordlist>` and it would still run, but obviously not show any results since it didn't pass rockyou as the wordlist against the unshadow file. 

This lab demonstrated the efficacy of complex passwords over simple words with a few numbers. It is much more difficult to find a wordlist with "ak!<35>D=-01p" than "IL0v3D0g5!". 