## Description (from docstring)
 This process will delete specified or all consolidations in the target dimension hierarchy. When deleting specified consolidations only, parameter `pEle` must contain delimited list of consolidations to delete.  
    
**Note:**     
Valid dimension name (`pDim`) is mandatory otherwise the process will abort. Control dimensions are excluded.  
Also, if a hierarchy (`pHier`) is specified, it must be valid, otherwise the process will abort.  
    
**:warning:Caution:** Target hierarchy (`pHier`) cannot be `Leaves`.  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pDim`|String||Required: dimension name|
  |`pHier`|String||Optional: hierarchy name (if blank then same named hierarchy as dimension is assumed)|
  |`pEle`|String||Optional: filter on elements (delimiter separated list of elements, accepts wildcards (if blank or ALL then all the consolidation elements get deleted))|
  |`pDelim`|String|`&`|Optional: delimiter character for element list (required if pEle parameter is used)|
  ## Full Process Dependencies
[}bedrock.hier.sub.clone](}bedrock.hier.sub.clone)  
[}bedrock.hier.sub.create.bymdx](}bedrock.hier.sub.create.bymdx)  
[}bedrock.hier.sub.delete](}bedrock.hier.sub.delete)  
