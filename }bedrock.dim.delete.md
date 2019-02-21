## Description (from docstring)
   
 This process deletes a dimension or list of dimensions.  
     
**Use Case:**    Intended for development/prototyping.  
 1. Clean up unused dimensions after Go Live.  
     
**Note:**     
 Naturally, a valid dimension name (`pDim`) or list thereof is mandatory otherwise the process will abort.  
 Global Variables  Constants ###  LogOutput parameters  Validate Parameters ###  Check for errors before continuing  Dimension delete  Loop through dimensions in `pDim`  Get 1st dimension  Extract 1st dimension > sDim  Check if sDim has wildcard  check if dim is used in a cube  Delete if it exists and is not being used in a cube  Create subset of dimensions using Wildcard to loop through dimensions in `pDim` with wildcard  If a delimited list of dim names includes wildcards then we may have to re-use the subset multiple times  temp subset, therefore no need to destroy in epilog  Loop through dimensions in subset created based on wildcard  check if dim is used in a cube  Delete if it exists and is not being used in a cube  End Prolog ###  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pDim`|String||Required: Dimension (Delimited list & wildcards (*) acceptable)|
  |`pDelim`|String|`&`|Required: delimiter character for attribute list. (Defaults to & if blank)|
  ## Full Process Dependencies
Process doesn't call any dependencies.  
