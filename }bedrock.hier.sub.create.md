## Description (from remarks)
Start Prolog ###  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pDim`|String||Required: dimension name|
  |`pHier`|String||Optional: hierarchy name (default if blank = same named hierarchy)|
  |`pSub`|String||Required: Subset name|
  |`pConsol`|String||Optional: Elements within Consolidated Element (Blank Equals All)|
  |`pAttr`|String||Optional: Attribute (Blank Equals All)|
  |`pAttrValue`|String||Optional: Attribute Value|
  |`pLevelFrom`|Numeric|`0`|Optional: From Element Level|
  |`pLevelTo`|Numeric|`0`|Optional: To Element Level|
  |`pExclusions`|String||Optional: Elements to Exclude From Subset (Separated by Delimiter, Accepts Wild card)|
  |`pDelim`|String|`&`|Optional: Delimiter character|
  |`pAddToSubset`|Numeric|`0`|Optional: Add to Subset if it Already Exists (0=No 1=Yes)|
  |`pAlias`|String||Optional: Set Alias for Subset|
  |`pTemp`|Numeric|`0`|Optional: Make Subset Temporary (1=Temporary)|
  ## Full Process Dependencies
[}bedrock.hier.sub.clone](}bedrock.hier.sub.clone)  
[}bedrock.hier.sub.create.bymdx](}bedrock.hier.sub.create.bymdx)  
[}bedrock.hier.sub.exclude](}bedrock.hier.sub.exclude)  
