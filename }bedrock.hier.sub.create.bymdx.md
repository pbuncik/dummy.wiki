## Description (from remarks)
This process will Create a dynamic subset from an MDX expression that evaluates to a non-empty set in the specified dimension.  
If the MDX does not compile or produces an empty set the process will error.  
If convert to static is true then the MDX subset will be replaced by a static subset.  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pDim`|String||Required: Dimension|
  |`pHier`|String||Optional: Hierarchy|
  |`pSub`|String||Required: Subset|
  |`pMDXExpr`|String||Required: Valid MDX Expression for Specified Dimension|
  |`pConvertToStatic`|Numeric|`1`|Bolean: 1 = True (convert to static subset)|
  ## Full Process Dependencies
[}bedrock.hier.sub.clone](}bedrock.hier.sub.clone)  
