TDMP Hooks are made for "talking" between different Teardown mods, since all of them are placed in their own environment. Some of hooks also being called by TDMP itself.

## How to use hooks

You should include file from modding API, to make it easier to work with
```lua
#include "tdmp/hooks.lua
```

***

## Hook_AddListener
```lua
Hook_AddListener(string eventName, string id, function callback)
```
Adds a new listener to the `eventName` event. You **must** call `TDMP_Hook_Queue` in `tick` function, to receive any events
1. `string` eventName - The event which you want to listen to
2. `string` id - Unique name of your hook. You can override any registered listeners with the same names.
3. `function` callback(string jsonData) - function to be called when event runs

Example:
```lua
function tick()
	TDMP_Hook_Queue()
end

-- Each time when player is damaged by a bullet, prints in console SteamID of victim, part of a body which was hitten, and how much damage applied
Hook_AddListener("TDMP_PlayerDamaged", "PrintStuffWhenDamageSomebody", function(jsonData)
	local data = json.decode(jsonData)

	DebugPrint(data.ID .. " was damaged in " .. data.Hit .. "(" .. data.Damage .. ")")
end)
```

***

## Hook_Run
```lua
Hook_Run(string eventName, table hookData[optional], bool noPack[optional])
```
Runs all registered hooks to `eventName` 
1. `string` eventName - The event to call hooks for
2. `table` hookData[optional] - Any custom data to be passed to the hooks. **NOTE**: It would be packed as json if `noPack` is `false` or `nil`
3. `bool` noPack[optional] - If `true`, `hookData` won't be packed as json, instead, it would be passed just as regular string

Example:
```lua
-- Runs our custom event called "MyXbuttonWasPressed!" when local player pressed X key
function tick()
	if InputPressed("x") then
		Hook_Run("MyXbuttonWasPressed!")
	end
end
```

***

## How to override default/existing hooks
If you want to override any default TDMP's hook listeners or somebody else's hook listener, you need to make sure that needed hook was registered already
and then override it with your hook. Example:
```lua
local override = false
function tick()
	TDMP_Hook_Queue() -- We shouldn't forget about calling this function since we're using Hook_AddListener 
	
	if not override and Hook_Exists("Shoot", "TDMP_DefaultShoot") then -- checks if TDMP's hook exists
		override = true
		Hook_AddListener("Shoot", "TDMP_DefaultShoot", function(shootData)
			-- Our custom shooting method or whatever you want
		end)
	end
end