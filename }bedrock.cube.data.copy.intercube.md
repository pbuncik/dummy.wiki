## Description (from docstring)
   
 This is the process used to copy data from a source cube to a different target cube.  
     
**Use Case:**    Mainly used in production environments.  
1. This process could be used to populate a Reporting cube.  
2. The process could be used to archive data from one cube to another one for any use.  
     
**Note:**     
 The target cube may have a different number of dimensions as the source cube.  
 Where the target and source cubes share the same dimensions, the process will match the dimensions even if their position in the cube is different.  
 An input element must be specified for each dimension which is in the target but not in the source using the parameter `pMappingToNewDims`.  
 The format of parameter `pMappingToNewDims` using default delimiters & and : is DimInTargetButNotSource1:ElementOfDim & DimInTargetButNotSource2:ElementOfDim.  
 The input element must be an N level unless `pSuppressConsol` is set to 0.  
 For dimensions in the source but not the target, the process will accumulate the values of all n level elements  (or all n level elements specified by the `pFilter` parameter).  
 The `pFilter` parameter contains the dimensons and elements to be used for filtering the source cube.  
 The format of the `pFilter` parameter is as follows, using default delimiters & + : Dim1: Elem1 + Elem2 & Dim2: Elem3 + Elem4.  
 The dimension parameters do not need to be given in the index order of dimensions in the cube.  
 The dimension name is specified as the first member of the delimited string of elements.  
 If consolidations are skipped the N level children of any consolidated filter elements will be used.  
 Spaces are ignored so use them to make your filter more readable.  
 An example:  
 To copy the 2011 Actual Sales data from the Sales cube to the General Ledger cube,  
 set `pFilter` to Year: 2011 & Version: Actual.  
 Say the General Ledger cube has an Account dimension but the Sales cube doesn't and  the Account for sales is 9999 (an n level element).  
 Set the `pMappingToNewDims` parameter to Account:9999.  
 This will copy all Actual 2011 Sales to Account 9999 in the General Ledger.  
 If only sales for Company X are to be copied, set `pFilter` to Year: 2011 & Version: Actual & Company:X.  
 If sales from other companies are already in the General Ledger,  
 set `pZeroTarget` to 0 to add Company X's data to the existing data.  
 Setting `pZeroTarget` to 1 will clear our data in the target cube for the elements specified in the  `pMappingToNewDims` parameter and the `pFilter` parameter for dimensions that are in the target.  
Global Variables  Constants ### Convert `pFactor` to a number Region ## Check Parameters ###  If specified source cube doesn't exist then terminate process  If specified target cube doesn't exist then terminate process  Check for errors before continuing EndRegion Region ## Set variables =0 or '' ################################################################################################# ########################  Placeholders for mappped dimensions  Placeholders for new dimensions  Determine dimensions in target cube, we need to know this to test cell type before loading ###  only numbers get converted from strings to numbers EndRegion  Region ### MAPPING Target DIMENSIONS #####   reset target index if another source dimension has been found  The last variable in the data source holds the values  which need to be mapped to the last variable in the target  a cube with 27 dimensions uses V28 to hold the values EndRegion   SPLIT MAPPING TO NEW DIMS PARAMETER ###   now deduct 1 to set these indices to the number of dimensions in each cube  default dimension count is for target  Add a trailing element delimiter so that the last element is picked up  Used for delimiters, required for multiple character delimiters  Ignore spaces  Dimension Name ###  If the delimiter is more than 1 character peek ahead the same amount  Ignore the first character  Add the extra characters  Move to the end of the delimter ProcessError();  Found a dimension  The dimension does not exist in the model. Cancel process ProcessError();  Find the index of the dimension is in the Target cube Add to the Target filter  Clear the word  Reset extra chars  Check both dim delimiter and element delimiter ###  Check dimension delimiter first  If the delimiter is more than 1 character peek ahead the same amount  Ignore the first character  Add the extra characters  Move to the end of the delimter ProcessError();  an element has been found  The element does not exist in the dimension. Cancel process ProcessError();  Allow consolidations only if `pSuppressConsol` is set to 0 ProcessError();  Add the element to the source or target depending on whether it's the first or the second element  Get principal name  in case source element and this element are using different aliases  Update the variable for InputElement Target Dim ###################################### Add to the Target filter  Clear the word  Check that an input element or variable has been specified for all dimensions in the target cube  there's no input element and this dimension is not in the source  Clear out target ################################  Target is cleared for the elements specified in `pMappingToNewDims`  and for the parts of `pFilter` for dimensions in the target  This code works through `pFilter` looking for the parts relating to the target cube  the code which finds individual elements has been left in  so that it can be changed later to deal with consolidated elements  Add a trailing element delimiter so that the last Dimension:Element/s clause is picked up  Used for delimiters, required for multiple character dilimiters  Ignore spaces  Dimension Name ###  If the delimiter is more than 1 character peek ahead the same amount  Ignore the first character  Add the extra characters  Move to the end of the delimter ProcessError();  Found a dimension!  See if the dimension is in the target cube  Clear the word reset element count  Reset extra chars  Check both both dim delimiter and element delimiter ###  Check dimension delimiter first  If the delimiter is more than 1 character peek ahead the same amount  Ignore the first character  Add the extra characters  Move to the end of the delimter  Reset extra chars  Check element delimiter  If the delimiter is more than 1 character peek ahead the same amount  Ignore the first character  Add the extra characters  Move to the end of the delimter  Reset extra chars ProcessError();  Found an element  first element  later elements  Clear the word  Check for errors before continuing  Clear out target view  Create View of target to clear out ###  Create View of target ###  Create View of Source ###  Assign Datasource ###  Assign Datasource ###  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pSrcCube`|String|`Source`|REQUIRED: Cube data is being copied from|
  |`pFilter`|String|`State: Victoria + Queensland & Source Measure: Revenue`|OPTIONAL: Filter on source cube in format Year: 2006 + 2007 & Scenario: Actual + Budget. Blank for whole cube|
  |`pTgtCube`|String|`Target`|REQUIRED: Name of cube to copy the values to|
  |`pMappingToNewDims`|String|`Company: ACME`|REQUIRED IF TARGET HAS DIMS NOT IN SOURCE: DimX:InputElementForDimX & DimY:InputElementForDimY (specify an N level element for each new dim)|
  |`pSuppressConsol`|Numeric|`1`|OPTIONAL: Suppress Consolidations (Skip = 1) Only use 0 for strings|
  |`pSuppressRules`|Numeric|`1`|OPTIONAL: Suppress Rules (Skip = 1)|
  |`pZeroTarget`|Numeric|`1`|OPTIONAL: Zero out Target Element PRIOR to Copy? (Boolean 1=True) Clears combination of pFilter and pMappingToNewDims|
  |`pZeroSource`|Numeric|`0`|OPTIONAL: Zero out Source Element AFTER Copy? (Boolean 1=True). If pFilter is blank the whole source cube is cleared!|
  |`pFactor`|String|`1`|OPTIONAL: Multiply source value by factor (1 keeps the value as is). To modify existing values make the target element the same as the source with pZeroTarget = 0|
  |`pDimDelim`|String|`&`|OPTIONAL. Delimiter for start of Dimension/Element set|
  |`pEleStartDelim`|String|`:`|OPTIONAL: Delimiter for start of element list|
  |`pEleDelim`|String|`+`|OPTIONAL: Delimiter between elements|
  |`pDestroyTempObj`|Numeric|`1`|OPTIONAL: Delete temporary view and Subset ( 0 = Retain View and Subsets 1 = Delete View and Subsets 2 = Delete View only )|
  |`pCubeLogging`|Numeric|`0`|OPTIONAL: Cube Logging (0 = No transaction logging, 1 = Logging of transactions)|
  ## Full Process Dependencies
[}bedrock.cube.data.clear](}bedrock.cube.data.clear)  
[}bedrock.cube.view.create](}bedrock.cube.view.create)  
[}bedrock.cube.viewandsubsets.delete](}bedrock.cube.viewandsubsets.delete)  
