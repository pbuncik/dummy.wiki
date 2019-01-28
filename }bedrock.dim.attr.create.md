## Description
Known limitation this process can insert multiple attributes to multiple dimensions but only for a single attribute type  
Global Variables  
## Parameters
|Parameter|Data Type|Default|Explanation|
|---|:-:|:-:|---|
|pLogOutput|Numeric|0|Optional: write parameters and action summary to server message log (Boolean True = 1)|
|pDim|String||Required: dimension name, parameter accepts delimited list and wildcards|
|pPrevAttr|String||Optional: insert position (previous attribute) (Defaults to blank)|
|pAttr|String||Required: attribute name, parameter accepts delimited list (separate with delimiter for multiple item e.g. Type&Active )|
|pAttrType|String|S|Optional: attribute type (if blank then assumed to be type=string)|
|pDelim|String|&|Optional: delimiter character for attribute list. (Defaults to & if blank)|
