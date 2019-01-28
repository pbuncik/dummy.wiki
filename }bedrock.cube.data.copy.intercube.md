## Description
This is the process used to copy to a different cube  
## Parameters
|Parameter|Data Type|Default|Explanation|
|---|:-:|:-:|---|
|pLogOutput|Numeric|0|Optional: write parameters and action summary to server message log (Boolean True = 1)|
|pSrcCube|String|Source|REQUIRED: Cube data is being copied from|
|pFilter|String|State: Victoria + Queensland & Source Measure: Revenue|OPTIONAL: Filter on source cube in format Year: 2006 + 2007 & Scenario: Actual + Budget. Blank for whole cube|
|pTgtCube|String|Target|REQUIRED: Name of cube to copy the values to|
|pMappingToNewDims|String|Company: ACME|REQUIRED IF TARGET HAS DIMS NOT IN SOURCE: DimX:InputElementForDimX & DimY:InputElementForDimY (specify an N level element for each new dim)|
|pSuppressConsol|Numeric|1|OPTIONAL: Suppress Consolidations (Skip = 1) Only use 0 for strings|
|pSuppressRules|Numeric|1|OPTIONAL: Suppress Rules (Skip = 1)|
|pZeroTarget|Numeric|1|OPTIONAL: Zero out Target Element PRIOR to Copy? (Boolean 1=True) Clears combination of pFilter and pMappingToNewDims|
|pZeroSource|Numeric|0|OPTIONAL: Zero out Source Element AFTER Copy? (Boolean 1=True). If pFilter is blank the whole source cube is cleared!|
|pFactor|String|1|OPTIONAL: Multiply source value by factor (1 keeps the value as is). To modify existing values make the target element the same as the source with pZeroTarget = 0|
|pDimDelim|String|&|OPTIONAL. Delimiter for start of Dimension/Element set|
|pEleStartDelim|String|:|OPTIONAL: Delimiter for start of element list|
|pEleDelim|String|+|OPTIONAL: Delimiter between elements|
|pDestroyTempObj|Numeric|1|OPTIONAL: Delete temporary view and Subset ( 0 = Retain View and Subsets 1 = Delete View and Subsets 2 = Delete View only )|
|pCubeLogging|Numeric|0|OPTIONAL: Cube Logging (0 = No transaction logging, 1 = Logging of transactions)|
