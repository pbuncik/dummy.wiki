## Description
This process deletes a view and all subsets that have the same name  
## Parameters
|Parameter|Data Type|Default|Explanation|
|---|:-:|:-:|---|
|pLogOutput|Numeric|0|Optional: write parameters and action summary to server message log (Boolean True = 1)|
|pCube|String||Required: Cube Name|
|pView|String||Required: View Name (will default to pSubset if left blank)|
|pSub|String||Required: Subset Name (will default to pView if left blank)|
|pMode|Numeric|1|Required: Delete temporary view and Subset (1 = Delete View and Subsets 2 = Delete View only )|
