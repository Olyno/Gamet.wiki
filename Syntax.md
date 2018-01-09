<table>
    <tbody>
        <tr>
            <th>
                test
            </th>
        </tr>
    </tbody>
</table>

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
Effects | create [a] team named %string% with min[imum] [player] %integer% max[imum] [player] %integer% for mini game %string% | Create a Team | create team named "Blue" with minimum player 2 maximum player 4 for mini game "Test"
Effects | remove [the] team named %string% from [the] mini game %string% | Remove a Team | remove team named "Blue" from mini game "Test"
Effects | create [a] mini game named %string% with min[imum] [player] %integer% max[imum] [player] %integer% | Create a mini game | create mini game named "Test" with minimum player 10 maximum player 20
Effects | remove [the] mini game %string% | Delete a mini game | remove the mini game "Test"
Effects | make %player% join team %string% from %string% | Make join a player a team | make player join team "Blue" from "Test"
Effects | make %player% leave team %string% from %string% | Make leave a player a team | make player leave team "Blue" from "Test"
Effects | make %player% join [the] mini game %string% | Make join a player from a mini game | make player join the mini game "Test"
Effects | make %player% leave [the] mini game %string% | Make leave a player from mini game | make player leave the mini game "Test"
Effects | add %integer% point[s] for [the] team %string% from %string% | Add points for a team | add 5 points for the team "Blue" from "Test"
Effects | remove %integer% point[s] from [the] team %string% from %string% | Remove points from a team | remove 5 points from the team "Blue" from "Test"
Effects | reset point[s] for [the] team %string% from %string% | Reset points for a team | reset points for the team "Blue" from "Test"
Effects | set spawn of [the] team %string% from [the mini game] %string% to %location% | Set spawn of a team | 
Effects | set spawn of [the mini game] %string% to %location% | Set spawn of a mini-game | 
Conditions/Expressions | number of points of [the] team %string% from %string% | Number of point of a team | if number of points of team "Blue" from "Test" = 5
Conditions/Expressions | [the] team of %player% from [the mini game] %string% | Team of player | if team of %player% from "Test" is "Blue"
Conditions/Expressions | spawn of [the] team %string% from [the mini game] %string% | Spawn of a team | if spawn of the team "Blue" from "Test" is location(0, 0, 0, world)
Conditions/Expressions | spawn of [the mini game] %string% | Spawn of a mini-game | if spawn of "Test" is location(0, 0, 0, world)
Expressions | [a] random team from %string% | Set a variable to a random team | set {_random} to a random team from "Test"
Loop | all players from team %string% of %string% | All players in a team | loop all players from team "Blue" of "Test"
Loop | all players from %string% | All players in a mini-game | loop all players from "Test"
Loop | all team[s] from %string% | All teams from mini-game | loop all teams from "Test"
Loop | all mini[s][-]game[s] | All minis-game | loop all minis-games