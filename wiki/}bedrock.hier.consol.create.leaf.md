## Description
 Start Prolog ###  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pDim`|String||Required: Dimension|
  |`pHier`|String||Optional: Hierarchy (will default to dimension name if blank)|
  |`pConsol`|String||Consolidation Name|
  |`pMemberConsol`|String||The element is a member of the consolidation.|
  ## Full Process Dependencies
  
|Process|ExecuteProcess|RunProcess|
  |---|:-:|:-:|
  |}bedrock.hier.unwind.consolidation|Y|N|
  ## Full Cube Dependencies
Process doesn't have any cube dependencies.  
