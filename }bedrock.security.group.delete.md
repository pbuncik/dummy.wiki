## Description (from docstring)
   
 This process will delete client groups.  
     
**Use Case:**    Intended for development or production.  
 1. Clean up security groups after go live.  
 2. Delete obsolete security groups as business needs change.  
     
**Note:**     
 Naturally, a group (`pGroup`) is mandatory otherwise the process will abort:  
 - Multiple groups can be specified seperated by a delimiter.  
 - If group does not exist then it will be skipped.  
 - If multiple groups are specified and some don't exist and some do, then the ones that do exist will still be deleted.  
Global Variables  Constants ###  LogOutput parameters  Validate Parameters ###  If blank delimiter specified then convert to default  If no groups have been specified then terminate process  Check for errors before continuing  Split `pGroup`s into individual groups and delete ###  Don't attempt to delete a blank group  Wildcard search string If the wilcardsearch is *String, below code will get executed  If a delimited list of Groups includes wildcards then we may have to re-use the subset multiple times  temp subset, therefore no need to destroy in epilog If the wilcardsearch is String*, below code will get executed  If a delimited list of Groups includes wildcards then we may have to re-use the subset multiple times  temp subset, therefore no need to destroy in epilog If the wilcardsearch is *String*, below code will get executed  If a delimited list of Groups includes wildcards then we may have to re-use the subset multiple times  temp subset, therefore no need to destroy in epilog  End Prolog ###  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pGroup`|String||Required: Groups (Separated by Delimiter, Accepts Wild card)|
  |`pDelim`|String|`&`|Optional: Delimiter character (Defaults to & if left blank)|
  ## Full Process Dependencies
Process doesn't call any dependencies.  
