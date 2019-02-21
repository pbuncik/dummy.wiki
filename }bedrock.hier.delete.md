## Description (from docstring)
   
 This process deletes a dimension or hierarchy (or a list thereof).  
     
**Use Case:**    Intended for development/prototyping.  
 1. Clean up unused dimension/hierarchies after Go Live.  
     
**Note:**     
 Naturally, a valid dimension name (`pDim`) is mandatory otherwise the process will abort.  
 If no hierarchy (`pHier`) is specified the dimension will be deleted if not in use by a **regular** cube.  
 If a hierarchy is specified, it must be valid otherwise the process will abort.  
 Global Variables  Constants ###  LogOutput parameters  Validate Parameters ###  Check for errors before continuing  Dimension delete if `pHier` is blank  Check if dimension is part of a cube  Destroy dimension if not used  End Prolog ###  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pDim`|String||Required: Dimension|
  |`pHier`|String||Optional: Hierarchy (entire dimension deleted if = *)|
  ## Full Process Dependencies
Process doesn't call any dependencies.  
