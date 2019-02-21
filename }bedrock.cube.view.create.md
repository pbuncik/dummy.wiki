## Description (from docstring)
 This process creates a view that can be used for exporting, copying or zeroing out numbers.  
     
**Use Case:**    Intended for development/prototyping or production.  
 1. Create a view to zero out data.  
 2. Create a view to use as a source for exporting or copying.  
     
**Note:**     
 Naturally, a valid cube name (`pCube`) is mandatory otherwise the process will abort.  
 The `pFilter` parameter contains the dimenson and elements to be used for filtering:  
 - The format of the `pFilter` parameter is as follows delimiters of :, & and +: Dim1: Elem1 + Elem2 & Dim2: Elem3 + Elem4.  
 - The dimension parameters do not need to be given in the index order of dimensions in the cube.  
 - The dimension name is specified as the first member of the delimited string of elements.  
 - If consols are skipped the N level children of any consolidated filter elements will be used.  
 - Spaces are ignored so use them to make your filter more readable.  
 Global Variables  Constants ###  LogOutput parameters  Validate Parameters ###  If specified cube does not exist then terminate process  Validate the View parameter  Check the delimiters  If errors occurred terminate process with a major error status ###  Create View ###  Clear all of the subsets that may be attached to the view  Subset is the same name as the view  Clear the elements  Add all elements  Split filter and create subsets ###  Add a trailing element delimiter so that the last element is picked up  Used for delimiters, required for multiple character delimiters  Ignore spaces  Dimension Name ###  If the delimiter is more than 1 character peek ahead the same amount  Ignore the first character  Add the extra characters  Move to the end of the delimter  The dimension does not exist in the model. Cancel process  Determine the dimension is a member of the cube ###  The dimension does not exist in the cube. Cancel process  Create the subset  Attach to the view  Clear the word  Reset extra chars  Check both both dim delimiter and element delimiter ###  Check dimension delimiter first  If the delimiter is more than 1 character peek ahead the same amount  Ignore the first character  Add the extra characters  Move to the end of the delimter  Reset extra chars  Check element delimiter  If the delimiter is more than 1 character peek ahead the same amount  Ignore the first character  Add the extra characters  Move to the end of the delimter  Reset extra chars ProcessError();  The element does not exist in the dimension. Cancel process ProcessError();  Add all N level elements to the subset  Loop through all elements and check if it is an ancestor  Add the element to the subset  Clear the word  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pCube`|String||Required: Cube Name|
  |`pView`|String||Required: Name of the View|
  |`pFilter`|String||Optional: Filter: Year: 2006 + 2007 & Scenario: Actual + Budget & Organization: North America Operations|
  |`pSuppressZero`|Numeric|`1`|Required: Suppress Zero Data (Skip = 1)|
  |`pSuppressConsol`|Numeric|`1`|Required: Suppress Consolidations (Skip = 1)|
  |`pSuppressRules`|Numeric|`1`|Required: Suppress Rules (Skip = 1)|
  |`pDimDelim`|String|`&`|Required: Delimiter for start of Dimension/Element set|
  |`pEleStartDelim`|String|`:`|Required: Delimiter for start of element list|
  |`pEleDelim`|String|`+`|Required: Delimiter between elements|
  ## Full Process Dependencies
Process doesn't call any dependencies.  
