## Description (from docstring)
   
 This process will create a static subset in a Hierarchy of target Dimension that consists of  all consolidated orphan elements.  
     
**Note:**     
 Consolidated orphan element is defined as consolidated element without children.  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pDim`|String||Required: Dimension name|
  |`pHier`|String||Optional: Hierarchy name (default if blank = same named hierarchy)|
  |`pSub`|String||Required: Subset name|
  |`pConvertToStatic`|Numeric|`1`|Optional: Boolean: 1 = Convert to Static Subset|
  |`pAlias`|String||Optional: Set Alias for Subset|
  ## Full Process Dependencies
Process doesn't call any dependencies.  
