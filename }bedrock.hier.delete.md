## Description (from docstring)
 This process will delete existing hierarchy from a dimension.  
    
**Note:**     
Valid dimension name (`pDim`) and hierarchy (`pHier`) are mandatory, otherwise the process will abort. Also the dimension must not be used by any cube.  
If a source hierarchy name (pSrcHier) is specified, it needs to be valid, otherwise the process will abort.  
Warning: Target hierarchy cannot be `Leaves`.  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pDim`|String||Required: Dimension|
  |`pHier`|String||Optional: Hierarchy (entire dimension deleted if left blank)|
  ## Full Process Dependencies
Process doesn't call any dependencies.  
