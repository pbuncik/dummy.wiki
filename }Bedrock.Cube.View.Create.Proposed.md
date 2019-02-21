## Description (from remarks)
 By default it is ':'  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pCube`|String||Cube Name|
  |`pView`|String||Name of the View|
  |`pFilter`|String||Filter: Year: 2006 + 2007 & Scenario: Actual + Budget & Organization: North America Operations|
  |`pSuppressZero`|Numeric|`1`|Suppress Zero Data (Skip = 1)|
  |`pSuppressConsol`|Numeric|`1`|Suppress Consolidations (Skip = 1)|
  |`pSuppressRules`|Numeric|`1`|Suppress Rules (Skip = 1)|
  |`pDimensionDelim`|String|`&`|Delimiter for start of Dimension/Element set|
  |`pElementStartDelim`|String|`:`|Delimiter for start of element list|
  |`pElementDelim`|String|`+`|Delimiter between elements|
  |`pDebug`|Numeric|`0`|Debug: 0|
  |`pStrict`|Numeric|`0`||
  ## Full Process Dependencies
[Bedrock.Cube.ViewAndSubsets.Delete](Bedrock.Cube.ViewAndSubsets.Delete)  
[Bedrock.Dim.Sub.Clone](Bedrock.Dim.Sub.Clone)  
[}Bedrock.Dim.Sub.Create.ByMDX.Proposed](}Bedrock.Dim.Sub.Create.ByMDX.Proposed)  
[}Bedrock.Dim.Sub.Replicate.ByMDX.Proposed](}Bedrock.Dim.Sub.Replicate.ByMDX.Proposed)  
