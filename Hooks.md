TDMP Hooks are made for "talking" between different Teardown mods, since all of them are placed in their own environment. Some of hooks also being called by TDMP itself.

# How to use hooks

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
```

***

# Default hooks
List of default hooks which TDMP calls. First word is a table key, second is parameter type

## TDMP_BulletFlyBy
Calls when TDMP bullet flying by the local player's head. It pushes table with these parameters:
* `[1]` `Vector` = current bullet pos
* `[2]` `Vector` = next bullet pos, if it won't hit anything
* `[3]` `Vector` = where bullet was shot from
* `[4]` `string` = bullet's owner (if any)
* `[5]` `var` = bullet's custom data (if any)

***
## TDMP_PlayerDamaged
Calls when TDMP projectile damaged a player. Pushes table with these parameters:
* `Pos` `Vector` = current bullet pos
* `Damage` `float` = how much damage was applied to a player
* `Hit` `string` = which part of body was shot? Can be "Legs", "Body" and "Head"
* `ID` `string` = steamId of a player who was damaged

***

## TDMP_ProjectileHit
Calls when TDMP projectile hit something but not a player. Pushes table with these parameters:
* `Pos` `Vector` = current projectile pos
* `ShotFrom` `Vector` = where projectile was shot from
* `Owner` `string` = steamId of projectile's owner (if any)
* `Data` `var` = projectile's custom data (if any)
* `Life` `int` = projectile's life (How many voxels to penetrate)
* `Type` `int` = projectile's type from `Ballistics.Type` enum
* `Hit` `Vector` = projectile's hit position

***

## Shoot
Calls each time when `Ballistics:Shoot` being called. You can override that hook for making your own ballistics system handle the process. It passes table from `Ballistics:Shoot` function, which you can find on Ballistics page

***

## ConnectedToServer
Calls when local player has connected to the server.

***

## ServerConnectionClosed
Calls when server has closed connection (i.e. host left)

***

## PlayerDisconnected
Calls when player has disconnected. Pushes player's steamid as a string

***

## PlayerBodyCreated
Calls each time when player's body was created.
* `[1]` `string` = SteamID of player who's body was created
* `[2]` `int` = player's id in TDMP table

***

## PlayerDied
Calls when player has died.
* `[1]` `string` = SteamID of player who's body was created
* `[2]` `int` = player's id in TDMP table

***

## ToolTransformSync
Calls each tick if player is holding tool with TDMP support. Originally used for syncing transform of tools in v0.2.0.<br>
This can be used for syncing some of the features of your custom tools, for example animations or attachments.<br>
Pushes player's steamid as a string