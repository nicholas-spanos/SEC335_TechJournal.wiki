# NMAP

## DNS Queries

When scanning a network for DNS, the following one-liner (assuming a /24 network) can show IPs that respond to DNS Queries:

Command:

``` sudo nmap -Pn -open A.B.C.D-Z -p 53 -oG eeee.txt ```

- -Pn skips host discovery

- -open only shows open ports

- -oG makes the output greppable

One-liner:

``` cat eeee.txt | grep 'Status: Up' | grep -o 'A\.B\.\C\...' ```

## Reverse Lookup

``` sudo nmap -sL A.B.C.D/EF --dns-servers G.H.I.J | grep '(*)' | grep -v -e "Starting" -e "seconds" | cut -b 22- ```

# Zone Transfer

dig command sample:

```dig axfr @nsztm1.digi.ninja zonetransfer.me > zt.txt```

```dig axfr @nsztm2.digi.ninja zonetransfer.me >> zt.txt```

```cat zt.txt | grep -E "([0-9]{1,3}[\.]){3}[0-9]{1,3}" | awk {'print $1","$5'} | grep -v ";"```


# See also

- [dns resolver](https://github.com/nicholas-spanos/SEC335_TechJournal/blob/main/dns-resolver.sh)

- [updated port scanner](https://github.com/nicholas-spanos/SEC335_TechJournal/blob/main/2portscanner.sh)