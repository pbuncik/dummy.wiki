## Description
This process will remove all children from a specific target consolidation in the target dimension:Hierarchy  
If recursive will also unwind all consolidations that are children of the target regardless of depth  
## Parameters
|Parameter|Data Type|Default|Explanation|
|---|:-:|:-:|---|
|pLogOutput|Numeric|0|Optional: write parameters and action summary to server message log (Boolean True = 1)|
|pDim|String||Required: Target Dimension|
|pHier|String||Optional: Target Hierarchy (will use default is left blank)|
|pConsol|String||Optional: Target Consolidation (blank will unwind ALL)|
|pRecursive|Numeric|1|Required: Boolean: 1 = True (break from node down not just direct children)|
