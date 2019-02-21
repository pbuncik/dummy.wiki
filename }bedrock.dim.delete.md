## Description (from docstring)
   
 This process deletes a dimension or list of dimensions.  
     
**Use Case:**    Intended for development/prototyping.  
 1. Clean up unused dimensions after Go Live.  
     
**Note:**     
 Naturally, a valid dimension name (`pDim`) or list thereof is mandatory otherwise the process will abort.  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pDim`|String||Required: Dimension (Delimited list & wildcards (*) acceptable)|
  |`pDelim`|String|`&`|Required: delimiter character for attribute list. (Defaults to & if blank)|
  ## Full Process Dependencies
Process doesn't call any dependencies.  
