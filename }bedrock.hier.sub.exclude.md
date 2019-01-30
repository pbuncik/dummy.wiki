## Description (from remarks)
This process will remove specified elements from a subset in a Hierarchy If a leaf level element is specified it will be removed If a consolidated element is specified it will be removed as well as its descendants  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pDim`|String||Dimension|
  |`pHier`|String||Hierarchy|
  |`pSub`|String||Subset|
  |`pEle`|String||Elements to be Excluded (Separated by Delimiter, Accepts Wild card)|
  |`pDelim`|String|`&`|Delimiter|
  ## Full Process Dependencies
[}bedrock.hier.sub.clone](}bedrock.hier.sub.clone)  
[}bedrock.hier.sub.create.bymdx](}bedrock.hier.sub.create.bymdx)  
