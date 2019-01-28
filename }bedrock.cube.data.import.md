## Description
This process will load a CSV text file to the specified cube  
## Parameters
|Parameter|Data Type|Default|Explanation|
|---|:-:|:-:|---|
|pLogOutput|Numeric|0|Optional: write parameters and action summary to server message log (Boolean True = 1)|
|pSrcDir|String||Required: Source Directory|
|pSrcFile|String||Required: Source File|
|pCube|String||Required: Target Cube|
|pDim|String||Optional: Dimension|
|pSrcEle|String||Optional: Source Element ( Only required if a Dimension is used.)|
|pTgtEle|String||Optional: Target Element (Only required if Dimension is used.)|
|pTitleRows|Numeric|1|Required: Number of Title Rows to Skip|
|pDelim|String|,|Required: AsciiOutput delimiter character (Default=comma, exactly 3 digits = ASCII code)|
|pQuote|String|"|Required: Quote (Default=double quote)|
|pCumulate|Numeric|0|Required: Accumulate Amounts (0 = Overwrite values, 1 = Accumulate values)|
|pCubeLogging|Numeric|0|Required: Cube Logging (0 = No transaction logging, 1 = Logging of transactions)|
