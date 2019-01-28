## Description
This process selects the cube and adds new dimension.  
When data needs to be kept then identify the element in new dimension,  
where to store the data.  
Rule can be kept as backup file only or reloaded back.  
## Parameters
|Parameter|Data Type|Default|Explanation|
|---|:-:|:-:|---|
|pLogOutput|Numeric|0|Optional: write parameters and action summary to server message log (Boolean True = 1)|
|pCube|String||Required: Cube name|
|pDim|String||Required: Dimension to be added|
|pEle|String||Required if IncludeData flag =1: Element of new dimension where to store data|
|pDimIndex|Numeric|1|Required: Dimension number of the new dimension in the cube|
|pIncludeData|Numeric|1|If 1 then data is kept (copied through clone cube)|
|pIncludeRules|Numeric|2|Unload and reload the rule (0 = do not keep the rule, 1 = unload the rule, 2 = unload the rule and reload on new cube)|
|pCtrlObj|Numeric|0|Allow overwrite control cubes|
|pDestroyTempObj|Numeric|1|Delete the clone cube (1 = delete, 0 = not delete)|
