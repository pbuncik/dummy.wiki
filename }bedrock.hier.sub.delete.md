## Description (from remarks)
~~Join the bedrock TM1 community on GitHub https://github.com/cubewise-code/bedrock Ver 4.0~~##  
## Parameters
|Parameter|Data Type|Default|Prompt Text|
|---|:-:|:-:|---|
|`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
|`pDim`|String|``|Optional: dimension name (if blank then ALL dimensions )|
|`pHier`|String|``|Optional: hierarchy name (if blank then ALL hierarchies for the specified dimensions)|
|`pSub`|String|``|Required: filter on elements (delimiter separated list of elements, accepts wildcards)|
|`pDelim`|String|`&`|Optional: delimiter character for element list (required if pEle parameter is used)|
|`pMode`|Numeric|`0`|Required: <=1 destroy subset, 2 delete all elements|
## Full Process Dependencies
[GetProcessName()](GetProcessName())  
