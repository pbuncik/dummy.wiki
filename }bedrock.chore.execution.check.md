## Description
This process will quit a chore if any time bound conditions which define when the chore should NOT run are met.  
The intention is to only quit on scheduled execution. The checks are bypassed if a chore is manually executed by a user. This is done by checking the `TM1User` function.  
Time conditions are checked in the following order of priority:  
- Days in month when chore is allowed to run (blank = no restriction on allowed days of month)  
- Days in week when chore is allowed to run (blank = no restriction on allowed weekdays)  
- Time of day when chore is allowed to run (blank = no time-bound restrictions)  
## Parameters
|Parameter|Data Type|Default|Explanation|
|---|:-:|:-:|---|
|pLogOutput|Numeric|0|Optional: write parameters and action summary to server message log (Boolean True = 1)|
|pMonthDays|String||Optional: Delimited string of days in month as dd e.g. 01 & 02 & 30 & 31 (Blank=All)|
|pWeekDays|String||Optional: Delimited string of days in week as ddd e.g. MON & WED (Blank=All)|
|pDelim|String|&|Optional: String array delimiter. Only 1 character allowed (Blank=&)|
|pStartTime|Numeric|0|Optional: Time to start running chore from in 24 hr time (at start of hour) (Blank=0)|
|pEndTime|Numeric|24|Optional: Time to finish chore being able to start in 24 hr time (Blank=24)|
