## Description (from remarks)
 This process will clone the source dimension based on MDX expression supplied.  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pSourceDim`|String||Source Dimension|
  |`pTargetDim`|String||Target Dimension|
  |`pMDXExpr`|String||Valid MDX Expression for Specified Dimension|
  |`pAttr`|Numeric|`1`|Include Attributes? ( 0 = don't replicate, 1= replicate attrs and copy non empty values, 2 = replicate attrs and copy all values )|
  |`pUnwind`|Numeric|`0`|0 = Delete all Elements, 1 = Unwind Existing Elements, 2 = Do not change Existing Elements|
  |`pDebug`|Numeric|`0`|Debug Mode|
  ## Full Process Dependencies
[Bedrock.Dim.Hierarchy.Unwind.All](Bedrock.Dim.Hierarchy.Unwind.All)  
[}Bedrock.Dim.CloneFromSubset.Proposed](}Bedrock.Dim.CloneFromSubset.Proposed)  
