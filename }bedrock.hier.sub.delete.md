## Description
This process deletes public subsets.  
By a proper variation of process parameters, the process can work on a single dimension or multiple dimensions, default hierarchy or multiple hierarchies and on a single subset or multiple subsets.  
When specifying dimension hierarchy and subset names wildcards can be specified by using the `*` and `?` characters (see [Wildcards](#Wildcards)).  
### How to Specify Dimension  
Use the `pDim` parameter to specify which dimensions to delete subsets from.  
- To delete subsets from a single dimension only: Just specify that dimension name e.g. `Product`  
- To delete subsets from multiple dimensions: Specify each dimension name seperated by a delimiter e.g. `Product & Customer & Account`  
- To delete subsets from all dimensions: Leave `pDim` parameter blank or supply `ALL`  
  
_Notes:_  
- If any invalid dimensions are specified: they will be skipped but the process will continue to process the other dimensions in the list  
- When specifying dimension names, wildcards are permitted and all dimensions that match the wildcard search string will be searched - for syntax see [Wildcards](#Wildcards).  
### How to Specify Hierarchy  
Use the `pHier`parameter to specify which hierarchies to delete subsets from:  
- To specify default hierachy, leave parameter value empty  
- To specify all available hierarchies, set parameter value to `*`  
  
_Notes:_  
- When specifying hierarchy names, wildcards are permitted and all hierachies that match the wildcard search string will be searched - for syntax see [Wildcards](#Wildcards).  
### How to Specify Subset  
Use the `pSub` parameter to specify which subsets to delete.  
:warning: The parameter is mandatory - a blank value will cause the process to terminate.  
- To delete a single subset only: just specify that subset name e.g. `SmallProducts`  
- To delete multiple subsets: specify each subset name seperated by a delimiter e.g. `SmallProducts & LargeProducts`  
- When specifying subset names, wildcards are permitted and all subsets that match the wildcard search string will be deleted - see [Wildcards](#Wildcards).  
### Understand Mode Parameter  
- When `pMode` is set to value <= `1`: all found subsets will be destroyed  
- When `pMode` is set to value = `2`: all found subsets will be emptied  
### Wildcards  
The wildcard search string follows the same format as wildcards used in Subset Editor:  
- To delete all subsets that **start** with a specific string use a trailing `*` e.g. `Bedrock*`  
- To delete all subsets that **end** in a specific string use a leading `*` e.g. `*Bedrock`  
- To delete all subsets that **contain** a specific string use leading and trailing `*`'s e.g. `*Bedrock*`  
- To delete a single specific subset only don't use `*`'s at all e.g. `Bedrock`  
- To specify multiple search stings list them all seperated by a delimiter e.g. `Bedrock* & *Temp & *Test*`  
- Similarly you can use `?` as wildcard specifying one character - usage is similar as above specified examples for `*`  
- Specific subset names and wildcard based names can both be used together e.g. `SalesByProduct & Bedrock*`  
## Parameters
|Parameter|Data Type|Default|Explanation|
|---|:-:|:-:|---|
|pLogOutput|Numeric|0|Optional: write parameters and action summary to server message log (Boolean True = 1)|
|pDim|String||Optional: dimension name (if blank then ALL dimensions), accepts wildcards|
|pHier|String||Optional: hierarchy name (if blank then default hierarchies for the specified dimensions), accepts wildcards|
|pSub|String||Required: filter on subsets (delimiter separated list of subsets), accepts wildcards|
|pDelim|String|&|Optional: delimiter character for element list|
|pMode|Numeric|0|Required: <=1 destroy subset, = 2 delete all elements|
