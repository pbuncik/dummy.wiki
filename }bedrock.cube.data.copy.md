## Description (from docstring)
   
 This TI is intended to copy data from one element of a dimension to another in the same cube.  
     
**Use Case:**    Mainly used in production environments.  
 1. Typically, this would be used to archive a Budget or Forecast element of a version dimension.  
 2. Could also be used to prepopulate a version from a prior year.  
     
**Note:**     
 Naturally, a valid cube name (`pCube`) is **mandatory**. otherwise the process will abort.  
 Element mapping (`pEleMapping`) is also __mandatory__, otherwise the process will abort.  
 A filter parameter (`pFilter`) can also be used to filter dimensions that have not been mapped.  
 Source (`pSrcView`) & target (`pTgtView`) views will be assigned temporary names if left blank.  
 All other parameters may be left as is but be sure to use them appropriately when specifying `pEleMapping` & `pFilter` parameters.  
 - Since this TI has a view as a data source, it requires the implicit variables NValue, SValue and Value_is_String.  
 - To edit this TI in Architect a tmp cube with minimum 24 dims is needed as the preview data source or set the data    source to ASCII and manually edit the TI in notepad after saving to add back the required implicit view variables.  
Global Variables  Target Filter Variable for shell processes  Constants ###  LogOutput parameters  Variables  nMappedDimX is a binary switch used to keep track of which dimensions have been mapped from the source to the target  Determine dimensions in target cube - we need to know this to test the cell type before loading ###   Validate Parameters ###   Validate cube  Determine number of dims in target cube ###  If dimension count exceeds the current maximum then terminate process  Validate the View parameter  Validate the View parameter  Validate the View parameter Validate Mapping parameter  Check the delimiters Validate Mapping parameter  Check for errors before continuing  `pEleMapping` ######################################################  Split ElementMapping parameter and create variables to be substituted ###  #############  If there's no element mapping then the process can be used to multiply existing value by a factor  Add a trailing element delimiter so that the last element is picked up  Used for delimiters, required for multiple character delimiters  Ignore spaces  Dimension Name ###  If the delimiter is more than 1 character peek ahead the same amount  Ignore the first character  Add the extra characters  Move to the end of the delimter ProcessError();  The dimension does not exist in the model. Cancel process ProcessError();  Check that the dimension is in the cube  record where the loop stops  The dimension does not exist in the cube. Cancel process ProcessError();  Dimension exists so add it to the filters Reset the source and target elements  The variable nElementCount is used to keep track of how many elements there are per dimension  the first element is the source  the second element is the target  There shouldn't be any more than 2 elements per dimension  A new dimension has been found so reset the element count so  the code can tell how many elements have been specified for each dimension  There should just be 2  Clear the word  Reset extra chars  Check both dim delimiter and element delimiter ###  Check dim delim  If the delimiter is more than 1 character peek ahead the same amount  Ignore the first character  Add the extra characters  Move to the end of the delimter  Reset extra chars  Check element delimiter  If the delimiter is more than 1 character peek ahead the same amount  Ignore the first character  Add the extra characters  Move to the end of the delimter  Reset extra chars ProcessError();  an element has been found!  The element does not exist in the dimension. Cancel process  Allow consolidations only if pSuppressConsol is not set to 1  Consolidations may be made allowable  so that you can copy strings between c levels  or copy from a consolidated source element to an n level target element  Check for errors before continuing ProcessBreak;  Add the element to the source or target depending on whether it's the first or the second element  Get principal name  in case source element and this element are using different aliases  first element  second element ProcessError();  Clear the word  Check that there if a dimension is used, there is a source element and a target element ProcessError();  Check for errors before continuing  Create View of target to zero out  Check that there's something in sTargetFilter so the cube doesn't accidentally get wiped out  Create View of Source ###  Assign Datasource ###  End Prolog ###  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pCube`|String||REQUIRED: Cube|
  |`pSrcView`|String||OPTIONAL: Temporary view name for source|
  |`pTgtView`|String||OPTIONAL: Temporary view name for target|
  |`pFilter`|String||OPTIONAL: Filter Unmapped Dimensions using format: Year: 2006 + 2007 & Scenario: Actual + Budget etc|
  |`pEleMapping`|String|`Version:Actual->Budget & Year:2011->2012 & Month:01->12`|REQUIRED: Map source elements to target elements using format Dim1ToCopy:SourceElement->TargetElement & Dim2ToCopy:Source Element->TargetElement etc|
  |`pMappingDelim`|String|`->`|OPTIONAL: Delimiter between source element and target element in pEleMapping|
  |`pDimDelim`|String|`&`|REQUIRED: Delimiter for start of Dimension/Element set|
  |`pEleStartDelim`|String|`:`|REQUIRED: Delimiter for start of element list|
  |`pEleDelim`|String|`+`|REQUIRED: Delimiter between elements|
  |`pFactor`|Numeric|`1`|OPTIONAL: Multiply source value by factor (1 keeps the value as is). To modify existing values make the target element the same as the source with pZeroTarget = 0|
  |`pSuppressRules`|Numeric|`1`|OPTIONAL: Suppress Rules (Skip = 1)|
  |`pCumulate`|Numeric|`0`|OPTIONAL: 1 = Add source to existing value in target (if zero out target = 0 False). 0 = Replace target with source.|
  |`pZeroTarget`|Numeric|`1`|OPTIONAL: Zero out Target Element PRIOR to Copy? (Boolean 1=True)|
  |`pZeroSource`|Numeric|`0`|OPTIOANAL: Zero out Source Element AFTER Copy? (Boolean 1=True)|
  |`pDestroyTempObj`|Numeric|`1`|OPTIONAL: Delete temporary view and Subset ( 0 = Retain View and Subsets 1 = Delete View and Subsets 2 = Delete View only )|
  |`pCubeLogging`|Numeric|`0`|OPTIONAL: Cube Logging (0 = No transaction logging, 1 = Logging of transactions)|
  ## Full Process Dependencies
[}bedrock.cube.data.clear](}bedrock.cube.data.clear)  
[}bedrock.cube.view.create](}bedrock.cube.view.create)  
[}bedrock.cube.viewandsubsets.delete](}bedrock.cube.viewandsubsets.delete)  
