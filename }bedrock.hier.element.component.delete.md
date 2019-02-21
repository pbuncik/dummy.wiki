## Description (from docstring)
   
 This process will delete element from a consolidation in a Hierarchy.  
     
**Note:**     
 Valid dimension name (`pDim`) is mandatory, otherwise the process will abort.  
 Also the dimension must contain both parent (`pParent`) and leaf (`pEle`) elements, otherwise the  process will abort.  
 The process deletes only relation between parent and leaf element, however the leaf element will  remain in the target dimension.  
 Global Variables  Constants ###  LogOutput parameters  Validate Parameters ###  A hierarchy has been passed as dimension. Handle the input error by splitting dim:hier into dimension & hierarchy  Validate dimension  Validate Hierarchy  Validate element  Validate Parent  Check for errors before continuing  Does hierarchy exist?  
 Delete element from the parent of dimension hierarchy ###  End Prolog ###  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pDim`|String||Required: Dimension Name|
  |`pHier`|String||Optional: Hierarchy|
  |`pParent`|String||Required: Parent Name|
  |`pEle`|String||Required: Element Name|
  ## Full Process Dependencies
Process doesn't call any dependencies.  
