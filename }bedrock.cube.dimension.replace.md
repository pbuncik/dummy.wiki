## Description
This process selects the cube and replaces  
the source dimensions from a specified target dimensions.  
This process should only be run on an EMPTY cube or a cube that  
has already had all data exported to a text file  
## Parameters
|Parameter|Data Type|Default|Explanation|
|---|:-:|:-:|---|
|pLogOutput|Numeric|1|Optional: write parameters and action summary to server message log (Boolean True = 1)|
|pCube|String|Retail2|Required: Cube|
|pSrcDim|String|YN|Required: Dimension to be replaced|
|pTgtDim|String|YesNo|Required: Replacement Dimension|
|pIncludeData|Numeric|1|Require: If 1 then data is kept (copied through clone cube)|
|pEle|String|No|Required if pIncludeData =1: Element in target dimension to load data to|
|pIncludeRules|Numeric|0|Unload and reload the rule (0 = do not keep the rule, 1 = unload the rule, 2 = unload the rule and reload on new cube)|
|pCtrlObj|Numeric|0|Allow overwrite control cubes|
|pDestroyTempObj|Numeric|1|Delete the clone cube (1 = delete, 0 = not delete)|
