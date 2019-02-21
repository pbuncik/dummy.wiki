## Description (from remarks)
 This process will create a dynamic subset from an MDX expression  that evaluates to a non-empty set in the specified dimension.  
 If the MDX does not compile or produces an empty set the process will error.  
 If convert to static is true then the MDX subset will be replaced by a static subset.  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pDimension`|String||Dimension|
  |`pHierarchy`|String||Name of hierarchy, empty for primary hierarchy|
  |`pSubset`|String||Subset|
  |`pMDXExpr`|String||Valid MDX Expression for Specified Dimension|
  |`pConvertToStatic`|Numeric|`1`|Bolean: 1 = True (convert to static subset)|
  |`pDebug`|Numeric|`0`|Debug Mode|
  ## Full Process Dependencies
[Bedrock.Dim.Sub.Clone](Bedrock.Dim.Sub.Clone)  
