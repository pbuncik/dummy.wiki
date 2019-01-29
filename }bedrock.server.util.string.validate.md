## Description (from remarks)
~~Join the bedrock TM1 community on GitHub https://github.com/cubewise-code/bedrock Ver 4.0~~##  
## Parameters
|Parameter|Data Type|Default|Prompt Text|
|---|:-:|:-:|---|
|`pLogOutput`|Numeric|`1`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
|`pInputString`|String|``|Required: Element name to validate and update if necessary|
|`pUndesirableFileSystem`|String|`/|\>"<:?*`|Optional: Undesirable characters for file system (e.g. /|\>"<:?* )|
|`pUndesirable1st`|String|`'+-[]@!{}%`|Optional: Undesirable 1st characters (e.g. '+-[]@!{}% )|
|`pChanges`|String|`\,B Slash&/,F Slash&|, &-,Minus&+,Plus&>,greater than&<,less than`|Optional: String showing what to change. Replaces with pReplaceIfNotFound if blank.|
|`pReplaceIfNotFound`|String|`_`|Optional: Replace ndesirable character with this if not specified in pChanges above (blank will delete)|
|`pDelim`|String|`&`|Required: Delimiter between definitions|
|`pSeperator`|String|`,`|Required: Seperator between current & desired|
|`pMode`|Numeric|`3`|Required: 1=Validate for File System only, 2=Validate for 1st only, 3=Validate Fully|
## Full Process Dependencies
Process doesn't call any dependencies.  
