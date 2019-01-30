## Description (from docstring)
This process will clone the source dimension (and all the Hierarchies if `pHier`=1)  
If the target dimension:Hierarchy already exists then it will be overwritten Naturally, a valid source dimension name (`pSrcDim`) is mandatory otherwise the process will abort.  
Also, a valid path (pSrcDir) & valid file name (pSrcFile) are mandatory otherwise the process will abort.  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pSrcDim`|String||Required: Source Dimension|
  |`pTgtDim`|String||Optional: Target Dimension (will default to pSrcDim_clone If blank (or) is same as pSrcDim)|
  |`pHier`|Numeric|`1`|Required: Include all Hierarchies? (Boolean 1=True)|
  |`pAttr`|Numeric|`1`|Required: Include Attributes? (Boolean 1=True)|
  |`pUnwind`|Numeric|`1`|Required: 0 = Delete all Elements, 1 = Unwind Existing Elements, 2 = Do not change Existing Elements|
  ## Full Process Dependencies
[}bedrock.hier.clone](}bedrock.hier.clone)  
[}bedrock.hier.unwind](}bedrock.hier.unwind)  
