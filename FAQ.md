## Welcome to the Tokenvator FAQ Section!

### Getting a TrustedInstaller Prompt
```
GetTrustedInstaller /command:cmd.exe
```
or 
```
GetTrustedInstaller /command:cmd.exe /Legacy
```

### Getting a LocalService/NetworkService Prompt
1. Change your working directory to a world readable location.
```
cd C:\
tokenvator.exe
```
2. Get NT AUTHORITY/SYSTEM Privileges
```
GetSystem
```
3. SeTcbPrivilege may need to be enabled
```
Enable_Privilege /Privilege:SeTcbPrivilege /Impersonation
```
4. Logon the user
```
Logon_User /Username:networkservice /Command:cmd.exe
```
or
```
Logon_User /Username:localservice /Command:cmd.exe
```