## Description (from remarks)
This process will back up the Data Directory  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pSrcDir`|String|`.`|Required: Source Directory to Backup|
  |`pTgtDir`|String||Required: Destination Directory for Backup|
  ## Full Process Dependencies
[}Bedrock.Server.SaveDataAll](}Bedrock.Server.SaveDataAll)  
