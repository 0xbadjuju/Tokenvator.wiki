## List_Privileges
**Synopsis:** List the privileges assigned to a token<br>
**Mandatory Parameters:** - <br>
**Optional Parameters:** Process ID <br>
**Examples:** <br>
``(Tokens) > List_Privileges`` <br>
``(Tokens) > List_Privileges /Process:27015`` <br>
``(Tokens) > List_Privileges /Process:powershell``<br>
**P/Invokes:** OpenProcess | GetCurrentProcess, OpenProcessToken, CloseHandle, GetTokenInformation, LookupPrivilegeName, PrivilegeCheck

## Enable_Privilege
**Synopsis:** Enable a privilege assigned to a token<br>
**Mandatory Parameters:** Privilege <br>
**Optional Parameters:** Process ID <br>
**Examples:** <br>
``(Tokens) > Enable_Privilege /Privilege:SeSecurityPrivilege`` <br>
``(Tokens) > Enable_Privilege /Process:27015 /Privilege:SeSecurityPrivilege`` <br>
``(Tokens) > Enable_Privilege /Process:powershell /Privilege:SeSecurityPrivilege``<br>
**P/Invokes:** OpenProcess | GetCurrentProcess, OpenProcessToken, CloseHandle, LookupPrivilegeValue, AdjustTokenPrivileges

## Disable_Privilege
**Synopsis:** Disable a privilege assigned to a token<br>
**Mandatory Parameters:** Privilege <br>
**Optional Parameters:** Process ID <br>
**Examples:** <br>
``(Tokens) > Disable_Privilege /Privilege:SeSecurityPrivilege`` <br>
``(Tokens) > Disable_Privilege /Process:27015 /Privilege:SeSecurityPrivilege`` <br>
``(Tokens) > Disable_Privilege /Process:powershell /Privilege:SeSecurityPrivilege``<br>
**P/Invokes:** OpenProcess | GetCurrentProcess, OpenProcessToken, CloseHandle, LookupPrivilegeValue, AdjustTokenPrivileges

## Remove_Privilege
**Synopsis:** _Permanently_ remove a privilege assigned to a token<br>
**Mandatory Parameters:** Privilege <br>
**Optional Parameters:** Process ID <br>
**Examples:** <br>
``(Tokens) > Remove_Privilege /Privilege:SeSecurityPrivilege`` <br>
``(Tokens) > Remove_Privilege /Process:27015 /Privilege:SeSecurityPrivilege`` <br>
``(Tokens) > Remove_Privilege /Process:powershell /Privilege:SeSecurityPrivilege``<br>
**P/Invokes:** OpenProcess | GetCurrentProcess, OpenProcessToken, CloseHandle, LookupPrivilegeValue, AdjustTokenPrivileges

## Nuke_Privileges
**Synopsis:** Permanently remove _all_ privilege assigned to a token<br>
**Mandatory Parameters:** Process ID <br>
**Optional Parameters:** - <br>
**Examples:** <br>
``(Tokens) > Nuke_Privileges /Process:27015`` <br>
``(Tokens) > Nuke_Privileges /Process:powershell``<br>
**P/Invokes:** OpenProcess | GetCurrentProcess, OpenProcessToken, CloseHandle, LookupPrivilegeValue, AdjustTokenPrivileges, PrivilegeCheck
