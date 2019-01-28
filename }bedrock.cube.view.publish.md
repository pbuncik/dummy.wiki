## Description
This process converts a private view to a public view for the named client.  
If the view contains private subsets they must also be made public or the  
view publish will fail.  
## Parameters
|Parameter|Data Type|Default|Explanation|
|---|:-:|:-:|---|
|pLogOutput|Numeric|0|Optional: write parameters and action summary to server message log (Boolean True = 1)|
|pClient|String||Required: Client Name|
|pCube|String||Required: Cube Name|
|pView|String||Required: Private View Name|
|pSubPublish|Numeric|1|Optional: Publish Private Subsets? (Boolean 1=Yes)|
|pOverwrite|Numeric|0|Optional: Overwrite Existing Named View? (Boolean 1=Yes)|
