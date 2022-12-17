# Getting started

If your mod requires TDMP support (For example, your mod is a weapon, or you spawn something really important what must be synced by TDMP), you must network all stuff which need to be happened on all clients
In case with guns it would be only the moment when player shoots.
To start work with networking you need to include networking file
```lua
#include "tdmp/networking.lua"
```
***

## TDMP_IsServer
```lua
TDMP_IsServer()
```
Returns whether or not we're the server(host).

***

## TDMP_RegisterEvent
```lua
TDMP_RegisterEvent(string networkEventName, function callback)
```
Registers a new event (callback function) when client or servers calls it with `TDMP_ClientStartEvent` or `TDMP_ServerStartEvent`.
Callback function has only one argument and it's a custom string which was passed from "StartEvent" functions, otherwise this string is equal to empty - ""
1. `string` networkEventName - Unique name of any of your custom events
2. `function` callback(string data, string sender) - A callback function to be called on event receive where `data` is string data which was sent and
`sender`(SERVER ONLY) is a player who sent event

Example:
```lua
TDMP_RegisterEvent("PlayerClickedX", function(data, sender)
	local steamId = sender or data -- "sender" is serverside only, but server sends player's steamid in "data" argument
	DebugPrint(steamId .. " has clicked X on keyboard!")

	--[[-------------------------------------------------------------------------
	Host receives this event firstly, and then if we need to let all other clients
	know that somebody pressed X, we need to broadcast it to everybody except us (server, i.e. host)
	---------------------------------------------------------------------------]]
	if not TDMP_IsServer() then return end -- so if not a host, then dont do anything

	TDMP_ServerStartEvent("PlayerClickedX", {
		Receiver = TDMP.Enums.Receiver.ClientsOnly, -- We've received that event already so we need to broadcast it only to clients, not again to ourself
		Reliable = true,

		DontPack = true, -- We need to let other clients know about who sent event, so it's just steamId and we don't need to pack it as json
		Data = sender
	})
end)
```
***

## TDMP_ClientStartEvent
```lua
TDMP_ClientStartEvent(string networkEventName, table data)
```
Sends an event to the server
1. `string` networkEventName - Event to be sent to the server. **Note** that if event isn't registered with `TDMP_RegisterEvent` anywhere, it won't be sent
2. `table` data - Table with `Event` structure (which you can see in the end of page)
Example:
```lua
-- Example of how to call event above
function tick()
	if InputPressed("x") then
		TDMP_ClientStartEvent("PlayerClickedX", {
			Reliable = true,

			DontPack = true, -- We don't have to send our steamId to the server cuz in TDMP 0.2.0 server already knows who sent event to it. 
			Data = ""        -- So since Data is empty string, we don't need to pack it as json
		})
	end
end
```

***

## TDMP_ServerStartEvent
```lua
TDMP_ServerStartEvent(string networkEventName, table data)
```
Sends an event to the client(s)
1. `string` networkEventName - Event to be sent to the client(s). **Note** that if event isn't registered with `TDMP_RegisterEvent` anywhere, it won't be sent
2. `table` data - Table with `Event` structure (which you can see in the end of page)
Example:
```lua
-- So it would restart client's map if host just loaded on it
TDMP_RegisterEvent("MapRestart", function()
	Restart()	
end)

function init()
	TDMP_ServerStartEvent("MapRestart", {
		Receiver = TDMP.Enums.Receiver.ClientsOnly, -- As a host we don't need to send that event to ourself, otherwise we'd get in loop of restarting map again and again
		Reliable = true,

		DontPack = true, -- We're sending empty string so no need to pack it or do anything with it
		Data = ""
	})
end
```

***

## TDMP_Spawn
```lua
TDMP_Spawn(string hookUniqueName, string xml, Transform transform, bool allowStatic[optional], bool jointExisting[optional])
```
Spawns entity from xml file globally for all clients. This function is serverside only. Uses same parameters as game's `Spawn` function https://teardowngame.com/modding/api.html#Spawn but also takes **unique** hook name as first argument, see example for more details. Do **not** use this function for spawning small/not significant entities (such as bullet shells) since it would overflow networking with useless objects. This function also not adding bodies/vehicles with `tdmpIgnore` tag to networking list (i.e. these entities won't be synced).
1. `string` hookUniqueName - **Unique** hook name which would be used for spawning. See example for more information
2. `string` xml - File name or xml string. **Limited to 1024 characters!**
3. `transform` Transform - Spawn transform
4. `bool` allowStatic - Allow spawning static shapes and bodies (default false)
5. `bool` jointExisting - Allow joints to connect to existing scene geometry (default false)
Example:
```lua
#include "tdmp/networking.lua"
#include "tdmp/hooks.lua"

Hook_AddListener("AnyUniqueHookName", "Spawn", TDMP_ReceiveSpawn) -- you MUST add this listener to make spawning working. Note that instead of "AnyUniqueHookName" you need to set any another UNIQUE hook name, it should be unique globally because any mod can override hook with same hook name

function tick(dt)
	if InputPressed("x") then
		local ents = TDMP_Spawn("AnyUniqueHookName", "something_cool.xml", GetPlayerCameraTransform())
	end
end
```

***
# Internal networking functions
Next functions used by TDMP for syncing placeable tools and spawning. Those functions may be hard for understanding, but also you probably won't need to use them at all (only in very specific cases such as placeable tools)
***

## TDMP_RegisterNetworkBody
```lua
TDMP_RegisterNetworkBody(number bodyHandle, number networkId[optional])
```
Registers given body to TDMP's sync list.
1. `number` bodyHandle - handle id of a body which we need to register
2. `number` networkId[optional] - networkId of the body which identifies that body on all clients. Should be used only clientside
Returns networkId of registered body on serverside, which you should send to all other clients. Example from pipebomb.lua:

```lua
TDMP_RegisterEvent("ThrowPipebomb", function(jsonData, steamid)
	local data = json.decode(jsonData)

	local body = Spawn("MOD/vox/pipe.xml", data[1], false, true)[1]

	SetBodyTransform(body, data[1])
	SetBodyVelocity(body, TransformToParentVec(GetBodyTransform(body), vel))

	local seed = TDMP_IsServer() and TDMP_FixedTime() or data[4]

	-- sets random seed to shared one so for every client it will apply same random velocity
	math.randomseed(seed)
	SetBodyAngularVelocity(body, Vec(math.random(-10,10), math.random(-10,10), math.random(-10,10)))
	math.randomseed(TDMP_FixedTime()) -- and then set back to normal seed

	local shape = GetBodyShapes(body)[1]
	SetTag(shape, "owner", steamid or data[3])
	SetTag(shape, "bomb", "1.5")
	SetTag(shape, "bombstrength", 1 + data[2] / 50)

	PlaySound(throwBomb[math.random(1, #throwBomb)], data[1].pos)

	-- Registering created pipebomb to TDMP's sync list so it would be synced for all clients
	local netId = TDMP_RegisterNetworkBody(body, data[5])

	if not TDMP_IsServer() then return end
	data[3] = steamid
	data[4] = seed
	data[5] = netId -- and then sending that networkId to all clients

	TDMP_ServerStartEvent("ThrowPipebomb", {
		Receiver = TDMP.Enums.Receiver.ClientsOnly, -- We've received that event already so we need to broadcast it only to clients, not again to ourself
		Reliable = true,

		DontPack = false,
		Data = data
	})
end)
```

***

## TDMP_GetBodyByNetworkId
```lua
TDMP_GetBodyByNetworkId(number networkId)
```
Returns body handle at registered networkId.
1. `number` bodyHandle - handle id of a body which was registered at given networkId.
```lua
-- Example from booster.lua
function init()
	-- ...
	TDMP_RegisterEvent("PlaceBooster", function(jsonData, steamid)
		local data = json.decode(jsonData)

		local parent = TDMP_GetBodyByNetworkId(data[2])

		local ents = Spawn("MOD/vox/booster.xml", data[1], false, true)
		-- ...
	end)
end

function tick()
	-- ...
	local cast, dist, normal, shape = QueryRaycast(cam.pos, dir, 20)
	if cast then
		-- ...
		local body = GetShapeBody(shape)
		local netId = TDMP_GetBodyNetworkId(body)

		-- if raycasted body is synced by TDMP then we can place booster on it
		if netId then
			TDMP_ClientStartEvent("PlaceBooster", {
				Reliable = true,

				Data = {t, netId, GetBodyTransform(body)}
			})
		end
	end
end
```

***

## TDMP_GetBodyNetworkId
```lua
TDMP_GetBodyNetworkId(number bodyHandleId)
```
Returns registered network id of given body. If body isn't registered in TDMP then returns `nil`
1. `number` networkId - Network identifier of given body.

***

## TDMP_RegisterNetworkVehicle
```lua
TDMP_RegisterNetworkVehicle(number vehicleHandle, number networkId[optional])
```
Exact the same as `TDMP_RegisterNetworkBody`, but registers given vehicle to TDMP's sync list and makes it possible to other players drive it
1. `number` vehicleHandle - handle id of a vehicle which we need to register
2. `number` networkId[optional] - networkId of the vehicle which identifies that vehicle on all clients. Should be used only clientside
Returns networkId of registered vehicle on serverside, which you should send to all other clients.

***

## TDMP_GetVehicleByNetworkId
```lua
TDMP_GetVehicleByNetworkId(number networkId)
```
Returns vehicle handle at registered networkId.

***

## TDMP_GetVehicleNetworkId
```lua
TDMP_GetVehicleNetworkId(number vehicleHandleId)
```
Returns registered network id of given vehicle. If vehicle isn't registered in TDMP then returns `nil`
1. `number` networkId - Network identifier of given vehicle.

***

## TDMP_RegisterNetworkShape
```lua
TDMP_RegisterNetworkShape(number shapeHandle, number networkId[optional])
```
Registers given shape to **mod's local** sync list.
1. `number` shapeHandle - handle id of a shape which we need to register
2. `number` networkId[optional] - networkId of the shape which identifies that shape on all clients. Should be used only clientside
Returns networkId of registered shape on serverside, which you should send to all other clients. Example from booster.lua:
```lua
function init()
	-- ...
	TDMP_RegisterEvent("PlaceBooster", function(jsonData, steamid)
		local data = json.decode(jsonData)

		local parent = TDMP_GetBodyByNetworkId(data[2])

		local ents = Spawn("MOD/vox/booster.xml", data[1], false, true)
		local shape = ents[2]
		SetTag(shape, "owner", steamid or data[4])
		SetTag(shape, "interact", "Ignite")
		SetTag(shape, "tdmpbooster")

		if parent and parent ~= 0 then
			local lTransform = TransformToLocalTransform(data[3], GetShapeWorldTransform(shape))

			TDMP_SetShapeParent(shape, parent, lTransform)
		else
			TDMP_SetShapeParent(shape, 1)
		end

		-- registering booster as a network shape so we can easily activate it
		local networkId = TDMP_RegisterNetworkShape(shape, data[5])

		PlaySound(placeBooster[math.random(1, #placeBooster)], data[1].pos)

		if not TDMP_IsServer() then return end
		data[4] = steamid
		data[5] = networkId

		TDMP_ServerStartEvent("PlaceBooster", {
			Receiver = TDMP.Enums.Receiver.ClientsOnly, -- We've received that event already so we need to broadcast it only to clients, not again to ourself
			Reliable = true,

			DontPack = false,
			Data = data
		})
	end)
end

function tick()
	-- ...
	local interactShape = GetPlayerInteractShape()

	if HasTag(interactShape, "tdmpbooster") then
		if InputPressed("interact") then
			local networkId = TDMP_GetShapeNetworkId(interactShape) -- gets network id of current interact shape (booster which we can activate)

			-- and if it's valid and networked then activate it
			if networkId then
				TDMP_ClientStartEvent("ActivateBooster", {
					Reliable = true,

					DontPack = true,
					Data = networkId
				})
			end
		end
	-- ...
end
```

***

## TDMP_GetShapeByNetworkId
```lua
TDMP_GetShapeByNetworkId(number networkId)
```
Returns shape handle at registered networkId. You can find example of usage above.

***

# Structures
## Event data
A structure table with data for event
* `bool` Reliable(optional) - If true, then event is guaranteed to be delivered and be delivered in sending order. Slower than not reliable. By default `false`. Set to true only for important events (For example, shoot)
* `var` Data - Any data to be sent with event. Generally it's a table of values, so by default it being packed into json. Read below to find more
* `bool` DontPack(optional) - If false, it tries to pack `Data` as json table. If you're sending single value (a number, a string), set this to `true` and then put in `Data` that single value, so it won't be packed as json table, instead, it would be converted to a string. Example:
```lua
TDMP_ClientStartEvent("GunShot", {
	Reliable = true,
	
	-- We have to send many data so we're using a table here, and we're not using "DontPack = true", because table must be converted into a json table (which is string)
	Data = {TDMP_LocalSteamId(), GetInt("game.tool.gun.damage"), GetAimDirection(), GetPlayerCameraTransform().pos}
})

TDMP_ClientStartEvent("PlayerClickedX", {
	Reliable = true,
	
	-- But here we aren't sending anything so we don't need to pack it as json
	DontPack = true, -- that's why we're setting this to true, so it would just convert `Data` to a string, if needed
	Data = ""
})
```
* (SERVER ONLY) `var` Receiver - Client(s) who'd receive event. It can be three types:
1. `enum` - Enum `TDMP.Enums.Receiver`, where you have only two fields:<br>
&emsp; `TDMP.Enums.Receiver.All` - Send to everyone, including server<br>
&emsp; `TDMP.Enums.Receiver.ClientsOnly` - Send to everyone, excluding server<br>
2. `string` - SteamId to send event to
3. `table` - table of SteamIds to send event to

# Reading received JSON data
If you sent a table, it would be packed into a JSON string, which you'll need to convert back to table. To do that, just use `json.decode`.
Example:
```lua
TDMP_RegisterEvent("GunShot", function(jsonData, steamId)
	local data = json.decode(jsonData)

	-- And then use `data` as a table which you sent
```