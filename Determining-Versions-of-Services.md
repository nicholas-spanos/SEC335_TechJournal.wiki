# Nmap

` sudo namp -sV <ip> -p <range> -A `

- Shows general versions and services, found Apache 2.2.15 and OpenSSH 5.3

# Outside Nmap

- rpm.pbone.net can be used to view versions of services. In this case, we found OpenSSH 5.3 and Apache 2.2.15, and worked backwards to find the CentOS version, 6.5. 