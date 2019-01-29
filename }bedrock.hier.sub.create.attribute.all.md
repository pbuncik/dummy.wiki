## Description (from remarks)
~~Join the bedrock TM1 community on GitHub https://github.com/cubewise-code/bedrock Ver 4.0~~##  
## Parameters
|Parameter|Data Type|Default|Prompt Text|
|---|:-:|:-:|---|
|`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
|`pDim`|String|``|Dimension|
|`pHier`|String|``|Hierarchy|
|`pSub`|String|``|Subset Name|
|`pAttr`|String|``|Dimension Attribute|
|`pAttrValue`|String|``|Dimension Attribute Value|
|`pAddToSubset`|Numeric|`0`|Add to an existing Subset (Boolean: 1=True)|
|`pExclusions`|String|``|Elements to Exclude From Subset (Separated by Delimiter, Accepts Wild card)|
|`pDelim`|String|`&`|Delimiter|
|`pAlias`|String|``|Assign an alias to a subset|
## Full Process Dependencies
[}bedrock.hier.sub.clone](}bedrock.hier.sub.clone)  
[}bedrock.hier.sub.create](}bedrock.hier.sub.create)  
[}bedrock.hier.sub.create.bymdx](}bedrock.hier.sub.create.bymdx)  
[}bedrock.hier.sub.exclude](}bedrock.hier.sub.exclude)  
