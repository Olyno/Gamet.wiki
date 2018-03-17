<h2>Loops (There are no more loops in version 1.3)</h2>

<h3>All players of a team</h3>

All players of a team of a mini game.

<details>
    <summary>Syntax</summary>
    Version 1.0:
    <pre>all players from [[the] team] %string% of %string%</pre>
    Version 1.3:
    <pre>[all] players (from|of) [[the] team] %-string% (of|from) [[the] mini[s](-| )game[s]] %string%</pre>
    In this version, this syntax is the same for all players in mini game. Also, it's now expression and not a loop.
</details>

<details>
    <summary>Example</summary>
    Version 1.0:
    <pre>loop all players from team "Blue" of "Test"</pre>
    Version 1.3:
    <pre>set {_players::*} to players of team "Blue" of "Test"</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
            <th>
                <div title="Type of this syntax.">Loop</div>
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

<h3>All players of a team</h3>

All players of a mini game.

<details>
    <summary>Syntax</summary>
    Version 1.0:
    <pre>all players from [[the] mini[s](-| )game[s]] %string%</pre>
    Version 1.3:
    <pre>[all] players (from|of) [[the] team] %-string% (of|from) [[the] mini[s](-| )game[s]] %string%</pre>
    In this version, this syntax is the same for all players in team. Also, it's now expression and not a loop.
</details>

<details>
    <summary>Example</summary>
    Version 1.0:
    <pre>loop all players from "Test"</pre>
    Version 1.3:
    <pre>set {_players::*} to players of team "Blue" of "Test"</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
            <th>
                <div title="Type of this syntax.">Loop</div>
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

<h3>All teams</h3>

All teams of a mini game.

<details>
    <summary>Syntax</summary>
    Version 1.0:
    <pre>all team[s] from [[the] mini[s](-| )game[s]] %string%</pre>
    Version 1.3:
    <pre>[all] teams (from|of) [[the] mini[s](-| )game[s]] %string%</pre>
    In this version, it's a expression and not a loop.
</details>

<details>
    <summary>Example</summary>
    Version 1.0:
    <pre>loop all teams from "Test"</pre>
    Version 1.3:
    <pre>set {_teams::*} to teams of "Test"</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
            <th>
                <div title="Type of this syntax.">Loop</div>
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

<h3>All mini games</h3>

All mini game.

<details>
    <summary>Syntax</summary>
    Version 1.0:
    <pre>all mini[s][-]game[s]</pre>
    Version 1.3:
    <pre>[all] minis(-| )games</pre>
    In this version, it's a expression and not a loop.
</details>

<details>
    <summary>Example</summary>
    Version 1.0:
    <pre>loop all minis-games</pre>
    Version 1.3:
    <pre>set {_minisgames::*} to minis games</pre>
</details>

<table>
    <tbody>
        <tr>
            <th>
                <div title="Since which version it was added.">Since</div>
            </th>
            <td>1.0</td>
            <th>
                <div title="Type of this syntax.">Loop</div>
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