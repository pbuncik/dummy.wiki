## Description (from docstring)
   
 This TI is designed to copy all data in a given cube to a file for a given "slice" (any dimension/element combination).  
     
**Use Case:**    Intended for development/prototyping or in Production environment.  
 1. Export data for import into another TM1 model to eliminate possibility of locking.  
 2. Export data for import into ERP system.  
     
**Note:**     
 Naturally, a valid cube name (`pCube`) is mandatory otherwise the process will abort.  
 All other parameters are optional, however, the filter (`pFilter`) should be specified to limit the size of the file.  
 The default output path is the same as the error file path.  
 - As this TI has a view as a data source it requires the implicit variables NValue, SValue and Value_is_String  - To edit this TI in Architect a tmp cube with minimum 24 dims is needed as the preview data source or set the data    source to ASCII and manually edit the TI in notepad after saving to add back the required implicit view variables Global Variables  Constants ###  LogOutput parameters  Validate Parameters ###  If no cube has been specified then terminate process  Validate the View parameter  Validate file path  Validate file name  Validate file delimiter & quote character  If length of `pDelim`iter is exactly 3 chars and each of them is decimal digit, then the `pDelim`iter is entered as ASCII code  Jump to Epilog if any errors so far  Determine number of dims in source cube & create strings to expand on title and rows ###  Determine title string for the source cube  Determine row string for the source cube Finish off the strings  Create Processing View for source version ###  Assign Datasource ###  End Prolog ###  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogoutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pCube`|String||Required: cube name|
  |`pView`|String||Optional: Temporary view name|
  |`pFilter`|String||Optional: Filter: Year: 2006 + 2007 & Scenario: Actual + Budget & Organization: North America Operations (Blank=whole cube)|
  |`pDimDelim`|String|`&`|Optional: Delimiter between dimensions|
  |`pEleStartDelim`|String|`:`|Optional: Delimiter for start of element list|
  |`pEleDelim`|String|`+`|Optional: Delimiter between elements|
  |`pSuppressZero`|Numeric|`1`|Optional: Suppress Zero Values (1=Suppress)|
  |`pSuppressConsol`|Numeric|`1`|Optional: Suppress Consolidated Values? (1=Suppress)|
  |`pSuppressRules`|Numeric|`1`|Optional: Suppress Rule Values? (1=Suppress)|
  |`pZeroSource`|Numeric|`0`|Optional: Zero Out view AFTER Copy? (Boolean 1=True)|
  |`pCubeLogging`|Numeric|`0`|Optional: Cube Logging (0 = No transaction logging, 1 = Logging of transactions)|
  |`pDestroyTempObj`|Numeric|`1`|Optional: Retain temporary view and Subset ( 0 = Retain View and Subsets 1 = Delete View and Subsets 2 = Delete View only )|
  |`pFilePath`|String||Optional: Export Directory (will default to error file path)|
  |`pFileName`|String||Optional: Export Filename (If Left Blank Defaults to cube_dim_ele_export.csv)|
  |`pDelim`|String|`,`|Optional: AsciiOutput delimiter character (Default=comma, exactly 3 digits = ASCII code)|
  |`pQuote`|String|`"`|Optional: AsciiOutput quote character (Default=double quote)|
  |`pTitleRecord`|Numeric|`1`|Optional: Include Title Record in Export File? (Boolean 0=false, 1=true, Default=1)|
  ## Full Process Dependencies
[}bedrock.cube.view.create](}bedrock.cube.view.create)  
[}bedrock.cube.viewandsubsets.delete](}bedrock.cube.viewandsubsets.delete)  
