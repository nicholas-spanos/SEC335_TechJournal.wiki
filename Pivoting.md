## Binding SSH

You can bind SSH through a compromised host:

`ssh -N -L <port you want>:<pivot target>:<ssh port> <username>@<ip>`


then, connect using ssh to localhost:

`ssh <user>@<localhost> -p <port from above command>`

## Proxy

FoxyProxy can be used on Firefox

- use SOCKS5

- proxy IP = localhost

- port = whatever you pick

- use DNS

# On your machine

` ssh -D <port> -i <pem file> <user>@<machine> `

