## Description
This process creates a processing view for the cube and for specified dimensions of the cube  
It creates empty subsets and assigns the empty subsets to the view.  
## Parameters
|Parameter|Data Type|Default|Explanation|
|---|:-:|:-:|---|
|pLogOutput|Numeric|1|Optional: write parameters and action summary to server message log (Boolean True = 1)|
|pCube|String||Required: Cube name|
|pView|String||Optional: View (will default to pSubset if left blank)|
|pSub|String||Optional: Subset (will default to pView if left blank)|
|pDim|String||Optional: Dimension(s) to create empty processing subsets for (separated by delimiter)|
|pDelim|String|&|Optional: List Delimiter|
|pSuppressZero|Numeric|1|Optional: Suppress Zeros (Boolean Yes = 1)|
|pSuppressConsol|Numeric|1|Optional: Suppress Calcs (Boolean Yes = 1)|
|pSuppressRules|Numeric|1|Optional: Suppress Rules (Boolean Yes = 1)|
