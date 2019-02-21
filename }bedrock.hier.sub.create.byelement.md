## Description (from docstring)
   
 This process will create a static subset in a Hierarchy of target Dimension based on a list of  supplied elements.  
     
**Note:**     
 - `pAddToSubset`: If the specified subset already exists then this parameter will control whether elements will                  be added to the existing subset (value 1) or a new subset will be created (value 0).  
     
**:warning:Caution:** Process doesn't accept wildcards in element names.  
 Global Variables  Constants ###  LogOutput parameters  Validate Parameters ###  Validate dimension  Validate Hierarchy  Validate subset  Validate elements  Validate delimiter  Validate add to subset  Validate Alias  Prepare subset ###  Assign Alias to subset  Insert elements ###  Split filter into seperate dimensions  End Prolog ###  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pDim`|String||Required: Dimension name|
  |`pHier`|String||Optional: Hierarchy name (default if blank = same named hierarchy)|
  |`pSub`|String||Required: Subset name|
  |`pEle`|String||Required: Elements Separated by Delimiter|
  |`pDelim`|String|`&`|Optional: Delimiter character|
  |`pAddToSubset`|Numeric|`0`|Optional: Add to Subset if it Already Exists (0=No 1=Yes)|
  |`pAlias`|String||Optional: Set Alias for Subset|
  ## Full Process Dependencies
[}bedrock.hier.sub.clone](}bedrock.hier.sub.clone)  
[}bedrock.hier.sub.create](}bedrock.hier.sub.create)  
[}bedrock.hier.sub.create.bymdx](}bedrock.hier.sub.create.bymdx)  
[}bedrock.hier.sub.exclude](}bedrock.hier.sub.exclude)  
