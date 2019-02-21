## Description (from docstring)
   
 This process will create a static subset in a Hierarchy of target Dimension that consists of  all consolidated orphan elements.  
     
**Note:**     
 Consolidated orphan element is defined as consolidated element without children.  
Global Variables  Constants ###  Validate Parameters ###  A hierarchy has been passed as dimension. Handle the input error by splitting dim:hier into dimension & hierarchy  Validate dimension  Validate Hierarchy  Create by MDX would return empty set and fail so need to abort here  Validate subset  Validate Alias  MDX for creating subset ###  Create Subset ###  For a dynamic subset, the original subset MUST be destroyed first or the MDX will fail  For a static subset the subset does not need to be destroyed but its elements need to be deleted first  Create a temporary MDX subset for processing  It is unlikely that the subset already exists due to the random number in the subset name  However, it the SubsetDestroy is included in case the same random number is generated  Transfer the elements from the MDX subset to the static subset  Set Alias ##  End Prolog ###  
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
