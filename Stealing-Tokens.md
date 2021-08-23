## GetSystem
**Synopsis:** Automatically steal a SYSTEM token, optionally start a new process with it. If SeDebugPrivilege is not available, creates, starts, and deletes a service and steals the service's token it via a named pipe<br>
**Mandatory Parameters:** - <br>
**Optional Parameters:** Process ID, Command <br>
**Examples:** <br/>
``(Tokens) > GetSystem ``<br>
``(Tokens) > GetSystem /Command:regedit.exe``<br>
**P/Invokes:** <br>
_SeDebugPrivilege Available:_<br>
OpenProcessToken, LookupPrivilegeValue, AdjustTokenPrivileges, OpenProcess, OpenProcessToken, CloseHandle, GetTokenInformation, LsaGetLogonSessionData <br>

_SeDebugPrivilege Not Available:_<br>
CreateNamedPipeA, ConnectNamedPipe, OpenSCManager, CreateService, OpenService, StartService, ControlService, DeleteService, CloseServiceHandle, CloseHandle, ReadFile, ImpersonateNamedPipeClient, OpenThreadToken, NtDuplicateToken, DisconnectNamedPipe

_Create Process_<br>
DuplicateTokenEx, CreateProcessWithLogonW | CreateProcessWithTokenW <br>

_Impersonate_<br>
DuplicateTokenEx, ImpersonateLoggedOnUser <br>

## GetTrustedInstaller
**Synopsis:** Automatically steal a SYSTEM token with the TRUSTED INSTALLER group token, optionally start a new process with it<br>
**Mandatory Parameters:** - <br>
**Optional Parameters:** Command <br>
**Examples:** <br/>
``(Tokens) > GetTrustedInstaller`` <br/>
``(Tokens) > GetTrustedInstaller /Command:regedit.exe`` <br>
**P/Invokes:** OpenProcess, OpenProcessToken, CloseHandle, DuplicateTokenEx

_Create Process_<br>
CreateProcessWithLogonW | CreateProcessWithTokenW <br>

_Impersonate_<br>
ImpersonateLoggedOnUser <br>

  
## Steal_Token
**Synopsis:** Steal the primary token from a process, optionally start a new process with it<br>
**Mandatory Parameters:** Process ID or Process Name<br>
**Optional Parameters:** Command<br>
**Examples:** <br>
``(Tokens) > Steal_Token /Process:1008`` <br>
``(Tokens) > Steal_Token /Process:calc /Command:regedit.exe``<br>
``(Tokens) > Steal_Token /Process:1008 /Command:regedit.exe``<br>
**P/Invokes:** OpenProcessToken, LookupPrivilegeValue, AdjustTokenPrivileges, OpenProcess, OpenProcessToken, CloseHandle, DuplicateTokenEx

_Create Process_<br>
CreateProcessWithLogonW | CreateProcessWithTokenW <br>

_Impersonate_<br>
ImpersonateLoggedOnUser <br>
  
## Steal_Pipe_Token
**Synopsis:** Creates a named pipe, and steals the connecting processes token after it attempts to write to the pipe<br>
**Mandatory Parameters:** Pipe Name<br>
**Optional Parameters:** Command<br>
**Examples:** <br>
``(Tokens) > Steal_Pipe_Token /PipeName:RandomPipeName`` <br>
``(Tokens) > Steal_Pipe_Token /PipeName:RandomPipeName /Command:regedit.exe``<br>
**P/Invokes:** CreateNamedPipeA, ConnectNamedPipe, ReadFile, ImpersonateNamedPipeClient, OpenThreadToken, NtDuplicateToken, DisconnectNamedPipe, CloseHandle

_Create Process_<br>
CreateProcessWithLogonW | CreateProcessWithTokenW <br>

_Impersonate_<br>
ImpersonateLoggedOnUser <br>

## BypassUAC - Depracated
**Synopsis:** Bypasses UAC via stealing the token from a high integrity process owned by the current user<br>
**Mandatory Parameters:** Command <br>
**Optional Parameters:** Process ID <br>
**Examples:** <br>
``(Tokens) > BypassUAC regedit.exe`` <br>
``(Tokens) > BypassUAC 1008 regedit.exe`` <br>
**P/Invokes:** OpenProcessToken, OpenProcess, CloseHandle, DuplicateTokenEx, AllocateAndInitializeSid, NtSetInformationToken, NtFilterToken, FreeSid, ImpersonateLoggedOnUser, CreateProcessWithLogonW, RevertToSelf

## WhoAmI
**Synopsis:** Displays the user the process is currently operating as<br>
**Mandatory Parameters:** - <br/>
**Optional Parameters:** - <br/>
**Examples:** <br/>
``(Tokens) > WhoAmI``<br>
**P/Invokes:** -

## Info
**Synopsis:** Displays more detailed information about the current token, e.g. groups and owner<br>
**Mandatory Parameters:** - <br/>
**Optional Parameters:** - <br/>
**Examples:** <br/>
``(Tokens) > Info``<br>
``(Tokens) > Info /all``<br>
**P/Invokes:** GetCurrentProcess | OpenProcess, OpenProcessToken, GetTokenInformation, ConvertSidToStringSid

## RevertToSelf
**Synopsis:** Stops impersonating a token<br>
**Mandatory Parameters:** -<br>
**Optional Parameters:** -<br>
**Examples:** <br/>
``(Tokens) > RevertToSelf``<br>
**P/Invokes:** RevertToSelf