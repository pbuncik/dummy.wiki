## Description (from remarks)
This process will create a static subset based on a list of supplied elements  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pDim`|String||Dimension|
  |`pHier`|String||Hierarchy|
  |`pSub`|String||Subset|
  |`pEle`|String||Elements Separated by Delimiter|
  |`pDelim`|String||Delimiter|
  |`pAddToSubset`|Numeric|`0`|Add to an existing Subset (Boolean: 1=True)|
  |`pAlias`|String||Assign an alias to the subset|
  ## Full Process Dependencies
[}bedrock.hier.sub.clone](}bedrock.hier.sub.clone)  
[}bedrock.hier.sub.create](}bedrock.hier.sub.create)  
[}bedrock.hier.sub.create.bymdx](}bedrock.hier.sub.create.bymdx)  
[}bedrock.hier.sub.exclude](}bedrock.hier.sub.exclude)  
