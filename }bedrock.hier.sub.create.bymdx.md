## Description (from docstring)
   
 This process will Create a dynamic subset from an MDX expression that evaluates to a non-empty set in the specified dimension.  
     
**Use Case:**    Intended for Production & Development 1. Create a dynamic subset for use in a view      
**Note:**     
 Naturally, valid dimension name (`pDim`) are mandatory otherwise the process will abort.  
 If the MDX does not compile or produces an empty set, the process will error.  
 If convert to static (`pConvertToStatic`) is set to 1 then the MDX subset will be replaced by a static subset.  
 Global Variables  Constants ###  LogOutput parameters  Validate Parameters ###  Validate dimension  A hierarchy has been passed as dimension. Handle the input error by splitting dim:hier into dimension & hierarchy  Validate hierarchy  Validate subset  Validate MDX  Create Subset ###  If subset is to remain dynamic then just create it  If subset if to be converted to static then create temp MDX subset for processing Modify MDX to exclude empty MDX error      
**Note:**    it is unlikley that the temp subset would already exist as it has a random number        in it's name. However, the check is included in case the random number generator comes        up with the same number twice in seperate process executions  End Prolog ###  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pDim`|String||Required: Dimension name|
  |`pHier`|String||Optional: Hierarchy name (default if blank = same named hierarchy)|
  |`pSub`|String||Required: Subset name|
  |`pMDXExpr`|String||Required: Valid MDX Expression for Specified Dimension|
  |`pConvertToStatic`|Numeric|`1`|Optional: Bolean: 1 = True (convert to static subset)|
  ## Full Process Dependencies
[}bedrock.hier.sub.clone](}bedrock.hier.sub.clone)  
