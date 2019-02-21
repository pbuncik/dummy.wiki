## Description (from remarks)
 This process automatically creates a view that can be used for exporting, copying and zeroing out numbers.  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pCube`|String|`GO_Scorecards`|Cube Name|
  |`pView`|String|`ViewCreate31MAR2018`|Name of the View|
  |`pFilter`|String|`Country!Americas`|Filter: Time^^Time%2013^^Time%2012&&country^^country%Americas^^country%Canada|
  |`pSuppressZero`|Numeric|`1`|Suppress Zero Data (Skip = 1)|
  |`pSuppressConsol`|Numeric|`0`|Suppress Consolidations (Skip = 1)|
  |`pSuppressRules`|Numeric|`1`|Suppress Rules (Skip = 1)|
  |`pDimStartDelim`|String|`&&`|Delimiter for start of Dimension|
  |`pHierStartDelim`|String|`^^`|Delimiter for start of Hierarchy|
  |`pConsolStartDelim`|String|`!`|Delimiter for start of Consolidation|
  |`pEleStartDelim`|String|`%`|Delimiter for start of Leaf Elements|
  ## Full Process Dependencies
Process doesn't call any dependencies.  
