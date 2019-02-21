## Description (from docstring)
   
 This process will create a new dimension hierarchy from attribute values.  
     
**Note:**     
 Valid dimension name (`pDim`) and attribute name (`pAttr`) are mandatory, otherwise the  process will abort.  
     
**:warning:Caution:** It is assumed each element exists __only once__ within the hierarchy. This should hold true except in exceptional circumstances.  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`1`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pDim`|String|`Cost Centre`|Required: Dimension|
  |`pSrcHier`|String||Optional: Source Hierarchy, If not specified takes the default Hierarchy|
  |`pTgtHier`|String||Optional: Target Hierarchy, If not specified, takes the same name as attribute.|
  |`pAttr`|String|`Finance`|Required: Attribute|
  |`pTopNode`|String|`Total Finance`|Optional: The name of the Target Hierarchy top element (will default to 'All ' attribute name )|
  |`pPrefix`|String||Optional: Prefix before the attribute value|
  |`pSuffix`|String|`( Finance )`|Optional: Suffix after the attribute value|
  |`pUnwind`|Numeric|`1`|Optional: Boolean: 1 = True unwind Target hierarchy.|
  ## Full Process Dependencies
[}bedrock.hier.sub.delete](}bedrock.hier.sub.delete)  
[}bedrock.hier.unwind](}bedrock.hier.unwind)  
