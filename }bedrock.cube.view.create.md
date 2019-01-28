## Description
This process automatically creates a view that can be used for exporting, copying and zeroing out numbers.  
## Parameters
|Parameter|Data Type|Default|Explanation|
|---|:-:|:-:|---|
|pLogOutput|Numeric|1|Optional: write parameters and action summary to server message log (Boolean True = 1)|
|pCube|String||Required: Cube Name|
|pView|String||Required: Name of the View|
|pFilter|String||Optional: Filter: Year: 2006 + 2007 & Scenario: Actual + Budget & Organization: North America Operations|
|pSuppressZero|Numeric|1|Optional: Suppress Zero Data (Skip = 1)|
|pSuppressConsol|Numeric|1|Optional: Suppress Consolidations (Skip = 1)|
|pSuppressRules|Numeric|1|Optional: Suppress Rules (Skip = 1)|
|pDimDelim|String|&|Required: Delimiter for start of Dimension/Element set|
|pEleStartDelim|String|:|Required: Delimiter for start of element list|
|pEleDelim|String|+|Required: Delimiter between elements|
