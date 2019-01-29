## Description (from docstring)
This process deletes a view and all subsets that have the same name  
  
**Note:**  
Naturally, a valid cube name (`pCube`) is mandatory otherwise the process will abort.  
Also, a valid view name (`pView`) is mandatory otherwise the process will abort.  
## Parameters
|Parameter|Data Type|Default|Prompt Text|
|---|:-:|:-:|---|
|`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
|`pCube`|String|``|Required: Cube Name|
|`pView`|String|``|Required: View Name|
|`pSub`|String|``|Optional: Subset Name (will default to pView if left blank)|
|`pMode`|Numeric|`1`|Required: Delete temporary view and Subset (1 = Delete View and Subsets 2 = Delete View only )|
## Full Process Dependencies
Process doesn't call any dependencies.  
