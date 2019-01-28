## Description
This process replicates an existing cube.  
Option to include data and rules with the creation of the cube.  
If a target cube name is specIfied that already exists in the model the cube will be destroyed and recreated.  
If the target cube is left blank or is the same as the source cube the cloned cube will inherit the source  
cube name with "_Clone" appended.  
## Parameters
|Parameter|Data Type|Default|Explanation|
|---|:-:|:-:|---|
|pLogOutput|Numeric|0|Optional: write parameters and action summary to server message log (Boolean True = 1)|
|pSrcCube|String||Required: Source Cube|
|pTgtCube|String||Optional: Target Cube to create/re-create (Source cube_clone if left blank)|
|pIncludeRules|Numeric|1|Include cube rules? (Boolean Yes = 1)|
|pIncludeData|Numeric|1|Include cube data? (Boolean Yes = 1)|
|pFilter|String||Filter on source cube in format Year: 2006 + 2007 & Scenario: Actual + Budget. Blank for whole cube|
|pDimDelim|String|&|OPTIONAL: Delimiter for start of Dimension/Element set|
|pEleStartDelim|String|:|OPTIONAL: Delimiter for start of element list|
|pEleDelim|String|+|OPTIONAL: Delimiter between elements|
|pSuppressRules|Numeric|1|Skip rule values? (1=skip)|
|pDestroyTempObj|Numeric|1|OPTIONAL: Delete temporary view and Subset ( 0 = Retain View and Subsets 1 = Delete View and Subsets 2 = Delete View only )|
|pCubeLogging|Numeric|0|Cube Logging (0 = No transaction logging, 1 = Logging of transactions)|
