## Description (from docstring)
Global Variables Constants ### LogOutput parameters Validate Parameters ### Validate dimension A hierarchy has been passed as dimension. Handle the input error by splitting dim:hier into dimension & hierarchy Validate hierarchy Validate subset Validate MDX Create Subset ### If subset is to remain dynamic then just create it If subset if to be converted to static then create temp MDX subset for processing Modify MDX to exclude empty MDX error     
**Note:**    it is unlikley that the temp subset would already exist as it has a random number in it's name. However, the check is included in case the random number generator comes up with the same number twice in seperate process executions End Prolog ###  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pDim`|String||Required: Dimension|
  |`pHier`|String||Optional: Hierarchy|
  |`pSub`|String||Required: Subset|
  |`pMDXExpr`|String||Required: Valid MDX Expression for Specified Dimension|
  |`pConvertToStatic`|Numeric|`1`|Bolean: 1 = True (convert to static subset)|
  ## Full Process Dependencies
[}bedrock.hier.sub.clone](}bedrock.hier.sub.clone)  
