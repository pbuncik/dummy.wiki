## Description (from docstring)
This process creates a processing view for the cube and for specified dimensions of the cube.  
It creates empty subsets and assigns the empty subsets to the view.  
  
**Note:**  
A subsequent process is required to insert elements into subsets otherwise the views will not contain any data!  
Naturally, a valid cube name (`pCube`) is mandatory otherwise the process will abort.  
## Parameters
|Parameter|Data Type|Default|Prompt Text|
|---|:-:|:-:|---|
|`pLogOutput`|Numeric|`1`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
|`pCube`|String|``|Required: Cube name|
|`pView`|String|``|Optional: View (will default to pSubset if left blank)|
|`pSub`|String|``|Optional: Subset (will default to pView if left blank)|
|`pDim`|String|``|Optional: Dimension(s) to create empty processing subsets for (separated by delimiter)|
|`pDelim`|String|`&`|Optional: List Delimiter|
|`pSuppressZero`|Numeric|`1`|Optional: Suppress Zeros (Boolean Yes = 1)|
|`pSuppressConsol`|Numeric|`1`|Optional: Suppress Calcs (Boolean Yes = 1)|
|`pSuppressRules`|Numeric|`1`|Optional: Suppress Rules (Boolean Yes = 1)|
## Full Process Dependencies
Process doesn't call any dependencies.  
