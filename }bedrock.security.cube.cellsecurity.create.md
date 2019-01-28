## Description
This process will create a cell security cube for the specified cube for the specified list of dimensions  
## Parameters
|Parameter|Data Type|Default|Explanation|
|---|:-:|:-:|---|
|pLogOutput|Numeric|0|Optional: write parameters and action summary to server message log (Boolean True = 1)|
|pCube|String||Required: Cube to create cell security for|
|pDims|String||Required: Map of dimensions to include in cell security as a array of 1:0 colon delimited e.g. "1:0:0:1:0"|
