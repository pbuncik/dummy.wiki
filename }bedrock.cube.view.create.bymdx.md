## Description (from docstring)
This process will Create a dynamic view from an MDX expression that evaluates to a non-empty set in the specified dimension.  
  
**Note:**  
Naturally, a valid cube name (`pCube`) is mandatory otherwise the process will abort.  
If the MDX does not compile or produces an empty set the process will error.  
## Parameters
|Parameter|Data Type|Default|Prompt Text|
|---|:-:|:-:|---|
|`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
|`pCube`|String|``|Required: Cube Name|
|`pView`|String|``|Required: View Name|
|`pMDXExpr`|String|``|Required: Valid MDX Expression|
## Full Process Dependencies
Process doesn't call any dependencies.  
