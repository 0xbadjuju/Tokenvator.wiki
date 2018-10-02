## GetSystem
**Mandatory Parameters:** - <br>
**Optional Parameters:** Process ID, Command <br>
**Examples:** <br/>
``(Tokens) > GetSystem ``<br>
``(Tokens) > GetSystem regedit.exe``<br>
``(Tokens) > GetSystem 504``<br>
``(Tokens) > GetSystem 504 regedit.exe``
  
## GetTrustedInstaller
**Mandatory Parameters:** - <br>
**Optional Parameters:** Command <br>
**Examples:** <br/>
``(Tokens) > GetTrustedInstaller`` <br/>
``(Tokens) > GetTrustedInstaller regedit.exe``
  
## Steal_Token
**Mandatory Parameters:** Process ID or Process Name<br>
**Optional Parameters:** Command<br>
**Examples:** <br>
``(Tokens) > Steal_Token 1008`` <br>
``(Tokens) > Steal_Token calc regedit.exe``<br>
``(Tokens) > Steal_Token 1008 regedit.exe``
  
## Steal_Pipe_Token
**Mandatory Parameters:** Pipe Name<br>
**Optional Parameters:** Command<br>
**Examples:** <br>
``(Tokens) > Steal_Pipe_Token RandomPipeName`` <br>
``(Tokens) > Steal_Pipe_Token RandomPipeName regedit.exe``<br>

## BypassUAC
**Mandatory Parameters:** Command <br>
**Optional Parameters:** Process ID <br>
**Examples:** <br>
``(Tokens) > BypassUAC regedit.exe`` <br>
``(Tokens) > BypassUAC 1008 regedit.exe`` <br>

## WhoAmI
**Mandatory Parameters:** - <br/>
**Optional Parameters:** - <br/>
**Examples:** <br/>
``(Tokens) > WhoAmI``

## Info
**Mandatory Parameters:** - <br/>
**Optional Parameters:** - <br/>
**Examples:** <br/>
``(Tokens) > Info``

## RevertToSelf
**Mandatory Parameters:** -<br>
**Optional Parameters:** -<br>
**Examples:** <br/>
``(Tokens) > RevertToSelf``