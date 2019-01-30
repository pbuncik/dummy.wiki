## Description (from docstring)
 This process will unwind `pConsol` in the dimension hierarchy of any children.  
    
**Note:**     
Naturally, a valid source dimension name (`pDim`) is mandatory otherwise the process will abort. Control dimensions are excluded.  
If the target `pConsol` exists in the hierarchy, then it will be overwritten. If blank then 'Total Leaf Elements' will be created.  
A leaf that is a valid member of the hierarchy (`pMemberConsol`) is mandatory, otherwise the process will abort.  
Also, if a hierarchy (`pHier`) is specified, it must be valid, otherwise the process will abort.  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pDim`|String||Required: Dimension|
  |`pHier`|String||Optional: Hierarchy (will default to dimension name if blank)|
  |`pConsol`|String||Optional: Consolidation Name|
  |`pMemberConsol`|String||Required: The element is a member of the consolidation.|
  ## Full Process Dependencies
[}bedrock.hier.unwind](}bedrock.hier.unwind)  
