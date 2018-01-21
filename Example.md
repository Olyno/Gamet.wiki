```Lua
command /test:
	trigger:
		create mini game named "test" with min 2 max 10
		create team named "red" with min 5 max 5 for mini game "test"
		create team named "blue" with min 5 max 5 for mini game "test"
		set {_test} to random team from "test"
		add 50 point for team "red" from "test"
		broadcast "%{_test}%"
		If team of player from "test" is "red":
			send "red"
		else:
			send "bad"
		make player join team "red" of "test"
```

## V1.1

```Lua
command /test:
	trigger:
		create a mini game named "Test" with min 2 max 4
		create a team named "Blue" with min 1 max 1 for mini game "Test"
		make player join team "Blue" from "Test"
		set {_playerteam} to team of player from "Test"
		send "Team of player : %{_playerteam}%"
		send "ok" to console
```

## V1.2

```Lua
command /test:
	trigger:
		load minis-games named "Test"
		create a mini game named "Test"
		create a team named "Blue" for mini game "Test"
		make player join team "Blue" from "Test"
		set {_playerteam} to team of player from "Test"
		send "Team of player : %{_playerteam}%"
		send "ok" to console
```