From elevated command line:

```reg add "HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Terminal Server" /v fDenyTSConnections /t REG_DWORD /d 0 /f```


You can double check by viewing firewall rules and ensuring 3389 is allowed in over tcp. 