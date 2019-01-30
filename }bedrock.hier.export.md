## Description (from remarks)
This process will Export all Dimension elements to a File.  
Global Variables  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pDim`|String||Required: Dimension|
  |`pHier`|String||Optional: Hierarchy (defaults to dimension name if blank)|
  |`pTgtDir`|String||Optional: Target Directory Path (defaults to Error File Directory)|
  |`pTgtFile`|String||Optional: Target File Name (defaults to Dimension Hierarchy_Export.csv if blank)|
  |`pTitleRecord`|Numeric|`1`|Required: Boolean 1 = Yes - Include header row|
  |`pDelim`|String|`,`|Optional: AsciiOutput delimiter character (Default=comma, exactly 3 digits = ASCII code)|
  |`pQuote`|String|`"`|Optional: AsciiOutput quote character (Default=double quote)|
  |`pLegacy`|Numeric|`0`|Required: Boolean 1 = Legacy format|
  ## Full Process Dependencies
Process doesn't call any dependencies.  
