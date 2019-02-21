## Description (from remarks)
 Process will prepare static MDX subset based on source dimension and then it will replicate it in target dimension statically  Strict mode checks if element from source subset exists in target dimension  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pSourceDim`|String||Source dimension to query by MDX|
  |`pTargetDim`|String||Target dimension to replicate MDX semi-dynamic subset statically|
  |`pMDXExpr`|String||MDX expression to create Source dimension semi-dynamic subset|
  |`pAttr`|String||Name of alias or attribute existing in source dimension to be used as element names in subset replication|
  |`pSubset`|String||Subset name (empty = return subset name). Same name is used for both source and target dimensions.|
  |`pAddToSubset`|Numeric|`0`|Add to an existing Subset in Target dimension (Boolean: 1=True)|
  |`pStrict`|Numeric|`1`|Strict checks of elements existence between Source and Target dimensions|
  |`pKeepSourceSubset`|Numeric|`0`|Keep source dimension subset in place|
  |`pDebug`|Numeric|`0`|pDebug|
  ## Full Process Dependencies
[Bedrock.Dim.Sub.Clone](Bedrock.Dim.Sub.Clone)  
[}Bedrock.Dim.Sub.Create.ByMDX.Proposed](}Bedrock.Dim.Sub.Create.ByMDX.Proposed)  
