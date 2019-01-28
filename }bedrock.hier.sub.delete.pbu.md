## Description
## Parameters
|Parameter|Data Type|Default|Explanation|
|---|:-:|:-:|---|
|pLogOutput|Numeric|0|Optional: write parameters and action summary to server message log (Boolean True = 1)|
|pDim|String||Optional: dimension name (if blank then ALL dimensions )|
|pHier|String||Optional: hierarchy name (if blank then default hierarchy for the specified dimension)|
|pSub|String||Required: filter on subsets (delimiter separated list of subsets, accepts wildcards)|
|pDelim|String|&|Optional: delimiter character for subset list (required if pEle parameter is used)|
|pMode|Numeric|0|Required: <=1 destroy subset, 2 delete all elements|
