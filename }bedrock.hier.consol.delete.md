## Description
This process will delete all consolidations in the target dimension hierarchy  
## Parameters
|Parameter|Data Type|Default|Explanation|
|---|:-:|:-:|---|
|pLogOutput|Numeric|0|Optional: write parameters and action summary to server message log (Boolean True = 1)|
|pDim|String||Required: dimension name|
|pHier|String||Optional: hierarchy name (if blank then same named hierarchy as dimension is assumed)|
|pEle|String||Optional: filter on elements (delimiter separated list of elements, accepts wildcards (if blank or ALL then all the consolidation elements get deleted))|
|pDelim|String|&|Optional: delimiter character for element list (required if pEle parameter is used)|
