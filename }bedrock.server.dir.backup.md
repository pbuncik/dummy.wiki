## Description (from docstring)
   
 This process will back up the Data Directory.  
     
**Use Case:**    Intended for development and production.  
 1. Backup Data directory every day during development.  
 2. Backup Data directory every day during planning cycle.  
     
**Note:**     
 Naturally, a valid data directory (`pSrcDir`) and targer directory (`pTgtDir`) is mandatory otherwise the process will abort.  
 Global Variables  Constants ### cDebugFile = GetProcessErrorFileDirectory | cProcess | '.' | cTimeStamp | '.' | sRandomInt ;  LogOutput parameters  Validate Parameters ###  Remove leading and/or trailing spaces  Remove trailing \ from directory names if present  Check that data directory has been specified  Check that target directory has been specified  Check for errors before continuing  Save the model to disk  Create batch files  Create Make Directory Batch File  Create Exclude File ###  Create Batch File ###  End Prolog ###  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pSrcDir`|String|`.`|Required: Source Directory to Backup|
  |`pTgtDir`|String||Required: Destination Directory for Backup|
  ## Full Process Dependencies
[}Bedrock.Server.SaveDataAll](}Bedrock.Server.SaveDataAll)  
