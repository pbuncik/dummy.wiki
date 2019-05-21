## Description
 This process will create a client with full setup  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutPut`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pClients`|String||Required: List of Clients Seperated by Delimiter|
  |`pGroups`|String||Required: List of Groups Seperated by Delimiter|
  |`pPassword`|String||Required: Initial Password|
  |`pMaxPorts`|Numeric|`5`|Optional: Maximum Ports|
  |`pDelim`|String|`&`|Optional: Delimiter Character|
  ## Full Process Dependencies
  
|Process|ExecuteProcess|RunProcess|
  |---|:-:|:-:|
  |[`}bedrock.security.client.create`](}bedrock.security.client.create)|Y|N|
  |[`}bedrock.security.client.group.assign`](}bedrock.security.client.group.assign)|Y|N|
  ## Full Cube Dependencies
Process doesn't have any cube dependencies.  
