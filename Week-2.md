## Overview

- Worked with [Active Reconnaissance Host Discovery](https://github.com/nicholas-spanos/SEC335_TechJournal/wiki/Active-Reconnaissance#host-discovery)
- Used [[Bash Scripting]] to automate ping scans
 - Used [fping](https://github.com/nicholas-spanos/SEC335_TechJournal/wikihttps://github.com/nicholas-spanos/SEC335_TechJournal/wiki/Active-Reconnaissance#fping) to simplify this process
- Used [nmap](https://github.com/nicholas-spanos/SEC335_TechJournal/wiki/Active-Reconnaissance#nmap) to perform host discovery

### The goals of scanning:
- Find live hosts on network
- Find open ports on live hosts
- Any additional info on IDS/IPS and firewalls

## Ping sweep:

_fping or ping_

### Pros:
- Simple, nice first pass

### Cons:
- Noisy, may get caught
- Lots of network defenses block ICMP
- Not all Windows OS will even respond

If ICMP is not working for scans, use TCP or UDP scanning.

## TCP/UDP Scanning:

_nmap_

### Pros:

- More reliable, less noisy

### Cons:

- May be slow, more ports = much slower



