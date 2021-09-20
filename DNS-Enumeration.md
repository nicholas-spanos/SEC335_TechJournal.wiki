# NMAP

When scanning a network for DNS, the following one-liner (assuming a /24 network) can show IPs that respond to DNS Queries:

Command:

``` sudo nmap -Pn -open A.B.C.D-Z -p 53 -oG eeee.txt ```

- -Pn skips host discovery

- -open only shows open ports

- -oG makes the output greppable

One-liner:

``` cat eeee.txt | grep 'Status: Up' | grep -o 'A\.B\.\C\...' ```