## Description (from remarks)
This process will create new element in a dimension Hierarchy  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pDim`|String||Required: dimension name|
  |`pHier`|String||Optional: hierarchy (default value same named hierarchy as dimension)|
  |`pEle`|String||Required: element name|
  |`pEleType`|String|`N`|Optional: element type N S C (default value N)|
  |`pInsertionPoint`|String||Optional: insertion point (default value blank)|
  |`pDelim`|String|`&`|Required: delimiter character for element list. Defaults to & if blank|
  ## Full Process Dependencies
Process doesn't call any dependencies.  
