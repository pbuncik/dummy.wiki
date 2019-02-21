## Description (from docstring)
   
 This process will create client groups.  
     
**Use Case:**    Intended for development or production.  
 1. Create initial security groups.  
 2. Add security groups as business needs change.  
     
**Note:**     
 Naturally, a group (`pGroup`) is mandatory otherwise the process will abort.  
 - Multiple groups can be specified seperated by a delimiter.  
 - If group already exists then the process will skip that group.  
Global Variables  Constants ###  LogOutput parameters  Validate Parameters ###  If blank delimiter specified then convert to default  If no groups have been specified then terminate process  Check for errors before continuing  Split `pGroup`s into individual groups and add ###  Don't attempt to add a blank group Skip group  End Prolog ###  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pGroup`|String||Required: Groups separated by delimiter|
  |`pDelim`|String|`&`|Optional: Delimiter character (Defaults to & if left blank)|
  ## Full Process Dependencies
Process doesn't call any dependencies.  
