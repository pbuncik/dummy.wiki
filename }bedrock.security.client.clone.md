## Description (from remarks)
~~Join the bedrock TM1 community on GitHub https://github.com/cubewise-code/bedrock Ver 4.0~~##  
## Parameters
|Parameter|Data Type|Default|Prompt Text|
|---|:-:|:-:|---|
|`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
|`pSrcClient`|String|``|Required: Source Client|
|`pTgtClient`|String|``|Required: List of Target Clients Seperated by Delimiter|
|`pMode`|String|`REPLACE`|Optional: Mode REPLACE or ADD (default = REPLACE)|
|`pDelim`|String|`&`|Optional: Delimiter (if a list of target users)|
## Full Process Dependencies
[}bedrock.security.client.create](}bedrock.security.client.create)  
