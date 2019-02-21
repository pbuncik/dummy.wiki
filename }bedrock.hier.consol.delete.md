## Description (from docstring)
   
 This process will delete a specified C-Level item **or** ALL consolidations in the dimension hierarchy.  
     
**Use Case:**    Could be used during development or in production.  
 1. Delete a specific or all C-Level items in a hierarchy.  
     
**Note:**     
 Valid dimension name (`pDim`) is mandatory otherwise the process will abort. Control dimensions are excluded.  
 The hierarchy (`pHier`) will default to `pDim` if not specified, otherwise it must be valid else the process will abort.  
 **ALL** consoldidated items in hierarchy will be deleted if consolidated item (`pEle`) is NOT specified, otherwise it needs to contain valid c-level item(s) else it will abort.  
     
**:warning:Caution:** Target hierarchy (`pHier`) cannot be `Leaves`.  
Global Variables  Constants ###  LogOutput parameters  Validate Parameters ###  A hierarchy has been passed as dimension. Handle the input error by splitting dim:hier into dimension & hierarchy  Validate Dimension  Validate Hierarchy  Validate Elements  Validate Delimiter if elements are specified  Check for errors before continuing  If blank delimiter specified then convert to default  Check if a wildcard has been used to specify the Element name.  
 If it hasn't then just delete the Element if it exists  Wildcard search string  End Prolog ###  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pDim`|String||Required: dimension name|
  |`pHier`|String||Optional: hierarchy name (if blank then same named hierarchy as dimension is assumed)|
  |`pEle`|String||Optional: filter on elements (element list separated by delimiter, accepts wildcards (if * then all the consolidation elements get deleted))|
  |`pDelim`|String|`&`|Optional: delimiter character for element list (required if pEle parameter is used)|
  ## Full Process Dependencies
[}bedrock.hier.sub.clone](}bedrock.hier.sub.clone)  
[}bedrock.hier.sub.create.bymdx](}bedrock.hier.sub.create.bymdx)  
[}bedrock.hier.sub.delete](}bedrock.hier.sub.delete)  
