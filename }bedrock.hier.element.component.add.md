## Description (from docstring)
   
 This process will add element into a consolidation in a Hierarchy.  
     
**Note:**     
 Valid dimension name (`pDim`) is mandatory, otherwise the process will abort.  
 Also the dimension must contain both parent (`pParent`) and leaf (`pEle`) elements, otherwise the  process will abort.  
 Global Variables  Constants ###  LogOutput parameters  Validate Parameters ###  A hierarchy has been passed as dimension. Handle the input error by splitting dim:hier into dimension & hierarchy  Validate dimension  Validate Hierarchy  Validate element  Validate Parent  Check for errors before continuing  Does hierarchy exist?  
 Add the element component to the dimension ###  End Prolog ###  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pDim`|String||Required: Dimension Name|
  |`pHier`|String||Optional: Hierarchy (if blank then same as dimension name)|
  |`pParent`|String||Required: Parent Name|
  |`pEle`|String||Required: Element Name|
  |`pWeight`|Numeric|`1`|Optional: Component Weight|
  ## Full Process Dependencies
Process doesn't call any dependencies.  
