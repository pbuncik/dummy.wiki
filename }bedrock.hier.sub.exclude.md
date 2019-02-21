## Description (from docstring)
   
 This process will remove specified elements from a subset in a Hierarchy of target Dimension.  
 Wildcard characters `*`and `?` are accepted in list of elements to be excluded.  
     
**Note:**     
 - If a leaf level element is specified, it will be removed on its own.  
 - If a consolidated element is specified it will be removed as well as its descendants.  
     
**:warning:Caution:** Target hierarchy cannot be `Leaves`.  
 Global Variables  Constants ###  LogOutput parameters  Validate Parameters ###  A hierarchy has been passed as dimension. Handle the input error by splitting dim:hier into dimension & hierarchy  Validate dimension  Validate Hierarchy  Validate subset  Validate Elements  Validate delimiter  Process Elements ###  Check that Element is present in the dimension  Work through subset and remove Element  If Element is found or a descendant of the Element is found the remove from subset  Wildcard search string  Delete Element from main subset  If Element is found or a descendant of the Element is found the remove from subset   End Prolog ###  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pDim`|String||Required: Dimension name|
  |`pHier`|String||Optional: Hierarchy name (default if blank = same named hierarchy)|
  |`pSub`|String||Required: Subset name|
  |`pExclusions`|String||Optional: Elements to Exclude From Subset (Separated by Delimiter, Accepts Wild card)|
  |`pDelim`|String|`&`|Optional: Delimiter character|
  ## Full Process Dependencies
[}bedrock.hier.sub.clone](}bedrock.hier.sub.clone)  
[}bedrock.hier.sub.create.bymdx](}bedrock.hier.sub.create.bymdx)  
