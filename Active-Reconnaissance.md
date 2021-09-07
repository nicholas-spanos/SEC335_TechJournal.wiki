# Host Discovery

## fping

Useful flags:

- -g: allows user to specify ip groups (10.0.5.2-50)
- -a: filters by living hosts
- -q: quiets error messages



One-liner used to discover living hosts in target range:

```fping -g 10.0.5.2-50 -a -q >> /home/<user>/Desktop/sweep.txt```

   -    \>> appends the output 

## nmap

_Run privileged for every scan, changes functionality_

Useful flags:

- -sn: skips port scanning, becomes a SYN scan over TCP for host discovery 
- -T0-T5: use T0-T3 for slower and quieter, T4-T5 for very loud but much faster
  -  Use T0-T3 for class
- oG: greppable output, helps with formatting output into txt files
