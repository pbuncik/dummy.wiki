## Description (from docstring)
   
 This process will delete clients.  
     
**Use Case:**    Intended for development and production.  
 1. Clean up users after go live.  
 2. Remove old employees from the system on termination.  
     
**Note:**     
 Naturally, a valid client(s) (`pClient`) is mandatory otherwise the process will abort:  
 - Multiple clients can be specified seperated by a delimiter.  
Global Variables  Constants ###  LogOutput parameters  Validate Parameters ###  If blank delimiter specified then convert to default  If no clients have been specified then terminate process  Split `pClient` into individual clients and delete ###  Wildcard search string If the wilcardsearch is *String, below code will get executed  If a delimited list of Client names includes wildcards then we may have to re-use the subset multiple times  temp subset, therefore no need to destroy in epilog If the wilcardsearch is String*, below code will get executed  If a delimited list of Client names includes wildcards then we may have to re-use the subset multiple times  temp subset, therefore no need to destroy in epilog If the wilcardsearch is *String*, below code will get executed  If a delimited list of Client names includes wildcards then we may have to re-use the subset multiple times  temp subset, therefore no need to destroy in epilog  End Prolog ###  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pClient`|String||Required: Clients (Separated by delimiter (e.g. Client1&Client2), Accepts Wild card (e.g. *Client,*Client*, Client*))|
  |`pDelim`|String|`&`|Optional: Delimiter|
  ## Full Process Dependencies
Process doesn't call any dependencies.  
