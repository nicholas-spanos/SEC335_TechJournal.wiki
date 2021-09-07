- File ends in .sh
- Open the txt file with "#!/bin/bash"

Bash script to ping hosts in a network and save living hosts' IP addresses to a txt file:
```
#!/bin/bash
for i in $(seq 2 50)
do
     ping 10.0.5.$i -c1 > /dev/null && echo 10.0.5.$1 >> /home/<user>/Desktop/sweep.txt || echo 10.0.5.$i 'failure'
done
```

- The first line is how bash scripts get functionality

- The second line defines a sequence of two through fifty as a variable, "i"

- The third line says what to do while going through the sequence

- The fourth line says to ping an IP of 10.0.5.2 through 10.0.5.50, hides the output, and if the ping is successful, echoes just the IP to a txt file, and echoes a failure message on the terminal upon ping failure.

- The final line ends the loop.