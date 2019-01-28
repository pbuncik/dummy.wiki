## Description
This process will assign security to specified object  
## Parameters
|Parameter|Data Type|Default|Explanation|
|---|:-:|:-:|---|
|pLogOutput|Numeric|0|Optional: write parameters and action summary to server message log (Boolean True = 1)|
|pGroup|String||Required: List of Groups Seperated by Delimiter|
|pObjectType|String||Required: Type of Object to Assign Security To (Application/Cube/Dimension/Process/Chore)|
|pObject|String||Required: List of Objects Seperated by Delimiter|
|pSecurityLevel|String||Required: Security Level (Read/Write/Admin/None)|
|pSecurityRefresh|String|No|Refresh Security? (Default = No)|
|pDelim|String|&|Optional: Delimiter|
