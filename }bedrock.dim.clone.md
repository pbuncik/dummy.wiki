## Description
This process will clone the source dimension and all the Hierarchies  
If the target dimension:Hierarchy already exists then it will be overwritten  
## Parameters
|Parameter|Data Type|Default|Explanation|
|---|:-:|:-:|---|
|pLogOutput|Numeric|0|Optional: write parameters and action summary to server message log (Boolean True = 1)|
|pSrcDim|String||Required: Source Dimension|
|pTgtDim|String||Target Dimension (=pSrcDim_clone If blank (or) is same as pSrcDim)|
|pHier|Numeric|1|Required: Include all Hierarchies? (Boolean 1=True)|
|pAttr|Numeric|1|Required: Include Attributes? (Boolean 1=True)|
|pUnwind|Numeric|1|Required: 0 = Delete all Elements, 1 = Unwind Existing Elements, 2 = Do not change Existing Elements|
