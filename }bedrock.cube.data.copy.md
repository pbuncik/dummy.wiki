## Description
This TI is designed to copy all data in a given cube  
from one element to another, typically this would be within a  
version dimension but could equally well be used to copy data  
from one product to another or one week to another or on monthly basis.  
## Parameters
|Parameter|Data Type|Default|Explanation|
|---|:-:|:-:|---|
|pLogOutput|Numeric|0|Optional: write parameters and action summary to server message log (Boolean True = 1)|
|pCube|String||REQUIRED: Cube|
|pSrcView|String||OPTIONAL: Temporary view name for source|
|pTgtView|String||OPTIONAL: Temporary view name for target|
|pFilter|String||OPTIONAL: Filter Unmapped Dimensions using format: Year: 2006 + 2007 & Scenario: Actual + Budget etc|
|pEleMapping|String|Version:Actual->Budget & Year:2011->2012 & Month:01->12|REQUIRED: Map source elements to target elements using format Dim1ToCopy:SourceElement->TargetElement & Dim2ToCopy:Source Element->TargetElement etc|
|pMappingDelim|String|->|OPTIONAL: Delimiter between source element and target element in pEleMapping|
|pDimDelim|String|&|REQUIRED: Delimiter for start of Dimension/Element set|
|pEleStartDelim|String|:|REQUIRED: Delimiter for start of element list|
|pEleDelim|String|+|REQUIRED: Delimiter between elements|
|pFactor|String|1|OPTIONAL: Multiply source value by factor (1 keeps the value as is). To modify existing values make the target element the same as the source with pZeroTarget = 0|
|pSuppressRules|Numeric|1|OPTIONAL: Suppress Rules (Skip = 1)|
|pCumulate|Numeric|0|OPTIONAL: 1 = Add source to existing value in target (if zero out target = 0 False). 0 = Replace target with source.|
|pZeroTarget|Numeric|1|OPTIONAL: Zero out Target Element PRIOR to Copy? (Boolean 1=True)|
|pZeroSource|Numeric|0|OPTIOANAL: Zero out Source Element AFTER Copy? (Boolean 1=True)|
|pDestroyTempObj|Numeric|1|OPTIONAL: Delete temporary view and Subset ( 0 = Retain View and Subsets 1 = Delete View and Subsets 2 = Delete View only )|
|pCubeLogging|Numeric|0|OPTIONAL: Cube Logging (0 = No transaction logging, 1 = Logging of transactions)|
