## Description (from docstring)
   
 This process will assign security to specified object(s) for specified group(s). Both `pGroup`  and `pObject` parameters support delimited lists and wildcards.  
     
**Use Case:**    Intended for develpment or production.  
 1. Set up initial security assignments.  
 2. Update security assignments a business needs change.  
     
**Note:**     
 Naturally, group (`pGroup`), object type (``pObject`Type`) and security level (`pSecurityLevel`) are mandatory otherwise the process will abort:  
 - Multiple groups can be specified seperated by delimiter.  
 Object names (`pObject`) can be listed with delimiters but need to be valid as well.  
 - Before using this process, you must first initialise object security.  
 - For Applications, in Server Explorer go to Applications -> Security Assignments and assign an access security for an Application.  
 - For other object types follow a similar process but for that object type.  
 - Then from the Server Explorer go to your ServerName -> Security -> Refresh Security.  
 - Multiple objects can be specified seperated by delimiter.  
 - If groups and/or objects that don't exist are specified, then they will be skipped but valid groups and ojects will still be processed.  
Global Variables  Constants ###  LogOutput parameters  Validate Parameters ###  If no groups have been specified then terminate process  Validate Object Type  If no objects have been specified then terminate process  Validate that object type has object security enabled  Set Object Type Dimension  Validate Security Level  Allowable Security Levels by Object Type (excluding RESERVE and LOCK):  
   Cube        : NONE, READ, ADMIN, WRITE    Dimension   : NONE, READ, ADMIN, WRITE    Application : NONE, READ, ADMIN    Process     : NONE, READ    Chore       : NONE, READ  Valid Security Levels  If `pSecurityRefresh` is blank then default to yes  If `pSecurityRefresh` has not been specified correctly then terminate process  If blank delimiter specified then convert to default  Check for errors before continuing  Assign Application Security ###  Loop through list of groups  Don't attempt to process a blank group or ADMIN  Check that Group exists  Loop through list of objects  Don't attempt to process a blank object  Check that object exists  Assign Security  Wildcard search string  If a delimited list of objects includes wildcards then we may have to re-use the subset multiple times  temp subset, therefore no need to destroy in epilog  Assign Security  Wildcard search string  If a delimited list of groups includes wildcards then we may have to re-use the subset multiple times  temp subset, therefore no need to destroy in epilog  Loop through dimensions in groups with wildcard  Validate group name  Loop through list of objects  Don't attempt to process a blank object  Check that object exists  Assign Security  Wildcard search string  If a delimited list of objects includes wildcards then we may have to re-use the subset multiple times  temp subset, therefore no need to destroy in epilog  Assign Security  Refresh Security ###  End Prolog ###  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pGroup`|String||Required: List of Groups Seperated by Delimiter|
  |`pObjectType`|String||Required: Type of Object to Assign Security To (Application/Cube/Dimension/Process/Chore)|
  |`pObject`|String||Required: List of Objects Seperated by Delimiter|
  |`pSecurityLevel`|String||Required: Security Level (Read/Write/Admin/None)|
  |`pSecurityRefresh`|String|`No`|Refresh Security? (Default = No)|
  |`pDelim`|String|`&`|Optional: Delimiter|
  ## Full Process Dependencies
Process doesn't call any dependencies.  
