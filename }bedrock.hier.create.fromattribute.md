## Description (from docstring)
 This process will create a new dimension hierarchy from attribute values.  
    
**Note:**     
Valid dimension name (pSrcDim) and attribute name (`pAttr`) are mandatory, otherwise the process will abort.  
Empty     
**:warning:Caution:** It is assumed each element exists ONLY ONCE within the hierarchy. This should hold true except in exceptional circumstances.  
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
