## Description (from remarks)
This process will delete all elements in the target dimension Global Variables  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pDim`|String||Required: dimension name|
  |`pHier`|String||Optional: hierarchy name (if blank then same named hierarchy as dimension is assumed)|
  |`pEle`|String||Optional: filter on elements (delimiter separated list f elements, accepts wildcards (if blank or ALL then all the consolidation elements get deleted))|
  |`pDelim`|String|`&`|Optional: delimiter character for element list (required if pEle parameter is used)|
  ## Full Process Dependencies
[GetProcessName()](GetProcessName())  
[}bedrock.hier.sub.clone](}bedrock.hier.sub.clone)  
[}bedrock.hier.sub.create.bymdx](}bedrock.hier.sub.create.bymdx)  
[}bedrock.hier.sub.delete](}bedrock.hier.sub.delete)  
