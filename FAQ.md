## Welcome to the Tokenvator FAQ Section!

### Getting a LocalService/NetworkService Prompt
1. Change your working directory to a world readable location.
```
C:\User\0xbadjuju\Desktop> cd C:\
```
2. Get NT AUTHORITY/SYSTEM Privileges
```
C:\> tokenvator.exe
(Tokens) > GetSystem
```
3. SeTcbPrivilege may need to be enabled
```
(Tokens) > Enable_Privilege /Privilege:SeTcbPrivilege /Impersonation
```
4. Logon the user
```
(Tokens) > Logon_User /Username:networkservice /Command:cmd.exe
```
or
```
(Tokens) > Logon_User /Username:localservice /Command:cmd.exe
```