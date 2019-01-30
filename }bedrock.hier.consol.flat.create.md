## Description (from docstring)
 This process will add consolidated element `pTargetParent` in the dimension hierarchy. If source parent element (`pSourceParent`) is defined then all its leaf elements will be copied to target parent element consolidation. Otherwise all leaf elements in the dimension hierarchy will be added into target parent element consolidation.  
    
**Note:**     
Valid source dimension name (`pDim`), hierarchy (`pHier`) and taget parent element (`pTargetParent`)  
are mandatory otherwise the process will abort.  
Weight of all added elements into target parent consolidation will be assigned accoring to `pWeight` parameter value.  
    
**:warning:Caution:** If the target pConsol exists in the hierarchy, then it will be overwritten.  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pDim`|String||Required: Dimension|
  |`pHier`|String||Optional: Hierarchy (will default to dimension name if blank)|
  |`pSourceParent`|String||Optional: Source consolidated element name|
  |`pTargetParent`|String||Required: Target consolidated element name|
  |`pWeight`|Numeric|`1`|Optional: Component Weight|
  ## Full Process Dependencies
[}bedrock.hier.unwind](}bedrock.hier.unwind)  
