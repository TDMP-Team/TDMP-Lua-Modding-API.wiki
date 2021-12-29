TDMP Hooks are made for "talking" between different Teardown mods, since all of them are placed in their own environment. Some of hooks also being called by TDMP itself.

## How to use hooks

First of all, to make it easier include "tdmp/hooks.lua"
```lua
#include "tdmp/hooks.lua
```

***

## Hook_AddListener
```lua
Hook_AddListener(string eventName, string id, function callback)
```
Adds a new listener to the `eventName` event.
1. `string` eventName - The event which you want to listen to
2. `string` id - Unique name of your hook. You can override any registered listeners with the same names.
3. `function` callback(string jsonData) - function to be called when event runs

Example:
```lua
-- Each time when player is damaged by a bullet, prints in console SteamID of victim, part of a body which was hitten, and how much damage applied
Hook_AddListener("TDMP_PlayerDamaged", "PrintStuffWhenDamageSomebody", function(jsonData)
	local data = json.decode(jsonData)

	DebugPrint(data.ID .. " was damaged in " .. data.Hit .. "(" .. data.Damage .. ")")
end)
```