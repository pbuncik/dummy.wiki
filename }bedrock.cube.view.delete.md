## Description (from docstring)
This process deletes public views  
Notes:  
- This process can work on a single cubes or multiple cubes  
- This process can work on a single view or multiple views  
- When specifying view names wildcards can be specified by using the * character  
Parameters:  
- pCubes:  
- To specify which cubes to delete views from use the pCubes parameter  
- To delete views from a single cube only just specify that cube name e.g. Sales  
- To delete views from multiple cubes specify each cube name seperated by a delimiter e.g. Sales&Inventory&Cashflow  
- To delete views from all cubes then leave pCubes parameter blank  
- If any invalid cubes are specified they will be skipped but the process will continue to process the other cubes  
- pViews:  
- To specify which views to delete use the pViews parameter  
- This parameter must be specified, a blank value will cause the process to terminate  
- To delete a single view only just specify that view name e.g. SalesByProduct  
- To delete multiple views specify each view name seperated by a delimiter e.g. SalesByProduct&SalesByManager&SalesByStore  
- When specifying view names wildcards are permitted and all views that match the wildcard search string will be deleted  
- The wildcard search string follows the same format as windows based file wildcards  
- To delete all views that "start" with a specific string use a trailing * e.g. Bedrock*  
- To delete all views that "end" in a specific string use a leading * e.g. *Bedrock  
- To delete all views that "contain" a specific string use leading and trailing *'s e.g. *Bedrock*  
- To delete a single specific view only don't use *'s at all e.g. Bedrock  
- To specify multiple search stings list them all seperated by a delimiter e.g. Bedrock*;*Temp;*Test*  
- Specific view names and wildcard based names can both be used together e.g. SalesByProduct;Bedrock*  
- pDelimiter:  
- The delimiter is used when specifying multiple cubes and/or multiple views  
- The default delimiter is ;  
- Any delimiter can be used by specifying a value for pDelimiter  
- Choose a delimiter that won't be used in either the wildcard search strings or cube names  
## Parameters
|Parameter|Data Type|Default|Explanation|
|---|:-:|:-:|---|
|pLogOutput|Numeric|0|Optional: write parameters and action summary to server message log (Boolean True = 1)|
|pCube|String||Required: List of Cubes Separated by Delimiter (Blank = All Cubes)|
|pView|String||Required: List of Views Separated by Delimiter. Wildcards Permitted on View Names.|
|pDelim|String|&|Delimiter Character|
## Full Process Dependencies
Process doesn't call any dependencies.  
