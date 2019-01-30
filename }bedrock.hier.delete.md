## Description (from docstring)
 This process will delete existing hierarchy from a dimension.  
    
**Note:**     
Valid dimension name (`pDim`) is mandatory, otherwise the process will abort.  
If a source hierarchy name (`pHier`) is specified, it needs to be valid, otherwise the process will abort.  
    
**:warning:Caution:** - Target hierarchy cannot be `Leaves`.  
- If `pHier` is not specified, the process will attempt to destroy the dimension itself! In this case the dimension must not be used in any cube.  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pDim`|String||Required: Dimension|
  |`pHier`|String||Optional: Hierarchy (entire dimension deleted if left blank)|
  ## Full Process Dependencies
Process doesn't call any dependencies.  
