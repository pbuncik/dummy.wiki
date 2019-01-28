## Description
This process will create Attributes to the dimension from a file.  
the file format is as per the dimension export file applied to an }ElementsAttributes dimension  
## Parameters
|Parameter|Data Type|Default|Explanation|
|---|:-:|:-:|---|
|pLogOutput|Numeric|0|Optional: write parameters and action summary to server message log (Boolean True = 1)|
|pDim|String||Required: dimension name|
|pSrcDir|String||Required: Source Directory|
|pSrcFile|String||Required: Source File Name|
|pTitleRows|Numeric|1|Oprional: Number of Title Rows to Skip (default = 1)|
|pDelim|String|,|Optional: File Delimiter Character (Default=comma, exactly 3 digits = ASCII code)|
|pQuote|String|"|Optional: Quote Character (default=Double Quote)|
