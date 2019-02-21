## Description (from docstring)
   
 This process can insert one or more attributes in one or more specified dimensions.  
     
**Use Case:**    Intended for development/prototyping.  
 1. Add multiple dimension attributes.  
     
**Note:**     
 Delimited lists and/or wild card(*) are acceptable for `pDim` & `pAttr`.  
 Naturally, valid dimension name(s) (`pDim`) are mandatory otherwise the process will abort.  
 Known limitation: This process can insert multiple attributes to multiple dimensions but only for a single attribute type.  
 Global Variables  Constants ###  LogOutput parameters  Validate Parameters ###  Validate dimension  Validate attribute  Validate attribute type  Validate previous attribute  If blank delimiter specified then convert to default  Check for errors before continuing  Loop through dimensions in `pDim` and attributes in `pAttr`  Get 1st dimension  Extract 1st dimension > sDim  Check if sDim has wildcard  Validate dimension  Loop through attributes in `pAttr`  Check to see if attribute already exists.  
 Create subset using Wildcard to loop through dimensions in `pDim` with wildcard  If a delimited list of attr names includes wildcards then we may have to re-use the subset multiple times  temp subset, therefore no need to destroy in epilog  Loop through dimensions in subset created based on wildcard  Validate dimension name  Loop through attributes in `pAttr`  Check to see if attribute already exists.  
 End Prolog ###  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pDim`|String||Required: dimension name, parameter accepts delimited list and wildcards|
  |`pAttr`|String||Required: attribute name, parameter accepts delimited list (separate with delimiter for multiple item e.g. Type&Active )|
  |`pPrevAttr`|String||Optional: insert position (previous attribute) (Defaults to blank)|
  |`pAttrType`|String||Optional: attribute type (e.g. A, S or N. If blank then assumed to be type=string)|
  |`pDelim`|String|`&`|Optional: delimiter character for attribute list. (Defaults to & if blank)|
  ## Full Process Dependencies
Process doesn't call any dependencies.  
