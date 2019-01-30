## Description (from remarks)
This process will create a new Dimension Hierarchy from attribute.  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`1`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pDim`|String||Required: Dimension|
  |`pSrcHier`|String||Optional: Source Hierarchy, If not specified takes the default Hierarchy|
  |`pTgtHier`|String||Optional: Target Hierarchy, If not specified, takes the same name as attribute.|
  |`pAttr`|String||Required: Attribute|
  |`pTopNode`|String||Optional: The name of the Target Hierarchy top element (will default to 'All ' attribute name )|
  |`pPrefix`|String||Optional: Prefix before the attribute value|
  |`pSuffix`|String||Optional: Suffix after the attribute value|
  |`pUnwind`|Numeric|`1`|Optional: Boolean: 1 = True unwind Target hierarchy.|
  ## Full Process Dependencies
[}bedrock.hier.unwind](}bedrock.hier.unwind)  
