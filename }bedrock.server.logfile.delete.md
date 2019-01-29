## Description (from remarks)
~~Join the bedrock TM1 community on GitHub https://github.com/cubewise-code/bedrock Ver 4.0~~##  
## Parameters
|Parameter|Data Type|Default|Prompt Text|
|---|:-:|:-:|---|
|`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
|`pTgtDir`|String|``|Required: Log file directory. (Blank = from TM1 configuration file)|
|`pLogDays`|Numeric|`7`|Required: The number of days to retain log Files|
|`pErrorDays`|Numeric|`21`|Required: The number of day to retain TM1 Error Logs|
|`pBedrockDays`|Numeric|`7`|Required: The number of days to retain Bedrock Debug Files|
|`pCSVDays`|Numeric|`7`|Required: The number of days to retain CSV files|
## Full Process Dependencies
[}bedrock.server.savedataall](}bedrock.server.savedataall)  
