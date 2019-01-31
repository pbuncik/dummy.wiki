## Description (from docstring)
Global Variables Constants ### LogOutput parameters Validate Parameters ### Check for errors before continuing Dimension delete if `pHier` is blank Check if dimension is part of a cube Destroy dimension if not used End Prolog ###  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pDim`|String||Required: Dimension|
  |`pHier`|String||Optional: Hierarchy (entire dimension deleted if left blank)|
  ## Full Process Dependencies
Process doesn't call any dependencies.  
