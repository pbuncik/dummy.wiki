## Description (from docstring)
   
 This process will create a new hierarchy `pHier` in target dimension `pDim`.  
     
**Use Case:**    Intended for Development but could be used in production too.  
 1. Create a new hierarchy for testing.  
 2. Create a new hierarchy to reflect new business needs.  
     
**Note:**     
 If dimension `pDim` doesn't exist, it will be created.  
 Global Variables  Constants ###  LogOutput parameters  Validate Parameters ###  A hierarchy has been passed as dimension. Handle the input error by splitting dim:hier into dimension & hierarchy Creating Dimension  Set up hierachy Creating Hierarchy  End Prolog ###  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pDim`|String||Required: Dimension|
  |`pHier`|String||Optional: Hierarchy|
  ## Full Process Dependencies
Process doesn't call any dependencies.  
