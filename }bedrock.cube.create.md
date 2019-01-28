## Description
This process automatically creates a cube based on a delimited string of dimension names.  
## Parameters
|Parameter|Data Type|Default|Explanation|
|---|:-:|:-:|---|
|pLogOutput|Numeric|0|Optional: write parameters and action summary to server message log (Boolean True = 1)|
|pCube|String||Required: Cube Name|
|pDims|String||Required: Dim1+ Dim2 + Dim3 + Dim4 + Dim5|
|pRecreate|Numeric|0|Optional: If cube exists delete and recreate (Default=0)|
|pDelim|String|+|Optional: Delimiter for Dimension list|
