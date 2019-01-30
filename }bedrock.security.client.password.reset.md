## Description (from remarks)
This process can be used by admins to reset a client password.  
If called from a workbook/websheet in conjunction with the TM1User function can also be used by users to change their password  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pClient`|String||Required: Clients (Separated by delimiter (e.g. Client1&Client2), Accepts Wild card (e.g. *Client,*Client*, Client*))|
  |`pPassword`|String||Required: New Password|
  |`pDelim`|String|`&`|Optional: Delimiter character|
  ## Full Process Dependencies
Process doesn't call any dependencies.  
