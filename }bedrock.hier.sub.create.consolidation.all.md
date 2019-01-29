## Description (from remarks)
~~Join the bedrock TM1 community on GitHub https://github.com/cubewise-code/bedrock Ver 4.0~~##  
## Parameters
|Parameter|Data Type|Default|Prompt Text|
|---|:-:|:-:|---|
|`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
|`pDim`|String|``|Required: Dimension|
|`pHier`|String|``|Optional: Hierarchy (default if blank = same named hierarchy)|
|`pSub`|String|``|Required: Subset|
|`pConsol`|String|``|Optional: Consolidated Element  (Blank Equals All)|
|`pAddToSubset`|Numeric|`0`|Optional: Add to an existing Subset (Boolean: 1=True)|
|`pExclusions`|String|``|Optional: Excluded Elements|
|`pDelim`|String|`&`|Optional: Delimiter|
|`pAlias`|String|``|Optional: Assign an Alias to the Subset|
## Full Process Dependencies
[}bedrock.hier.sub.clone](}bedrock.hier.sub.clone)  
[}bedrock.hier.sub.create](}bedrock.hier.sub.create)  
[}bedrock.hier.sub.create.bymdx](}bedrock.hier.sub.create.bymdx)  
[}bedrock.hier.sub.exclude](}bedrock.hier.sub.exclude)  
