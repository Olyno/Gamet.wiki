###### Events

##On team won points

When a team won points.

<details>
    <summary>Syntax</summary>
    <pre>evt "team won points"</pre>
</details>
<details>    
    <summary>Example</summary>
    <pre>Nothing</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
        </tr>
    </tbody>
</table>

##On team lost point(s)

When a team lost point(s).

<details>
    <summary>Syntax</summary>
    <pre>evt "team lost points"</pre>
</details>
<details>    
    <summary>Example</summary>
    <pre>Nothing</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
        </tr>
    </tbody>
</table>

##On team's points reset

When a team has reset points.

<details>
    <summary>Syntax</summary>
    <pre>evt "team's points reset"</pre>
</details>
<details>    
    <summary>Example</summary>
    <pre>Nothing</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
        </tr>
    </tbody>
</table>

##On mini game created

When a mini is created.

<details>
    <summary>Syntax</summary>
    <pre>evt "mini game created"</pre>
</details>
<details>    
    <summary>Example</summary>
    <pre>Nothing</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
        </tr>
    </tbody>
</table>

##On mini game deleted

When a mini-game is deleted.

<details>
    <summary>Syntax</summary>
    <pre>evt "mini game deleted"</pre>
</details>
<details>    
    <summary>Example</summary>
    <pre>Nothing</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
        </tr>
    </tbody>
</table>

##On team is created

When a team is created.

<details>
    <summary>Syntax</summary>
    <pre>evt "team created"</pre>
</details>
<details>    
    <summary>Example</summary>
    <pre>Nothing</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
        </tr>
    </tbody>
</table>

##On team is deleted

When a team is deleted.

<details>
    <summary>Syntax</summary>
    <pre>evt "team deleted"</pre>
</details>
<details>    
    <summary>Example</summary>
    <pre>Nothing</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
        </tr>
    </tbody>
</table>

##On player join a team

When a player has joined team.

<details>
    <summary>Syntax</summary>
    <pre>evt "player joined team"</pre>
</details>
<details>    
    <summary>Example</summary>
    <pre>Nothing</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
        </tr>
    </tbody>
</table>

##On player left a team

When a player left team.

<details>
    <summary>Syntax</summary>
    <pre>evt "player left team"</pre>
</details>
<details>    
    <summary>Example</summary>
    <pre>Nothing</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
        </tr>
    </tbody>
</table>

##On player has joined a mini-game

When a player joined a mini game.

<details>
    <summary>Syntax</summary>
    <pre>evt "player joined mini game"</pre>
</details>
<details>    
    <summary>Example</summary>
    <pre>Nothing</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
        </tr>
    </tbody>
</table>

##On player left a mini-game

When a player left a mini game.

<details>
    <summary>Syntax</summary>
    <pre>evt "player left mini game"</pre>
</details>
<details>    
    <summary>Example</summary>
    <pre>Nothing</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
        </tr>
    </tbody>
</table>

###### Effects

##Create a mini game

Create a mini-game.

<details>
    <summary>Syntax</summary>
    <pre>create [a] mini game named %string% with min[imum] [player] %integer% max[imum] [player] %integer%</pre>
</details>
<details>    
    <summary>Example</summary>
    <pre>create mini game named "Test" with minimum player 10 maximum player 20</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
        </tr>
    </tbody>
</table>

##Delete a mini game

Delete a mini-game.

<details>
    <summary>Syntax</summary>
    <pre>remove [the] mini game %string%</pre>
</details>
<details>    
    <summary>Example</summary>
    <pre>remove the mini game "Test"</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
        </tr>
    </tbody>
</table>

##Create a Team

Create a team for a mini-game.

<details>
    <summary>Syntax</summary>
    <pre>create [a] team named %string% with min[imum] [player] %integer% max[imum] [player] %integer% for mini game %string%</pre>
</details>
<details>    
    <summary>Example</summary>
    <pre>create team named "Blue" with minimum player 2 maximum player 4 for mini game "Test"</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
        </tr>
    </tbody>
</table>

##Remove a Team

Remove a team from a mini-game.

<details>
    <summary>Syntax</summary>
    <pre>remove [the] team named %string% from [the] mini game %string%</pre>
</details>
<details>    
    <summary>Example</summary>
    <pre>remove team named "Blue" from mini game "Test"</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
        </tr>
    </tbody>
</table>

##Make join a player a team

Make join a player the team of a mini-game.

<details>
    <summary>Syntax</summary>
    <pre>make %player% join team %string% from %string%</pre>
</details>
<details>    
    <summary>Example</summary>
    <pre>make player join team "Blue" from "Test"</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
        </tr>
    </tbody>
</table>

##Make leave a player a team

Make leave a player a team from a mini-game.

<details>
    <summary>Syntax</summary>
    <pre>make %player% leave team %string% from %string%</pre>
</details>
<details>    
    <summary>Example</summary>
    <pre>make player leave team "Blue" from "Test"</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
        </tr>
    </tbody>
</table>

##Make join a player from a mini game

Make join a player from a mini game of a mini-game.

<details>
    <summary>Syntax</summary>
    <pre>make %player% join [the] mini game %string%</pre>
</details>
<details>    
    <summary>Example</summary>
    <pre>make player join the mini game "Test"</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
        </tr>
    </tbody>
</table>

##Make leave a player from mini game

Make leave a player from a mini game.

<details>
    <summary>Syntax</summary>
    <pre>make %player% leave [the] mini game %string%</pre>
</details>
<details>    
    <summary>Example</summary>
    <pre>make player leave the mini game "Test"</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
        </tr>
    </tbody>
</table>

##Add points for a team

Add points for a team of a mini game.

<details>
    <summary>Syntax</summary>
    <pre>add %integer% point[s] for [the] team %string% from %string%</pre>
</details>
<details>    
    <summary>Example</summary>
    <pre>add 5 points for the team "Blue" from "Test"</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
        </tr>
    </tbody>
</table>

##Remove points from a team

Remove points from a team of a mini game.

<details>
    <summary>Syntax</summary>
    <pre>remove %integer% point[s] from [the] team %string% from %string%</pre>
</details>
<details>    
    <summary>Example</summary>
    <pre>remove 5 points from the team "Blue" from "Test"</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
        </tr>
    </tbody>
</table>

##Reset points for a team

Reset points for a team of a mini game.

<details>
    <summary>Syntax</summary>
    <pre>reset point[s] for [the] team %string% from %string%</pre>
</details>
<details>    
    <summary>Example</summary>
    <pre>reset points for the team "Blue" from "Test"</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
        </tr>
    </tbody>
</table>

##Set spawn of a team

Set spawn of a team of a mini game.

<details>
    <summary>Syntax</summary>
    <pre>set spawn of [the] team %string% from [the mini game] %string% to %location%</pre>
</details>
<details>    
    <summary>Example</summary>
    <pre>Nothing</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
        </tr>
    </tbody>
</table>

##Set spawn of a mini-game

Set spawn of a mini-game.

<details>
    <summary>Syntax</summary>
    <pre>set spawn of [the mini game] %string% to %location%</pre>
</details>
<details>    
    <summary>Example</summary>
    <pre>Nothing</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
        </tr>
    </tbody>
</table>

###### Conditions/Expressions

##Number of point of a team

Number of point of a team of a mini game.

<details>
    <summary>Syntax</summary>
    <pre>number of points of [the] team %string% from %string%</pre>
</details>
<details>    
    <summary>Example</summary>
    <pre>if number of points of team "Blue" from "Test" = 5</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
        </tr>
    </tbody>
</table>

##Team of player

Team of player of a mini game.

<details>
    <summary>Syntax</summary>
    <pre>[the] team of %player% from [the mini game] %string%</pre>
</details>
<details>    
    <summary>Example</summary>
    <pre>if team of %player% from "Test" is "Blue"</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
        </tr>
    </tbody>
</table>

##Spawn of a team

Spawn of a team of a mini game.

<details>
    <summary>Syntax</summary>
    <pre>spawn of [the] team %string% from [the mini game] %string%</pre>
</details>
<details>    
    <summary>Example</summary>
    <pre>if spawn of the team "Blue" from "Test" is location(0, 0, 0, world)</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
        </tr>
    </tbody>
</table>

##Spawn of a mini-game

Spawn of a mini-game.

<details>
    <summary>Syntax</summary>
    <pre>spawn of [the mini game] %string%</pre>
</details>
<details>    
    <summary>Example</summary>
    <pre>if spawn of "Test" is location(0, 0, 0, world)</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
        </tr>
    </tbody>
</table>

###### Expressions

##Random team

Set a variable to a random team.

<details>
    <summary>Syntax</summary>
    <pre>[a] random team from %string%</pre>
</details>
<details>    
    <summary>Example</summary>
    <pre>set {_random} to a random team from "Test"</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
        </tr>
    </tbody>
</table>

##Random team

Set a variable to a random team.

<details>
    <summary>Syntax</summary>
    <pre>[a] random team from %string%</pre>
</details>
<details>    
    <summary>Example</summary>
    <pre>if number of points of team "Blue" from "Test" = 5</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
        </tr>
    </tbody>
</table>

###### Loops

##All players of a team

All players of a team of a mini game.

<details>
    <summary>Syntax</summary>
    <pre>all players from team %string% of %string%</pre>
</details>
<details>    
    <summary>Example</summary>
    <pre>loop all players from team "Blue" of "Test"</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
        </tr>
    </tbody>
</table>

##All players of a team

All players of a mini game.

<details>
    <summary>Syntax</summary>
    <pre>all players from %string%</pre>
</details>
<details>    
    <summary>Example</summary>
    <pre>loop all players from "Test"</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
        </tr>
    </tbody>
</table>

##All teams

All teams of a mini game.

<details>
    <summary>Syntax</summary>
    <pre>all team[s] from %string%</pre>
</details>
<details>    
    <summary>Example</summary>
    <pre>loop all teams from "Test"</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
        </tr>
    </tbody>
</table>

##All mini games

All mini game.

<details>
    <summary>Syntax</summary>
    <pre>all mini[s][-]game[s]</pre>
</details>
<details>    
    <summary>Example</summary>
    <pre>loop all minis-games</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
        </tr>
    </tbody>
</table>