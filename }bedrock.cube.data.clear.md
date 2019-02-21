## Description (from docstring)
   
 This process could be used extensively by custom TIs in production to clear certain data out of a cube before copying data to that cube.  
     
**Use Case:**    Primarily for productive systems.  
 1. In productive system this is a "workhorse" process called from the prolog of most custom processes prior to querying a data source to refresh cube data.  
 2. During development/prototyping can be run manually to clear out a portion of a cube.  
     
**Note:**     
 Wildcards can be used or a list of cubes specified to clear data out of multiple cubes simultaneouly.  
 If no cube (`pCube`) or an invalid cube is specified, the process will abort.  
     
**:warning:Caution:** If no view (`pView`) or filter (`pFilter`) is specified, the entire cube(s) will be cleared out.  
 If a valid view is specified the process will simply zero out that view and ignore any filter (`pFilter`) specified.  
 If no valid view is specified then a temporary view will be built using the filter and its data deleted.  
 The filter can handle specific element references for any number of dimensions and elements.  
 - The `pFilter` parameter contains the dimension and elements to be used for filtering.  
 - The dimension parameters do not need to be given in the index order of dimensions in the cube.  
 - The dimension name is specified as the first member of the delimited string of elements.  
 Global Variables  Constants ###  LogOutput parameters  Trim delimiters  Validate Parameters ###  Check the delimiters  Validate cubelogging parameter  If no cube has been specified then terminate process  Check for errors before continuing  Loop through cubes in `pCube`  Get 1st cube  Extract 1st cube > sCube  Check if sCube has wildcard  Validate cube  Validate the View & filter parameter  Use different view/subset for different cubes cTempSub        = cDefaultView;  Clear view  Validate that a Filter has been provided so that a view can ve created.  
ProcessBreak;  Create View using filter###  Zero Out View ###  Create subset of cubes using Wildcard to loop through cubes in `pCube` with wildcard  If a delimited list of cube names includes wildcards then we may have to re-use the subset multiple times  temp subset, therefore no need to destroy in epilog  Loop through cubes in subset created based on wildcard  Use different view/subset for different cubes  Validate cube name  Not necessary as derived from subset of }Cubes  Validate the View & filter parameter  Clear entire cube  Clear view cView  Validate that a Filter has been provided so that a view can ve created.  
ProcessBreak;  Create View using filter###  Zero Out View ###  Destroy temporary views and susbsets ###  Use different view/subset for different cubes cTempSub        = cDefaultView;  End Prolog ###  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pCube`|String||Required: Cube Name (wildcard * and/or cube1&cube2 list)|
  |`pView`|String||Optional: View name to be cleared (uses pFilter if pView not specified else clears entire cube)|
  |`pFilter`|String||Optional but ignored if view is specified: Filter: Year: 2006 + 2007 & Scenario: Actual + Budget & Organization: North America Operations|
  |`pDimDelim`|String|`&`|Required: Delimiter for Cubes or Dimensions|
  |`pEleStartDelim`|String|`:`|Required: Delimiter for start of element list|
  |`pEleDelim`|String|`+`|Required: Delimiter between elements|
  |`pDestroyTempObj`|Numeric|`1`|Required: Delete temporary view and Subset ( 0 = Retain View and Subsets 1 = Delete View and Subsets 2 = Delete View only )|
  |`pCubeLogging`|Numeric|`0`|Required: Cube Logging (0 = No transaction logging, 1 = Logging of transactions)|
  ## Full Process Dependencies
[}bedrock.cube.view.create](}bedrock.cube.view.create)  
[}bedrock.cube.viewandsubsets.delete](}bedrock.cube.viewandsubsets.delete)  
