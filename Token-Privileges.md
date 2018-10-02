## List_Privileges
**Synopsis:** List the privileges assigned to a token<br>
**Mandatory Parameters:** - <br>
**Optional Parameters:** Process ID <br>
**Examples:** <br>
``(Tokens) > List_Privileges`` <br>
``(Tokens) > List_Privileges 27015`` <br>
``(Tokens) > List_Privileges powershell``

## Enable_Privilege
**Synopsis:** Enable a privilege assigned to a token<br>
**Mandatory Parameters:** Privilege <br>
**Optional Parameters:** Process ID <br>
**Examples:** <br>
``(Tokens) > Enable_Privilege SeSecurityPrivilege`` <br>
``(Tokens) > Enable_Privilege 27015 SeSecurityPrivilege`` <br>
``(Tokens) > Enable_Privilege powershell SeSecurityPrivilege``

## Disable_Privilege
**Synopsis:** Disable a privilege assigned to a token<br>
**Mandatory Parameters:** Privilege <br>
**Optional Parameters:** Process ID <br>
**Examples:** <br>
``(Tokens) > Disable_Privilege SeSecurityPrivilege`` <br>
``(Tokens) > Disable_Privilege 27015 SeSecurityPrivilege`` <br>
``(Tokens) > Disable_Privilege powershell SeSecurityPrivilege``

## Remove_Privilege
**Synopsis:** _Permanently_ remove a privilege assigned to a token<br>
**Mandatory Parameters:** Privilege <br>
**Optional Parameters:** Process ID <br>
**Examples:** <br>
``(Tokens) > Remove_Privilege SeSecurityPrivilege`` <br>
``(Tokens) > Remove_Privilege 27015 SeSecurityPrivilege`` <br>
``(Tokens) > Remove_Privilege powershell SeSecurityPrivilege``

## Nuke_Privileges
**Synopsis:** Permanently remove _all_ privilege assigned to a token<br>
**Mandatory Parameters:** Process ID <br>
**Optional Parameters:** - <br>
**Examples:** <br>
``(Tokens) > Nuke_Privileges 27015`` <br>
``(Tokens) > Nuke_Privileges powershell``
