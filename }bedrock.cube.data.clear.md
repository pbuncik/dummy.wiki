## Description
This process creates a view and zeros it out.  
It can handle specific element references for any number of dimensions and elements.  
## Parameters
|Parameter|Data Type|Default|Explanation|
|---|:-:|:-:|---|
|pLogOutput|Numeric|0|Optional: write parameters and action summary to server message log (Boolean True = 1)|
|pCube|String||Required: Cube Name (wildcard * and/or cube1&cube2 list)|
|pView|String||Optional: View name to be cleared (uses pFilter if pView not specified else clears entire cube)|
|pFilter|String||Optional but ignored if view is specified: Filter: Year: 2006 + 2007 & Scenario: Actual + Budget & Organization: North America Operations|
|pDimDelim|String|&|Required: Delimiter for Cubes or Dimensions|
|pEleStartDelim|String|:|Required: Delimiter for start of element list|
|pEleDelim|String|+|Required: Delimiter between elements|
|pDestroyTempObj|Numeric|1|Required: Delete temporary view and Subset ( 0 = Retain View and Subsets 1 = Delete View and Subsets 2 = Delete View only )|
|pCubeLogging|Numeric|0|Required: Cube Logging (0 = No transaction logging, 1 = Logging of transactions)|
