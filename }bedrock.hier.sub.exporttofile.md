## Description (from remarks)
This process will Export a dimension subset to a file.  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pDim`|String||Dimension|
  |`pHier`|String||Hierarchy|
  |`pSub`|String||Subset|
  |`pTgtDir`|String||Target Directory Path|
  |`pTgtFile`|String||Target File Name (Default Extension .csv)|
  |`pTitleRecord`|Numeric|`1`|Boolean: 1 = Yes include header row|
  |`pDelim`|String|`,`|Optional: AsciiOutput delimiter character (Default=comma, exactly 3 digits = ASCII code)|
  |`pQuote`|String|`"`|Optional: AsciiOutput quote character (Default=double quote)|
  ## Full Process Dependencies
Process doesn't call any dependencies.  
