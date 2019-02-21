## Description (from docstring)
   
 This process will create a static subset in a Hierarchy of target Dimension.  
     
**Note:**     
 This process uses a number of parameters to determine what to include in the subset:  
 - `pConsol`: If specified, only elements that are descendants of the consol will be included in    the subset. If blank, then this filter will be ignored.  
 - `pAttr`: If specified, only elements that have a value equivalent to `pAttr`Value will be included    in the subset. If blank, this filter will be ignored.  
 - `pLevelFrom`: Only elements with a level greater than or equal to `pLevelFrom` will be included in    the subset.  
 - `pLevelTo`: Only elements with a level less than or equal to `pLevelFrom` will be included in the    subset.  
 - `pExclusions`: If `pExclusions` is specified then the elements (seperated by a delimiter) will be    excluded from the subset. Wildcards characters `*` and `?` are accepted.  
 - `pAddToSubset` : If the specified subset already exists then this parameter will control whether    elements will be added to the existing subset (value 1) or a new subset will be created    (value 0).  
 Global Variables  Constants ###  LogOutput parameters  Validate Parameters ###  A hierarchy has been passed as dimension. Handle the input error by splitting dim:hier into dimension & hierarchy  Validate dimension  Validate Hierarchy  Validate subset  Validate consolidation  Validate attribute  Validate element level parameters  Validate delimiter  Set to default parameter.  
 Validate add to subset  Validate Alias  Check for errors before preparing subset  Prepare subset ### HierarchySubsetDeleteAllElements( `pDim`, sHier, `pSub` );  Set Alias ###  Assign Datasource ###  End Prolog ###  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pDim`|String||Required: Dimension name|
  |`pHier`|String||Optional: Hierarchy name (default if blank = same named hierarchy)|
  |`pSub`|String||Required: Subset name|
  |`pConsol`|String||Optional: Elements within Consolidated Element (Blank Equals All)|
  |`pAttr`|String||Optional: Attribute (Blank Equals All)|
  |`pAttrValue`|String||Optional: Attribute Value|
  |`pLevelFrom`|Numeric|`0`|Optional: From Element Level|
  |`pLevelTo`|Numeric|`20`|Optional: To Element Level|
  |`pExclusions`|String||Optional: Elements to Exclude From Subset (Separated by Delimiter, Accepts Wild card)|
  |`pDelim`|String|`&`|Optional: Delimiter character|
  |`pAddToSubset`|Numeric|`0`|Optional: Add to Subset if it Already Exists (0=No 1=Yes)|
  |`pAlias`|String||Optional: Set Alias for Subset|
  |`pTemp`|Numeric|`0`|Optional: Make Subset Temporary (1=Temporary)|
  ## Full Process Dependencies
[}bedrock.hier.sub.clone](}bedrock.hier.sub.clone)  
[}bedrock.hier.sub.create.bymdx](}bedrock.hier.sub.create.bymdx)  
[}bedrock.hier.sub.exclude](}bedrock.hier.sub.exclude)  
