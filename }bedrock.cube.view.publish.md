## Description (from docstring)
 This process converts a private view to a public view for the named client.  
     
**Use Case:**    Intended for development/prototyping or production.  
1. Make private view public to enable public consumption.  
     
**Note:**     
 Naturally, a valid cube name (`pCube`) is mandatory otherwise the process will abort.  
 Also, a valid view name (`pView`) and client name (pClient) are mandatory otherwise the process will abort.  
 Additionally, this process must be run by the user publishing the private view; it canot be run by another user.  
 If the view contains private subsets they must also be made public or the view publish will fail.  
Global Variables  Constants ###  LogOutput parameters  Validate Parameters ###  Validate Cube  Validate view  No way to check if private view exists except via file system.  
 Could include data directory param and concatenate with user, cube and view to check  if private view exists to handle error in the case that private view does not exist  Check for valid view name, subset publish and overwrite parameters  If NOT overwriting current public view AND view of the same name exists then cause minor error ( major error if not handled )  
 Check for errors before continuing  Publish the view ( and any private subsets ) ###  End Prolog ###  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pCube`|String||Required: Cube Name|
  |`pView`|String||Required: Private View Name|
  |`pSubPublish`|Numeric|`1`|Optional: Publish Private Subsets? (Boolean 1=Yes)|
  |`pOverwrite`|Numeric|`0`|Optional: Overwrite Existing Named View? (Boolean 1=Yes)|
  ## Full Process Dependencies
Process doesn't call any dependencies.  
