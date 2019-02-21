## Description (from docstring)
   
 This process creates static subsets named "All level <nn>" for the specified for all consolidation  levels in a Hierarchy of a Dimension.  
     
**Note:**     
 Option to sort subset is available only for sorting per element principal names.  
     
**:warning:Caution:** Target hierarchy cannot be `Leaves`.  
 Global Variables  Constants ###  LogOutput parameters  Validate Parameters ###  A hierarchy has been passed as dimension. Handle the input error by splitting dim:hier into dimension & hierarchy  Validate dimension  Validate Hierarchy  Validate Alias  Build Subset ###  Loop through the levels of the dimension.  
 Need to destroy the subset because the subset may change from a MDX subset to a Static Subset.  
 Generate MDX  Build Subset for the level.  
 Convert the subset to a static subset  Assign Alias to subset  End Prolog ###  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pDim`|String||Required: Dimension name|
  |`pHier`|String||Optional: Hierarchy name (default if blank = same named hierarchy)|
  |`pSort`|Numeric|`0`|Optional: Sort the Subset|
  |`pConvertStatic`|Numeric|`1`|Optional: Convert the Subset to Static|
  |`pAlias`|String||Optional: Set Alias for Subset|
  ## Full Process Dependencies
Process doesn't call any dependencies.  
