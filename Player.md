# Getting started
TDMP provides Player API, where you can get all player, get their nicks, positions, and so on.
# Usage
To get all connected players, you can use `TDMP_GetPlayers()`, it will return table of Player Structures, which you can find below<br>
## Player Structure
`key = description`
* `string` steamId = SteamID of a player
* `string` nick = Cached nickname of a player
* `int` id = Player's id in TDMP's players table. It's used in TDMP Player API  like `TDMP_GetPlayerTransform`
* `float` hp = Current player's hp
* `string` heldItem = Current active tool
* `int` veh = if player is driving vehicle, it would push vehicle's handle. Otherwise it's `nil`
* `int` body = handle of player's body, if it exists. Otherwise it's `nil`

***

# Functions

## TDMP_GetPlayer
```lua
TDMP_GetPlayer(int playerId)
```
Returns player's structure of certain player
1. `int` playerId - Player's id in TDMP's players table

***

## TDMP_GetPlayers
```lua
TDMP_GetPlayers()
```
Returns table of currently connected players.

***

## TDMP_GetPlayerTransform
```lua
TDMP_GetPlayerTransform(int playerId)
```
Returns player's transform
1. `int` playerId - Player's id in TDMP's players table

***

## TDMP_GetPlayerCameraTransform
```lua
TDMP_GetPlayerCameraTransform(int playerId)
```
Returns player's camera transform
1. `int` playerId - Player's id in TDMP's players table

***

## TDMP_IsMe
```lua
TDMP_IsMe(playerId)
```
Returns whether or not given player is local player
1. `int` playerId - Player's id in TDMP's players table

***

## TDMP_GetPlayerBodyEnabled
```lua
TDMP_GetPlayerBodyEnabled(int playerId)
```
Returns whether or not player's body is enabled
1. `int` playerId - Player's id in TDMP's players table

***

## TDMP_SetPlayerBodyEnabled
```lua
TDMP_SetPlayerBodyEnabled(int playerId, bool enabled)
```
Sets player's body as enabled or disabled. Basicly, it just removes player body if it's not enabled. Useful if you want to make your own playerbody
1. `int` playerId - Player's id in TDMP's players table
2. `bool` enabled - if false, then removes player's body and never creates it

***
 
# Player Metatable
You can use `Player` metatable for better experience with Player API. To start using it, include this file:
```lua
#include "tdmp/player.lua"
```
## Usage

### Player
```lua
Player(int playerId | string steamId | table playerStructure)
```
Creates metatable of given player. In argument can be passed player's ID in TDMP table **or** player's steamId **or** player's structure table.

***

### Player:GetTransform
```lua
Player:GetTransform()
```
Returns player's transform as Transform

***

### Player:GetPos
```lua
Player:GetPos()
```
Returns player's position as Vector

***

### Player:GetRotation
```lua
Player:GetRotation()
```
Returns player's rotation as Quat

***

### Player:IsMe
```lua
Player:IsMe()
```
Returns whether or not this player is local player

***

### Player:GetVehicle
```lua
Player:GetVehicle()
```
Returns current player's vehicle handle, if any. Otherwise returns `nil`

***

### Player:IsDrivingVehicle
```lua
Player:IsDrivingVehicle()
```
Returns whether or not this player is driving vehicle. Equals to
```lua
Player:GetVehicle() and Player:GetVehicle() > 0
```

***

### Player:GetCamera
```lua
Player:GetCamera()
```
Returns player's camera transform as Transform

***

### Player:GetAimDirection
```lua
Player:GetAimDirection(Transform camera)
```
Returns current aim direction of player
1. `Transform` camera(optional) - if you already have cached camera's transform of this player, then pass it in here

***

### Player:SteamID
```lua
Player:SteamID()
```
Returns player's SteamID

***

### Player:Nick
```lua
Player:Nick()
```
Returns player's nickname

***

### Player:ID
```lua
Player:ID()
```
Returns player's id in TDMP table

***

### Player:Health
```lua
Player:Health()
```
Returns current player's health in range 0-1

***

### Player:IsDead
```lua
Player:IsDead()
```
Returns whether or not this player is dead. Equals to
```lua
Player:Health() <= 0
```

***

### Player:CurrentTool
```lua
Player:CurrentTool()
```
Returns current active tool of this player

***

### Player:GetToolTransform
```lua
Player:GetToolTransform()
```
Returns transform of player's active tool

***

### Player:GetToolBody
```lua
Player:GetToolBody()
```
Returns handle of player's active tool's model (if tool exists)