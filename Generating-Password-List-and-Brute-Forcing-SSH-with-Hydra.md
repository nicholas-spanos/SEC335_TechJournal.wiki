- Password list in /usr/share/wordlists/rockyou.txt

 - grep for specifics, very big file so not worth cat-ing

### Using Hydra:

` hydra -l <username> -P <text file from rockyou> <ip> -4 ssh `