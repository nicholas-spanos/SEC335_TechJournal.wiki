# Tools

## Cewl

Cewl is useful for taking text off of websites and generating a potential password list. It can be set to traverse X pages within the target site as well in order to expand its list.

` cewl -d <number> -m <number> -w <output file to write to> <url> `

Notable flags:


-d: specifies number of pages it can traverse from parent

-m: minimum length for words

-w: output file instead of stdout

## RSMangler

RSMangler modifies a wordlist (which can be generated from Cewl) in order to make it more likely to be a password. Some examples include l33tSpeak, adding -01-09 to the beginning or end of a word, adding -ed or -ing to the end of a word, etc.

` sudo rsmangler --file <wordlist you generated> --output <output file> -x 12 -m 9 -l -s -e -i -p -u -a `

*run as sudo*

Notable flags:

-x: maximum length in characters

-m: minimum length in characters

-l: make the word lowercase

-s: Swap the case of the word

-e: add "-ed" to the end of the word

-i: add "-ing" to end of word

-p: permutate the words

-u: make the word uppercase

-a: create an acronym from entered words

## Hydra

Network logon cracking tool for different services.

` sudo hydra -l <username> -P <password file> <IP> -t 4 <protocol (ssh)> `

-l: login file/name
-p: password file/name
-t: number of tasks of connections

### Issues:

- I had struggled to understand how depth was used with cewl initially, but I tested it by catting the file I created with varying depths, and seeing some of the words differ from whether they could be found on the page or not.

- Using the hints provided in the labs, I was able to be specific about the passwords I generated to save time when attempting to crack the logins.

