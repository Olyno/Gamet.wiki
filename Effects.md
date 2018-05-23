<h2>Effects</h2>

<h3>Load mini game</h3>

Load a mini-game.

<details>
    <summary>Syntax</summary>
    <pre>load [[the] mini[s](-| )game[s] [named]] %string%</pre>
</details>

<details>
    <summary>Example</summary>
    <pre>load mini game named "Test"</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.2</td>
            <th>
                <div title="Type of this syntax.">Effect</div>
            </th>
        </tr>
    </tbody>
</table>

<h3>Create a mini game</h3>

Create a mini-game.

<details>
    <summary>Syntax</summary>
    Version 1.0:
    <pre>create [[the] mini[s](-| )game[s] [named]] %string%</pre>
    Version 1.3:
    <pre>create [[(a|the)] [team] [named] %-string% for] [[the] mini[s](-| )game[s] [named]] %string%</pre>
    In this version, you can creae a team and a mini game with the same syntax.
</details>

<details>
    <summary>Example</summary>
    <pre>create mini game named "Test"</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
            <th>
                <div title="Type of this syntax.">Effect</div>
            </th>
        </tr>
        <tr>
            <th>
                <div title="Update of this syntax at this version.">New syntax</div>
            </th>
            <td>1.3</td>
            <th>
                <div title="Type of this syntax.">Effect</div>
            </th>
        </tr>
    </tbody>
</table>

<h3>Delete a mini game</h3>

Delete a mini-game.

<details>
    <summary>Syntax</summary>
    <pre>remove [[the] mini[s](-| )game[s]] mini game %string%</pre>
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
            <th>
                <div title="Type of this syntax.">Effect</div>
            </th>
        </tr>
    </tbody>
</table>

<h3>Create a Team</h3>

Create a team for a mini-game.

<details>
    <summary>Syntax</summary>
    Version 1.0:
    <pre>create [a] team named %string% for [[the] mini[s](-| )game[s]] %string%</pre>
    Version 1.3:
    <pre>create [[(a|the)] [team] [named] %-string% for] [[the] mini[s](-| )game[s] [named]] %string%</pre>
    In this version, you can create a team and a mini game with the same syntax.
</details>

<details>
    <summary>Example</summary>
    <pre>create team named "Blue" for mini game "Test"</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
            <th>
                <div title="Type of this syntax.">Effect</div>
            </th>
        </tr>
        <tr>
            <th>
                <div title="Update of this syntax at this version.">New syntax</div>
            </th>
            <td>1.3</td>
            <th>
                <div title="Type of this syntax.">Effect</div>
            </th>
        </tr>
    </tbody>
</table>

<h3>Remove a Team</h3>

Remove a team from a mini-game.

<details>
    <summary>Syntax</summary>
    <pre>remove [the] team named %string% from [[the] mini[s](-| )game[s]] %string%</pre>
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
            <th>
                <div title="Type of this syntax.">Effect</div>
            </th>
        </tr>
    </tbody>
</table>

<h3>The minimum of player in mini game</h3>

Set the minimum of player of a mini game.

<details>
    <summary>Syntax</summary>
    Version 1.2:
    <pre>set [the] min[imum] [of] player (from|of) [[the] mini[s](-| )game[s]] %string% to %integer%</pre>
    Version 1.3:
    <pre>[the] min[imum] [of] [player] [(of|from) [team] %-string%] (from|of) [[the] mini[s](-| )game[s]] %string%</pre>
    In this version, you can set the minimum of player for the team and the mini game with the same syntax. Also, this syntax is a expression now.
</details>

<details>
    <summary>Example</summary>
    Version 1.2:
    <pre>set minimum of player to 2 of "Test"</pre>
    Version 1.3:
    <pre>set the minimum of player of mini game "Test" to 6</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.2</td>
            <th>
                <div title="Type of this syntax.">Effect</div>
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

<h3>The maximum of player in mini game</h3>

Set the maximum of player of a mini game.

<details>
    <summary>Syntax</summary>
    Version 1.2:
    <pre>set [the] max[imum] [of] player (from|of) [[the] mini[s](-| )game[s]] %string% to %integer%</pre>
    Version 1.3:
    <pre>[the] max[imum] [of] [player] [(of|from) [team] %-string%] (from|of) [[the] mini[s](-| )game[s]] %string%</pre>
    In this version, you can set the maximum of player for the team and the mini game with the same syntax. Also, this syntax is a expression now.
</details>

<details>
    <summary>Example</summary>
    Version 1.2:
    <pre>set maximum of player to 6 of "Test"</pre>
    Version 1.3:
    <pre>set maximum of player of "Test" to 6</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.2</td>
            <th>
                <div title="Type of this syntax.">Effect</div>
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

<h3>Set the minimum of player of a team from a mini game</h3>

Set the minimum of player of a team from a mini game.

<details>
    <summary>Syntax</summary>
    Version 1.2:
    <pre>set [the] min[imum] [of] player (of|from) %string% (from|of) [[the] mini[s](-| )game[s]] %string% to %integer%</pre>
    Version 1.3:
    <pre>[the] min[imum] [of] [player] [(of|from) [team] %-string%] (from|of) [[the] mini[s](-| )game[s]] %string%</pre>
    In this version, you can set the minimum of player for the team and the mini game with the same syntax. Also, this syntax is a expression now.
</details>

<details>
    <summary>Example</summary>
    Version 1.2, 1.3:
    <pre>set minimum of player of "Blue" from "Test" to 2</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.2</td>
            <th>
                <div title="Type of this syntax.">Effect</div>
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

<h3>Set the maximum of player of a team from a mini game</h3>

Set the maximum of player of a team from a mini game.

<details>
    <summary>Syntax</summary>
    Version 1.2:
    <pre>set [the] max[imum] [of] player (of|from) %string% (from|of) [[the] mini[s](-| )game[s]] %string% to %integer%</pre>
    Version 1.3:
    <pre>[the] min[imum] [of] [player] [(of|from) [team] %-string%] (from|of) [[the] mini[s](-| )game[s]] %string%</pre>
    In this version, you can set the maximum of player for the team and the mini game with the same syntax. Also, this syntax is a expression now.
</details>

<details>
    <summary>Example</summary>
    Version 1.2, 1.3
    <pre>set maximum of player of "Blue" from "Test" to 6</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.2</td>
            <th>
                <div title="Type of this syntax.">Effect</div>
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

<h3>Make join a player a team</h3>

Make join a player the team of a mini-game.

<details>
    <summary>Syntax</summary>
    Version 1.0:
    <pre>make %player% join [[the] team] %string% from [[the] mini[s](-| )game[s]] %string%</pre>
    Version 1.3:
    <pre>make %players% join [[[the] team] %-string% (from|of)] [[the] mini[s](-| )game[s]] %string%</pre>
    In this version, you can add the player in a team or mini game with the same syntax.
</details>

<details>
    <summary>Example</summary>
    Version 1.0:
    <pre>make player join team "Blue" from "Test"</pre>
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
                <div title="Type of this syntax.">Effect</div>
            </th>
        </tr>
    </tbody>
</table>

<h3>Make leave a player a team</h3>

Make leave a player a team from a mini-game.

<details>
    <summary>Syntax</summary>
    Version 1.0:
    <pre>make %player% leave [[the] team] %string% from [[the] mini[s](-| )game[s]] %string%</pre>
    Version 1.3:
    <pre>make %player% leave [[[the] team] %-string% (from|of)] [[the] mini[s](-| )game[s]] %string%</pre>
    In this version, you can remove a player from a team or a mini gae with the same syntax.
</details>

<details>
    <summary>Example</summary>
    Version 1.0:
    <pre>make player leave team "Blue" from "Test"</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
            <th>
                <div title="Type of this syntax.">Effect</div>
            </th>
        </tr>
        <tr>
            <th>
                <div title="Update of this syntax at this version.">New syntax</div>
            </th>
            <td>1.3</td>
            <th>
                <div title="Type of this syntax.">Effect</div>
            </th>
        </tr>
    </tbody>
</table>

<h3>Make join a player from a mini game</h3>

Make join a player from a mini game of a mini-game.

<details>
    <summary>Syntax</summary>
    Version 1.0:
    <pre>make %player% join [the] mini game %string%</pre>
    Version 1.3:
    <pre>make %players% join [[[the] team] %-string% (from|of)] [[the] mini[s](-| )game[s]] %string%</pre>
    In this version, you can add the player in a team or mini game with the same syntax.
</details>

<details>
    <summary>Example</summary>
    Version 1.0:
    <pre>make player join the mini game "Test"</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
            <th>
                <div title="Type of this syntax.">Effect</div>
            </th>
        </tr>
        <tr>
            <th>
                <div title="Update of this syntax at this version.">New syntax</div>
            </th>
            <td>1.3</td>
            <th>
                <div title="Type of this syntax.">Effect</div>
            </th>
        </tr>
    </tbody>
</table>

<h3>Make leave a player from mini game</h3>

Make leave a player from a mini game.

<details>
    <summary>Syntax</summary>
    Version 1.0:
    <pre>make %player% leave [the] mini game %string%</pre>
    Version 1.3:
    <pre>make %player% leave [[[the] team] %-string% (from|of)] [[the] mini[s](-| )game[s]] %string%</pre>
    In this version, you can remove a player from a team or a mini gae with the same syntax.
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
            <th>
                <div title="Type of this syntax.">Effect</div>
            </th>
        </tr>
        <tr>
            <th>
                <div title="Update of this syntax at this version.">New syntax</div>
            </th>
            <td>1.3</td>
            <th>
                <div title="Type of this syntax.">Effect</div>
            </th>
        </tr>
    </tbody>
</table>

<h3>Add points for a team</h3>

Add points for a team of a mini game.

<details>
    <summary>Syntax</summary>
    Version 1.0:
    <pre>add %integer% point[s] for [[[the] team]] %string% (from|of) [[the] mini[s](-| )game[s]] %string%</pre>
    Version 1.3:
    <pre>point[s] (of|for) [[the] team] %string% (from|of) [[the] mini[s](-| )game[s]] %string%</pre>
    In this version, you can add points to a team or/and a mini game with the same syntax. Also, it's now a expression.
</details>

<details>
    <summary>Example</summary>
    Version 1.0:
    <pre>add 5 points for the team "Blue" from "Test"</pre>
    Version 1.3:
    <pre>add 5 to points of team "Blue" from "Test"</pre>
</details>

<table>
    <tbody>
       <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
            <th>
                <div title="Type of this syntax.">Effect</div>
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

<h3>Remove points from a team</h3>

Remove points from a team of a mini game.

<details>
    <summary>Syntax</summary>
    Version 1.0:
    <pre>remove %integer% point[s] from [[[the] team]] %string% (from|of) [[the] mini[s](-| )game[s]] %string%</pre>
    Version 1.3:
    <pre>point[s] (of|for) [[the] team] %string% (from|of) [[the] mini[s](-| )game[s]] %string%</pre>
    In this version, you can remove points from a team or/and a mini game with the same syntax. Also, it's now a expression.
</details>

<details>
    <summary>Example</summary>
    Version 1.0:
    <pre>remove 5 points from the team "Blue" from "Test"</pre>
    Version 1.3:
    <pre>remove 5 from points of the team "Blue" from "Test"</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
            <th>
                <div title="Type of this syntax.">Effect</div>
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

<h3>Reset points for a team</h3>

Reset points for a team of a mini game.

<details>
    <summary>Syntax</summary>
    <pre>reset point[s] for [[[the] team]] %string% (from|of) [[the] mini[s](-| )game[s]] %string%</pre>
    <pre>point[s] (of|for) [[the] team] %string% (from|of) [[the] mini[s](-| )game[s]] %string%</pre>
    In this version, you can reset points from a team or/and a mini game with the same syntax. Also, it's now a expression.
</details>

<details>
    <summary>Example</summary>
    Version 1.0:
    <pre>reset points for the team "Blue" from "Test"</pre>
    Version 1.3:
    <pre>reset points of the team "Blue" from "Test"</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
            <th>
                <div title="Type of this syntax.">Effect</div>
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

<h3>Set spawn of a team</h3>

Set spawn of a team of a mini game.

<details>
    <summary>Syntax</summary>
    Version 1.1:
    <pre>set spawn of [[the] team] %string% from [[the] mini game] %string% to %location%</pre>
    Version 1.3:
    <pre>spawn [of [[the] team] %-string%] (of|from) [[the] mini[s](-| )game[s]] %string%</pre>
    In this version, you can set the spawn of a team and/or the mini game with the same syntax. Also, it's now a expression.
</details>

<details>
    <summary>Example</summary>
    Version 1.1:
    <pre>Nothing</pre>
    Version 1.3:
    <pre>set spawn of team "Blue" of mini game "Test" to location of player</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.1</td>
            <th>
                <div title="Type of this syntax.">Effect</div>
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

<h3>Set spawn of a mini-game</h3>

Set spawn of a mini-game.

<details>
    <summary>Syntax</summary>
    Version 1.1:
    <pre>set spawn of [[the] mini game] %string% to %location%</pre>
    Version 1.3:
    <pre>spawn [of [[the] team] %-string%] (of|from) [[the] mini[s](-| )game[s]] %string%</pre>
    In this version, you can set the spawn of a team and/or the mini game with the same syntax. Also, it's now a expression.
</details>

<details>
    <summary>Example</summary>
    Version 1.1:
    <pre>Nothing</pre>
    Version 1.3:
    <pre>set spawn of mini game "Test" to location of player</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.1</td>
            <th>
                <div title="Type of this syntax.">Effect</div>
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

<h3>Start a mini-game</h3>

Start a mini game.

<details>
    <summary>Syntax</summary>
    Version 1.3:
    <pre>start [[the] mini[s](-| )game[s] [named]] %string% [using session %-string%]</pre>
</details>

<details>
    <summary>Example</summary>
    Version 1.1:
    <pre>Nothing</pre>
    Version 1.3:
    <pre>start mini game "test"</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.3</td>
            <th>
                <div title="Type of this syntax.">Effect</div>
            </th>
        </tr>
    </tbody>
</table>

<h3>Regeneration of a mini game</h3>

Regen the map of a mini game.

<details>
    <summary>Syntax</summary>
    Version 1.3:
    <pre>regen[eration] [[the] mini[s](-| )game[s] [named]] %string% [using session %-string%]</pre>
</details>

<details>
    <summary>Example</summary>
    Version 1.3:
    <pre>regen mini game "test"</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.3</td>
            <th>
                <div title="Type of this syntax.">Effect</div>
            </th>
        </tr>
    </tbody>
</table>

<h3>Create a friend group</h3>

Create a friend group for a player.

<details>
    <summary>Syntax</summary>
    Version 1.3:
    <pre>create [friend] group with owner %player%</pre>
</details>

<details>
    <summary>Example</summary>
    Version 1.3:
    <pre>create group with owner player</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.3</td>
            <th>
                <div title="Type of this syntax.">Effect</div>
            </th>
        </tr>
    </tbody>
</table>