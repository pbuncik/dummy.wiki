## Description (from docstring)
Global Variables Constants ### LogOutput parameters Validate Parameters ### Validate dimension Check for errors before continuing Create target dimension ### Do nothing; Set the target Sort Order ### Build Source Subset ### Assign Data Source ### Replicate Attributes ###     
**Note:**    DType on Attr dim returns "AS", "AN" or "AA" need to strip off leading "A" End Prolog ###  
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
