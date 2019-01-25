## Description  
This Bedrock TM1 TI will clone an existing cube. The dimensional structure of the cube is copied to the clone
cube. Data and/or rule calculated data point in the existing cube can be copied to the cloned cube. If a
existing view is nominated only the data in the view will be copied to the cloned cube. If no view is nominated
the entire cube is copied.

_Limited to a cube with a maximum of 27 dimensions._

## Process Parameters

| Parameter| Data Type| Default Explanation| 
|-|-|-|
|pSourceCube| String| The original cube name that is to be cloned.|
|pTargetCube| String| The name of the clone cube. If this parameter is blank the default clone cube name is the source cube name suffixed with '_Clone'. |
|pIncludeRules| Boolean| Clone the rules from the original cube to the clone cube. The clone process does not change the rules from the original cube. The clone rules should be reviewed to ensure cube references are correct after cloning.|
