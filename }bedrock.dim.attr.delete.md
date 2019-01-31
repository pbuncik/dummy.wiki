## Description (from docstring)
Global Variables Constants ### LogOutput parameters Validate Parameters ### Validate dimension Validate attribute If blank delimiter specified then convert to default Check for errors before continuing Loop through dimensions in `pDim` and attributes in `pAttr` Get 1st dimension Extract 1st dimension > sDim Check if sDim has wildcard Validate dimension Loop through attributes in `pAttr` list Validate if sDim has attributes Check if a wildcard has been used to specify the Attribute name.  
If it hasn't then just delete the Attribute if it exists Delete attribute cube and dimension if `pAttr` is blank or set to ALL Check to see if attribute exists for sDim.  
Create subset of attributes using Wildcard to loop through attributes in `pAttr` with wildcard If a delimited list of attr names includes wildcards then we may have to re-use the subset multiple times temp subset, therefore no need to destroy in epilog Loop through subset of attributes created based on wildcard Validate attribute name in sDim Create subset of dimensions using Wildcard to loop through dimensions in `pDim` with wildcard If a delimited list of dim names includes wildcards then we may have to re-use the subset multiple times temp subset, therefore no need to destroy in epilog Loop through dimensions in subset created based on wildcard Validate dimension name Loop through attributes in `pAttr` Validate if sDim has attributes nErrors = 1; LogOutput( cMsgErrorLevel, Expand( cMsgErrorContent ) ); EndIf; Check if a wildcard has been used to specify the Attribute name.  
If it hasn't then just delete the Attribute if it exists Delete attribute cube and dimension if `pAttr` is blank or set to ALL Check to see if attribute exists for sDim.  
nErrors = 1; LogOutput( cMsgErrorLevel, Expand( cMsgErrorContent ) ); Create subset of attributes using Wildcard to loop through attributes in `pAttr` with wildcard If a delimited list of attr names includes wildcards then we may have to re-use the subset multiple times temp subset, therefore no need to destroy in epilog Loop through subset of attributes created based on wildcard Validate attribute name in sDim End Prolog ###  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pDim`|String||Required: dimension name, parameter accepts delimited list and wildcards. (All for all dimensions)|
  |`pAttr`|String||Required: attribute name, parameter accepts delimited list and wildcards. (ALL for all attributes)|
  |`pDelim`|String|`&`|Optional: delimiter character for attribute list. (Defaults to & if blank)|
  ## Full Process Dependencies
Process doesn't call any dependencies.  
