## Description (from docstring)
   
 This process will create a static subset in a Hierarchy of target Dimension that consists of  all orphan elements.  
     
**Note:**     
 Orphan element is defined as:  
 - Consolidated element without children.  
 - Leaf element without parent.  
 Global Variables  Constants ###  LogOutput parameters  Validate Parameters ###  A hierarchy has been passed as dimension. Handle the input error by splitting dim:hier into dimension & hierarchy  Validate dimension  Validate Hierarchy  Create Subsets ###  Populate subsets ###  N element with no parents  C element with no children  Tidy up ###  If no orphans then destroy empty subsets  End Prolog ###  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pDim`|String||Required: Dimension name|
  |`pHier`|String||Optional: Hierarchy name (default if blank = same named hierarchy)|
  ## Full Process Dependencies
Process doesn't call any dependencies.  
