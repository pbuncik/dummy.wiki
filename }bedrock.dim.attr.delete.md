## Description (from docstring)
   
 This process can delete one or more attributes in one or more specified dimensions.  
      
**Note:**     
 * Delimited lists and/or wild card(*) are acceptable for `pDim` & `pAttr`  * * value for `pAttr` is evaluated as "ALL"  * You cannot specify * for both `pDim` and `pAttr` !       
**Use Case:**    Intended for development/prototyping.  
 1. Clean up unused dimension attributes before going to production   Warning:  
 1. As the process accepts wildcards USE WITH GREAT CARE! As if using wildcards for dimensions and attributes any matching attributes  in any matching dimensions will be removed from the system.  
 2. * value for `pAttr` is evaluated as "ALL".  
 Leavning `pAttr` blank will delete all attributes in the spacified dimension.  
 Global Variables  Constants ###  LogOutput parameters  Validate Parameters ###  Validate dimension  Validate attribute  If blank delimiter specified then convert to default  Check for errors before continuing  Loop through dimensions in `pDim` and attributes in `pAttr`  Get 1st dimension  Extract 1st dimension > sDim  Create subset of dimensions using Wildcard to loop through dimensions in `pDim` with wildcard  If a delimited list of dim names includes wildcards then we may have to re-use the subset multiple times  temp subset, therefore no need to destroy in epilog  Loop through dimensions in subset created based on wildcard  Validate dimension name  Loop through attributes in `pAttr`  Validate if sDim has attributes  Delete attribute cube and dimension if `pAttr` is blank or set to ALL  Create subset of attributes using Wildcard to loop through attributes in `pAttr` with wildcard  If a delimited list of attr names includes wildcards then we may have to re-use the subset multiple times  temp subset, therefore no need to destroy in epilog  Loop through subset of attributes created based on wildcard  Validate attribute name in sDim  End Prolog ###  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pDim`|String||Required: dimension name, parameter accepts delimited list and wildcards(*).|
  |`pAttr`|String||Required: attribute name, parameter accepts delimited list and wildcards (* = ALL).|
  |`pDelim`|String|`&`|Optional: delimiter character for attribute list. (Defaults to & if blank)|
  |`pCtrlObj`|Numeric|`0`|Required: Include control dimensions (1 = include, 0 = not include)|
  ## Full Process Dependencies
Process doesn't call any dependencies.  
