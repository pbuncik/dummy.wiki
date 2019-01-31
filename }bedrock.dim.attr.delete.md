## Description (from docstring)
 This process can delete one or more attributes in one or more specified dimensions.  
    
**Use Case:**    Intended for development/prototyping.  
1/ Clean up unused dimension attributes after Go Live.  
    
**Note:**     
Delimited lists and/or wild card(*) are acceptable for `pDim` & `pAttr`.  
Naturally, valid diension names (`pDim`) are mandatory otherwise the process will abort.  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pDim`|String||Required: dimension name, parameter accepts delimited list and wildcards. (All for all dimensions)|
  |`pAttr`|String||Required: attribute name, parameter accepts delimited list and wildcards. (ALL for all attributes)|
  |`pDelim`|String|`&`|Optional: delimiter character for attribute list. (Defaults to & if blank)|
  ## Full Process Dependencies
Process doesn't call any dependencies.  
