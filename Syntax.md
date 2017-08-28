Other syntax will arrive along the way. 

* **__Effects:__**
	* ``create [a] team named %string% with min[imum] [player] %integer% max[imum] [player] %integer% for mini game %string%`` - Create a Team.
	* ``remove [the] team named %string% from [the] mini game %string%`` - Create a Team.
	* ``create [a] mini game named %string% with min[imum] [player] %integer% max[imum] [player] %integer%`` - Create a mini game.
	* ``remove [the] mini game %string%`` - Delete a mini game.
	* ``make %player% join team %string% from %string%`` - Make join a player a team.
	* ``make %player% leave team %string% from %string%`` - Make leave a player a team.
	* ``make %player% join [the] mini game %string%`` - Make join a player from a mini game.
        * ``make %player% leave [the] mini game %string%`` - Make leave a player from mini game
	* ``add %integer% point[s] for [the] team %string% from %string%`` - Add points for a team.
	* ``remove %integer% point[s] from [the] team %string% from %string%`` - Remove points from a team.
	* ``reset point[s] for [the] team %string% from %string%`` - Reset points for a team.
 * **__Expressions:__**
	* ``[the] mini game of %player%`` - Set a variable to a team.
	* ``random team from %string%`` - Set a variable to a random team.
 * **__Conditions:__**
	* ``[the] team of %player% from [the mini game] %string%`` - Check if a player is in a team.
	* ``[the] mini game of %player%`` - Check if a player is in a mini game.
	* ``number of points of [the] team %string% from %string% (=|<|>|>=|<=|!=) %integer%`` - Check if a player is in a mini game.
 * **__Loops:__**
	* ``all players from team %string% of %string%`` - All players in a team"
