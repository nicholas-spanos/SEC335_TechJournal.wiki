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