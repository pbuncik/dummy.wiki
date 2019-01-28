## Description
This TI is designed to copy all data in a given cube to a file for a given "slice"  
(any dimension/element combination)  
## Parameters
|Parameter|Data Type|Default|Explanation|
|---|:-:|:-:|---|
|pLogoutput|Numeric|0|Optional: write parameters and action summary to server message log (Boolean True = 1)|
|pCube|String||Required: cube name|
|pView|String||Optional: Temporary view name|
|pFilter|String||Optional: Filter: Year: 2006 + 2007 & Scenario: Actual + Budget & Organization: North America Operations (Blank=whole cube)|
|pDimDelim|String|&|Optional: Delimiter between dimensions|
|pEleStartDelim|String|:|Optional: Delimiter for start of element list|
|pEleDelim|String|+|Optional: Delimiter between elements|
|pSuppressZero|Numeric|1|Optional: Suppress Zero Values (1=Suppress)|
|pSuppressConsol|Numeric|1|Optional: Suppress Consolidated Values? (1=Suppress)|
|pSuppressRules|Numeric|1|Optional: Suppress Rule Values? (1=Suppress)|
|pZeroSource|Numeric|0|Optional: Zero Out view AFTER Copy? (Boolean 1=True)|
|pCubeLogging|Numeric|0|Optional: Cube Logging (0 = No transaction logging, 1 = Logging of transactions)|
|pDestroyTempObj|Numeric|1|Optional: Retain temporary view and Subset ( 0 = Retain View and Subsets 1 = Delete View and Subsets 2 = Delete View only )|
|pFilePath|String||Optional: Export Directory (will default to error file path)|
|pFileName|String||Optional: Export Filename (If Left Blank Defaults to cube_dim_ele_export.csv)|
|pDelim|String|,|Optional: AsciiOutput delimiter character (Default=comma, exactly 3 digits = ASCII code)|
|pQuote|String|"|Optional: AsciiOutput quote character (Default=double quote)|
|pTitleRecord|Numeric|1|Optional: Include Title Record in Export File? (Boolean 0=false, 1=true, Default=1)|
