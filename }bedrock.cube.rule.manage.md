## Description (from docstring)
   
 This process will backup & remove **OR** re-attach the rule file to cube.  
     
**Use Case:**    Intended to be used in production.  
 1. Remove rule file before data load to speed up data load.  
 2. Re-attach rule file after data load.  
     
**Note:**     
 Naturally, a valid cube name (`pCube`) is mandatory otherwise the process will abort.  
 The mandatory `pMode` parameter must be set to 'Unload' to remove/unload the rule file.  
 The `pMode` parameter must be set to 'Load' to re-attach the rule file and apply the rules.  
Global Variables  Constants ###  LogOutput parameters  PROCESS PROPERTIES Validate Mode Validate Cube  define backupdir Create Blank Rule file in the data directory  Default files names for storing rule and backups  Loop through list of Cubes  if there already is a rule file Loading the Rule### Backup the existing rule (saved as .bkp.txt in given path or data directory)  
and load the new rule file. New Rule file should available in the given path or in data directory Unloading the Rule### Before unloading, backup the existing rule (saved as .bkp.txt in data directory or with the suffix parameter)  
and load the blank rule To create a new rule file for the cube (no existing rule)  
 Wildcard search string  Find all Cubes that match search string  Trim .RUX off the filename Checking whether rule file exists. If exists, backup th existing rule file and load new rule file Loading Rule for the cube Backup the existing rule (saved as .bkp.txt in data directory)  
and load the new rule file. New Rule file should available in the data directory/backupdirectory Unloading the Rule Before unloading, backup the existing rule (saved as .bkp.txt in data directory or with the suffix parameter)  
and load the blank rule Loading rule for the cube that did not have it before  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pCube`|String||Required: Cube Name to Load/Unload rule (Separated by Delimiter, Accepts Wild card)|
  |`pMode`|String||Required: Load/Unload the cube rule (=Load, the file name should be available in the data directory with the required file name Suffix)|
  |`pFileName`|String||Optional: Full file name for storing the rule (if empty = cube name.txt)|
  |`pDelim`|String|`;`|Optional: Delimiter|
  |`pPath`|String||Optional: Saves the file and the backup of the existing rule in this location. If Null, backup will be saved in Data Directory. Default value Null|
  ## Full Process Dependencies
Process doesn't call any dependencies.  
