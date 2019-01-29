## Description (from remarks)
~~Join the bedrock TM1 community on GitHub https://github.com/cubewise-code/bedrock Ver 4.0~~##  
## Parameters
|Parameter|Data Type|Default|Prompt Text|
|---|:-:|:-:|---|
|`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
|`pDim`|String|``|Optional: Dimension name or list? (accepts wildcards). Will process ALL if left blank|
|`pHier`|String|``|Optional: Hierarchy name or list? (accepts wildcards). Will process ALL if left blank|
|`pFirst`|Numeric|`1`|Optional: 0 = Ignore 1st character requirements, 1 = Validate 1st character more stringently than other characters (e.g. for MDX no "+" as 1st character)|
|`pDelim`|String|`&`|Optional: Delimiter for dimension list (If blank or not passed then "&" will be used as default list delimiter)|
## Full Process Dependencies
Process doesn't call any dependencies.  
