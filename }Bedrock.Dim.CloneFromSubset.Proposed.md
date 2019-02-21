## Description (from remarks)
 This process will clone the source dimension  If the target dimension already exists then it will be overwritten  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pSourceDim`|String||Source Dimension|
  |`pTargetDim`|String||Target Dimension|
  |`pSubset`|String||Source Subset|
  |`pAttr`|Numeric|`1`|Include Attributes? ( 0 = don't replicate, 1= replicate attrs and copy non empty values, 2 = replicate attrs and copy all values )|
  |`pUnwind`|Numeric|`0`|0 = Delete all Elements, 1 = Unwind Existing Elements|
  |`pDebug`|Numeric|`0`|Debug Mode|
  ## Full Process Dependencies
[Bedrock.Dim.Hierarchy.Unwind.All](Bedrock.Dim.Hierarchy.Unwind.All)  
