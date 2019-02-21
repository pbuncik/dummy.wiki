## Description (from docstring)
 This process will remove all children from a specific target consolidation (`pConsol`) in a Hierarchy  in target Dimension. If recursive (`pRecursive`=1), it will also unwind all consolidations that are  children of the target regardless of depth.  
     
**Note:**     
 Valid source dimension name (`pDim`) is mandatory otherwise the process will abort.  
 A blank `pHier` parameter will process the default hierarchy (i.e. of the same name as the dimension).  
 A blank `pConsol` parameter will process ALL C level items in the given hierarchy (`pHier`).  
     
**:warning:Caution:** If consolidations are also used in unrelated consolidations and recursive is selected this  will result in orphan consolidations in the other hierarchies.  
Global Variables  Constants ###  LogOutput parameters  Validate Parameters ###  A hierarchy has been passed as dimension. Handle the input error by splitting dim:hier into dimension & hierarchy  Validate Source dimension  Validate consol  Check for errors before continuing  Turn-off Logging in the Attribute cube  Set Descendent attribute value  Remove direct children from the target consol ###  Unwind direct children of target hierarchy only  Assign data source ###  Assign Data Source  No data source, straight to Epilog  End Prolog ###  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pDim`|String||Required: Target Dimension|
  |`pHier`|String||Optional: Target Hierarchy (will use default is left blank)|
  |`pConsol`|String||Optional: Target Consolidation (blank will unwind ALL)|
  |`pRecursive`|Numeric|`0`|Required: Boolean: 1 = True (break from node down not just direct children)|
  ## Full Process Dependencies
Process doesn't call any dependencies.  
