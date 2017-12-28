Catergory | Syntax | Explain | Example
------------ | ------------- | ------------- | -------------
Events | evt "team won points" | When a team won points | 
Events | evt "team lost points" | When a team lost points | 
Events | evt "team's points reset" | When a team has reset points | 
Events | evt "mini game created" | When a mini created | 
Events | evt "mini game created" | When a mini game deleted | 
Events | evt "team created" | When a team created | 
Events | evt "team deleted" | When a team deleted | 
Events | evt "player joined team" | When a player joined team | 
Events | evt "player left team" | When a player left team | 
Events | evt "player joined mini game" | When a player joined a mini game | 
Events | evt "player left mini game" | When a player left a mini game | 
Effects | create [a] team named %string% with min[imum] [player] %integer% max[imum] [player] %integer% for mini game %string% | Create a Team | 
Effects | remove [the] team named %string% from [the] mini game %string% | Remove a Team | 
Effects | create [a] mini game named %string% with min[imum] [player] %integer% max[imum] [player] %integer% | Create a mini game | 
Effects | remove [the] mini game %string% | Delete a mini game | 
Effects | make %player% join team %string% from %string% | Make join a player a team | 
Effects | make %player% leave team %string% from %string% | Make leave a player a team | 
Effects | make %player% join [the] mini game %string% | Make join a player from a mini game | 
Effects | make %player% leave [the] mini game %string% | Make leave a player from mini game | 
Effects | add %integer% point[s] for [the] team %string% from %string% | Add points for a team | 
Effects | remove %integer% point[s] from [the] team %string% from %string% | Remove points from a team | 
Effects | reset point[s] for [the] team %string% from %string% | Reset points for a team | 
Expressions | [the] mini game of %player% | Set a variable to a team | 
Expressions | random team from %string% | Set a variable to a random team | 
Conditions | [the] team of %player% from [the mini game] %string% | Check if a player is in a team | 
Conditions | [the] mini game of %player% | Check if a player is in a mini game | 
Conditions | number of points of [the] team %string% from %string% (= or < or > or >= or <= or !=) %integer% | Check if a player is in a mini game | 
Loop | all players from team %string% of %string% | All players in a team | 