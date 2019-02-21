## Description (from docstring)
   
 This process will create a static subset in Hierarchy of a Dimension that consists of all leaf  elements.  
     
**Note:**     
 This process uses modification parameters to determine what to include in the subset:  
 - `pExclusions`: If `pExclusions` is specified then the elements (seperated by a delimiter) will be                 excluded from the subset. Wildcards characters `*` and `?` are accepted.  
 - `pAddToSubset`: If the specified subset already exists then this parameter will control whether elements will                  be added to the existing subset (value 1) or a new subset will be created (value 0).  
 Global Variables  Constants ###  LogOutput parameters  End Prolog ###  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pDim`|String||Required: Dimension name|
  |`pHier`|String||Optional: Hierarchy name (default if blank = same named hierarchy)|
  |`pSub`|String||Required: Subset name|
  |`pAddToSubset`|Numeric|`0`|Optional: Add to Subset if it Already Exists (0=No 1=Yes)|
  |`pExclusions`|String||Optional: Elements to Exclude From Subset (Separated by Delimiter, Accepts Wild card)|
  |`pDelim`|String|`&`|Optional: Delimiter character|
  |`pAlias`|String||Optional: Set Alias for Subset|
  ## Full Process Dependencies
[}bedrock.hier.sub.clone](}bedrock.hier.sub.clone)  
[}bedrock.hier.sub.create](}bedrock.hier.sub.create)  
[}bedrock.hier.sub.create.bymdx](}bedrock.hier.sub.create.bymdx)  
[}bedrock.hier.sub.exclude](}bedrock.hier.sub.exclude)  
