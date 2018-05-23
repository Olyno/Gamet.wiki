<h2>Expressions</h2>

<h3>Number of point of a team</h3>

Number of point of a team of a mini game.

<details>
    <summary>Syntax</summary>
    Version 1.0:
    <pre>number of points of [[the] team] %string% from [[the] mini[s](-| )game[s]] %string%</pre>
    Version 1.3:
    <pre>point[s] (of|for) [[the] team] %string% (from|of) [[the] mini[s](-| )game[s]] %string%</pre>
    In this version, you can get the number of points of a team or/and a mini game with the same syntax. Also, it's now a expression.
</details>

<details>
    <summary>Example</summary>
    Version 1.0:
    <pre>if number of points of team "Blue" from "Test" = 5</pre>
    Version 1.3:
    <pre>set {_number} to points of team "Blue" from "Test"</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
            <th>
                <div title="Type of this syntax.">Expression</div>
            </th>
        </tr>
        <tr>
            <th>
                <div title="Update of this syntax at this version.">New syntax</div>
            </th>
            <td>1.3</td>
            <th>
                <div title="Type of this syntax.">Expression</div>
            </th>
        </tr>
    </tbody>
</table>

<h3>Team of player</h3>

Team of player of a mini game.

<details>
    <summary>Syntax</summary>
    Version 1.0:
    <pre>[[the] team] of %player% from [[the] mini game] %string%</pre>
    Version 1.3:
    <pre>(0¦[the] team|1¦[the] mini[s](-| )game[s]) of %player%</pre>
    In this version, you needn't precise the name of the min game for get the team of player.
</details>

<details>
    <summary>Example</summary>
    Version 1.0:
    <pre>if team of player from "Test" is "Blue"</pre>
    Version 1.3:
    <pre>if team of player is "Blue"</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
            <th>
                <div title="Type of this syntax.">Expression</div>
            </th>
        </tr>
        <tr>
            <th>
                <div title="Update of this syntax at this version.">New syntax</div>
            </th>
            <td>1.3</td>
            <th>
                <div title="Type of this syntax.">Expression</div>
            </th>
        </tr>
    </tbody>
</table>

<h3>Spawn of a team</h3>

Spawn of a team of a mini game.

<details>
    <summary>Syntax</summary>
    Version 1.0:
    <pre>spawn of [[the] team] %string% from [[the] mini game] %string%</pre>*
    Version 1.3:
    <pre>spawn [of [[the] team] %-string%] (of|from) [[the] mini[s](-| )game[s]] %string%</pre>
    In this version, you can set the spawn of a team and/or the mini game with the same syntax.
</details>

<details>
    <summary>Example</summary>
    Version 1.1:
    <pre>if spawn of the team "Blue" from "Test" is location(0, 0, 0, world)</pre>
    Version 1.3:
    <pre>set {_spawn::*} to spawn of the team "Blue" from "Test"

{_spawn::1} = world
{_spawn::2} = x
{_spawn::3} = y
{_spawn::4} = z
{_spawn::5} = yaw
{_spawn::6} = pitch</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.1</td>
            <th>
                <div title="Type of this syntax.">Expression</div>
            </th>
        </tr>
        <tr>
            <th>
                <div title="Update of this syntax at this version.">New syntax</div>
            </th>
            <td>1.3</td>
            <th>
                <div title="Type of this syntax.">Expression</div>
            </th>
        </tr>
    </tbody>
</table>

<h3>Spawn of a mini-game</h3>

Spawn of a mini-game.

<details>
    <summary>Syntax</summary>
    Version 1.1:
    <pre>spawn of [[the] mini game] %string%</pre>
    Version 1.3:
    <pre>spawn [of [[the] team] %-string%] (of|from) [[the] mini[s](-| )game[s]] %string%</pre>
    In this version, you can set the spawn of a team and/or the mini game with the same syntax. Also, it's now a expression.
</details>

<details>
    <summary>Example</summary>
    Version 1.1:
    <pre>if spawn of "Test" is location(0, 0, 0, world)</pre>
    Version 1.3:
    <pre>set {_spawn::*} to spawn of the team "Blue" from "Test"
    
{_spawn::1} = world
{_spawn::2} = x
{_spawn::3} = y
{_spawn::4} = z
{_spawn::5} = yaw
{_spawn::6} = pitch</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.1</td>
            <th>
                <div title="Type of this syntax.">Expression</div>
            </th>
        </tr>
        <tr>
            <th>
                <div title="Update of this syntax at this version.">New syntax</div>
            </th>
            <td>1.3</td>
            <th>
                <div title="Type of this syntax.">Expression</div>
            </th>
        </tr>
    </tbody>
</table>

<h3>Random team</h3>

Get a random team.

<details>
    <summary>Syntax</summary>
    Version 1.0:
    <pre>[a] random team from [[the] mini[s](-| )game[s]] %string%</pre>
</details>

<details>
    <summary>Example</summary>
    Version 1.0:
    <pre>set {_randomteam} to random team from "Test"</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
            <th>
                <div title="Type of this syntax.">Expression</div>
            </th>
        </tr>
    </tbody>
</table>

<h3>Event-team and Event-mini game</h3>

Get the last event with a team or mini game.

<details>
    <summary>Syntax</summary>
    Version 1.3:
    <pre>event-mini(-| |)game</pre>
    <pre>event(-| )team</pre>
</details>

<details>
    <summary>Example</summary>
    Version 1.3:
    <pre>set {_randomteam} to event-team</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.3</td>
            <th>
                <div title="Type of this syntax.">Expression</div>
            </th>
        </tr>
    </tbody>
</table>

<h3>Friends group</h3>

Add player to a friends group, or remove him. You can delete too the friend group.

<details>
    <summary>Syntax</summary>
    Version 1.3:
    <pre>[friends] group [with owner %-player%]</pre>
</details>

<details>
    <summary>Example</summary>
    Version 1.3:
    <pre>add player to friend group with owner ("AlexLew" parsed as player)</pre>
    <pre>remove player from friend group with owner ("AlexLew" parsed as player)</pre>
    <pre>delete friend group with owner ("AlexLew" parsed as player)</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.3</td>
            <th>
                <div title="Type of this syntax.">Expression</div>
            </th>
        </tr>
    </tbody>
</table>