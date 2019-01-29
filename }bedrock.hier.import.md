## Description (from remarks)
~~Join the bedrock TM1 community on GitHub https://github.com/cubewise-code/bedrock Ver 4.0~~##  
## Parameters
|Parameter|Data Type|Default|Prompt Text|
|---|:-:|:-:|---|
|`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
|`pDim`|String|``|Required: Dimension|
|`pHier`|String|``|Optional: Target Hierarchy (defaults to dimension name if blank)|
|`pSrcDir`|String|``|Optional: Source Directory Path (defaults to Error File Directory)|
|`pSrcFile`|String|``|Optional: Source File Name (defaults to 'Dimension Hierarchy _Export.csv' if blank)|
|`pDelim`|String|`,`|Optional: AsciiOutput delimiter character (Default=comma, exactly 3 digits = ASCII code)|
|`pQuote`|String|`"`|Optional: AsciiOutput quote character (Default=double quote)|
|`pLegacy`|Numeric|`0`|Required: Boolean 1 = Legacy format|
## Full Process Dependencies
[}bedrock.hier.create](}bedrock.hier.create)  
