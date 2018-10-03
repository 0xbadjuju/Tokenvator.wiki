## Sample_Processes
**Synopsis:** Find a sample process for each logged in user<br>
**Mandatory Parameters:** - <br>
**Optional Parameters:** - <br>
**Examples:** <br/>
``(Tokens) > Sample_Processes``<br>
**P/Invokes:** OpenProcess, OpenProcessToken, CloseHandle, GetTokenInformation, GetTokenInformation 
  
## Sample_Processes_WMI
**Synopsis:** Find a sample process for each logged in user via WMI<br>
**Mandatory Parameters:** - <br>
**Optional Parameters:** - <br>
**Examples:** <br/>
``(Tokens) > Sample_Processes_WMI``<br>
**P/Invokes:** -
  
## Find_User_Processes
**Synopsis:** Find all processes associated with a user<br>
**Mandatory Parameters:** Username <br>
**Optional Parameters:** - <br>
**Examples:** <br/>
``(Tokens) > Find_User_Processes domain\user`` <br>
**P/Invokes:** OpenProcess, OpenProcessToken, CloseHandle, GetTokenInformation, GetTokenInformation 
  
## Find_User_Processes_WMI
**Synopsis:** Find all processes associated with a user via WMI<br>
**Mandatory Parameters:** Username <br>
**Optional Parameters:** - <br>
**Examples:** <br/>
``(Tokens) > Find_User_Processes_WMI domain\user`` <br>
**P/Invokes:** -

## Sessions
**Synopsis:** List all desktop sessions, i.e. current interactive users<br>
**Parameters:** - <br>
**Optional Parameters:** - <br>
**Examples:** <br/>
``(Tokens) > Sessions``<br>
**P/Invokes:** WTSEnumerateSessions, WTSQuerySessionInformationW