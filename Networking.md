# Getting started

If your mod requires TDMP support (For example, your mod is a weapon), you must network all stuff which need to be happened on all clients
In case with guns it would be only the moment when player shoots.
To start work with networking you need to include networking file
```lua
#include "tdmp/networking.lua"
```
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