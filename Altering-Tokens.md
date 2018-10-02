## List_Privileges
**Mandatory Parameters:** - <br>
**Optional Parameters:** Process ID <br>
**Examples:** <br>
``(Tokens) > List_Privileges`` <br>
``(Tokens) > List_Privileges 27015`` <br>
``(Tokens) > List_Privileges powershell``

## Enable_Privilege
**Mandatory Parameters:** Privilege <br>
**Optional Parameters:** Process ID <br>
**Examples:** <br>
``(Tokens) > Enable_Privilege SeSecurityPrivilege`` <br>
``(Tokens) > Enable_Privilege 27015 SeSecurityPrivilege`` <br>
``(Tokens) > Enable_Privilege powershell SeSecurityPrivilege``

## Disable_Privilege
**Mandatory Parameters:** Privilege <br>
**Optional Parameters:** Process ID <br>
**Examples:** <br>
``(Tokens) > Disable_Privilege SeSecurityPrivilege`` <br>
``(Tokens) > Disable_Privilege 27015 SeSecurityPrivilege`` <br>
``(Tokens) > Disable_Privilege powershell SeSecurityPrivilege``

## Remove_Privilege
**Mandatory Parameters:** Privilege <br>
**Optional Parameters:** Process ID <br>
**Examples:** <br>
``(Tokens) > Remove_Privilege SeSecurityPrivilege`` <br>
``(Tokens) > Remove_Privilege 27015 SeSecurityPrivilege`` <br>
``(Tokens) > Remove_Privilege powershell SeSecurityPrivilege``

## Nuke_Privileges
**Mandatory Parameters:** Process ID <br>
**Optional Parameters:** - <br>
**Examples:** <br>
``(Tokens) > Nuke_Privileges 27015`` <br>
``(Tokens) > Nuke_Privileges powershell``

## RevertToSelf
**Mandatory Parameters:** -<br>
**Optional Parameters:** -<br>
**Examples:** <br/>
``(Tokens) > RevertToSelf``
