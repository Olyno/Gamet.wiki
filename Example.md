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