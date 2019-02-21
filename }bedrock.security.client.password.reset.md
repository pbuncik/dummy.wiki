## Description (from docstring)
   
 This process can be used by admins to reset a client password.  
     
**Use Case:**    Intended for production.  
 1. When a user has forgotten his/her password this TI can be used to reset it.  
     
**Note:**     
 Naturally, a valid client(s) (`pClient`) is mandatory otherwise the process will abort.  
 Multiple clients can be specified seperated by a delimiter.  
 It has to be run by an ADMIN person otherwsie it will abort.  
Global Variables  Constants ###  Validate Parameters ###  If blank delimiter specified then convert to default  If no clients have been specified then terminate process  Check if the person executing the process has admin rights  Check for errors before continuing  Split `pClient` into individual clients and reset password ###  Don't attempt to update a blank client  Wildcard search string If the wilcardsearch is *String, below code will get executed  If a delimited list of client names includes wildcards then we may have to re-use the subset multiple times  temp subset, therefore no need to destroy in epilog If the wilcardsearch is String*, below code will get executed  If a delimited list of client names includes wildcards then we may have to re-use the subset multiple times  temp subset, therefore no need to destroy in epilog If the wilcardsearch is *String*, below code will get executed  If a delimited list of Client names includes wildcards then we may have to re-use the subset multiple times  temp subset, therefore no need to destroy in epilog  End Prolog ###  
## Process Parameters
  
|Parameter|Data Type|Default|Prompt Text|
  |---|:-:|:-:|---|
  |`pLogOutput`|Numeric|`0`|Optional: write parameters and action summary to server message log (Boolean True = 1)|
  |`pClient`|String||Required: Clients (Separated by delimiter (e.g. Client1&Client2), Accepts Wild card (e.g. *Client,*Client*, Client*))|
  |`pPassword`|String||Required: New Password|
  |`pDelim`|String|`&`|Optional: Delimiter character|
  ## Full Process Dependencies
Process doesn't call any dependencies.  
