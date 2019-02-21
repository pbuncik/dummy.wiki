## Description (from docstring)
   
 This process creates a processing view for the cube and for specified dimensions of the cube.  
     
**Use Case:**    Intended for development/prototyping or in Production environment.  
1. Create a view with subsets of the same name that are empty.  
     
**Note:**     
 Creates empty subsets and assigns the empty subsets to the view.  
 A subsequent process is required to insert elements into subsets otherwise the views will not contain any data.  
 Naturally, a valid cube name (`pCube`) is mandatory otherwise the process will abort.  
Global Variables  Constants ###  LogOutput parameters  Validate Parameters ###  Validate cube  Validate dimensions  Validate suppression parameters  Validate view and subsets  Use standard view name.  
 Use the nominated view name for the subset name.  
 Use the nominated subset name for the view name.  
 Validate delimiter  Check for errors before continuing  Build View ###  Build Subsets and assign to View ###  Create subsets for all dimensions if `pDim`ension is set to Every  Create an empty subset in every dimension of the cube.  
 Create subsets for specified dimensions only  End Prolog ###  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`1`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pCube`|String||Required: Cube name|
  |`pView`|String||Optional: View (will default to pSubset if left blank)|
  |`pSub`|String||Optional: Subset (will default to pView if left blank)|
  |`pDim`|String|`*`|Optional: Dimension(s) to create empty processing subsets for (separated by delimiter), * = all|
  |`pDelim`|String|`&`|Optional: List Delimiter|
  |`pSuppressZero`|Numeric|`1`|Optional: Suppress Zeros (Boolean Yes = 1)|
  |`pSuppressConsol`|Numeric|`1`|Optional: Suppress Calcs (Boolean Yes = 1)|
  |`pSuppressRules`|Numeric|`1`|Optional: Suppress Rules (Boolean Yes = 1)|
  ## Full Process Dependencies
Process doesn't call any dependencies.  
