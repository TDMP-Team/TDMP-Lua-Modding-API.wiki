# Getting started
TDMP brings some helper functions or function for modding TDMP itself, to acces them include this file:
```lua
#include "tdmp/utilities.lua"
```
## TDMP_SetLeftArmTarget | TDMP_SetRightArmTarget
```lua
TDMP_SetLeftArmTarget(string steamid, table target) | TDMP_SetRightArmTarget(string steamid, table target)
```
Overrides current left/right arm's target and points arm to new target. Must be called each tick. **Note** that tools would stay at their position when changing arm target. You can override tool's model position with `TDMP_OverrideToolTransform`
1. `string` steamid - Player, who's arm target we want to change
2. `table` target - table with new arm target with this structure:
```lua
{
	pos = Vec(), -- Optional. WORLD position of the target
	bias = Transform(Vec()), -- Optional. LOCAL position of bias (position which elbow would try to reach to)
}
```
Example from steroid.lua:
```lua
#include "tdmp/utilities.lua"

function init()
	-- ...
	TDMP_SetRightArmTarget(steamId, {
		bias = Transform(Vec(-.5, 1, .4)) -- Sets only bias position for elbow, because we'll override tool's transform
	})

	for i, hnd in ipairs(FindBodies("playerBody_head", true)) do
		if GetTagValue(hnd, "SteamId") == steamId then
			TDMP_OverrideToolTransform(steamId, TransformToParentTransform(GetBodyTransform(hnd), Transform(Vec(-.05, -.3, -.4), QuatEuler(45, 0, 0))))

			break
		end
	end
end
```

***

## TDMP_OverrideToolTransform
```lua
TDMP_OverrideToolTransform(string steamId, Transform transform)
```
Overrides current tool's location, player model's hands would automatically follow tool's new position. Call every tick for overriding
1. `string` steamid - Player, who's tool transform we want to override
2. `Transform` transform - New transform in world space

***

## TDMP_AddToolModel
```lua
TDMP_AddToolModel(string uniqueToolId, table data)
```
Adds custom model for a tool which would be used by player models. **Must be called inside of init() function**
1. `string` uniqueToolId - Unique ID of the tool which you're adding model for (i.e. first argument from game's `RegisterTool` function)
2. `table` data - Data(config) of the model. See example for more info.
```lua
-- Example with AK-12 mod
#include "tdmp/utilities.lua"

function init()
	-- ...
	RegisterTool("ak12", "AK-"..ammotext, "MOD/vox/ak12.vox", 3)

	if TDMP_LocalSteamID then -- Checking if TDMP is launched
		TDMP_AddToolModel("ak12", {
			-- Here I made vox model just for player model so it wont contain any additional shapes.
			-- I made it only for easier example, you can keep using your vox model if you want to.

			-- Changing position of the vox inside the xml if for moving weapon model to real origin of the tool. This is depends on how your model is set up in MagicaVoxel.
			xml = '<body><vox pos="-0.1 0.55 0.4" file="MOD/vox/ak12_world.vox" scale="0.25"/></body>',
			offset = Vec(.1, -0.8, -.5), -- Moving tool position itself (i.e. where hands reach to), including tool body too

			leftHandTarget = Vec(0,0,.3), -- Optional. Changes position of left hand locally to tool's body transform. (NOT AVAILABLE IN EARLY ACCESS)
			leftElbowBias = Transform(Vec(.5, 1, .3)), -- Optional. Sets target which left elbow will try to reach to. Set it to nil or remove entire field to keep it as default value
			rightElbowBias = Transform(Vec(-.5, 1, .3)), -- Optional. Sets target which right elbow will try to reach to. Set it to nil or remove entire field to keep it as default value
			useBothHands = true, -- If true, then both hands are reaching to tool's position, if false, then only right hand would be used
		})
	end
	-- ...
end
```

***

## TDMP_RaycastPlayer
```lua
TDMP_RaycastPlayer(Vector origin, Vector direction, bool raycastLocalPlayer, number maxDist)
```
Works as game's QueryRaycast but returns player, if hit any
1. `Vector` origin - Raycast origin as world space vector
2. `Vector` direction - Unit length raycast direction as world space vector
3. `bool` raycastLocalPlayer - Should hit local player too?
4. `number` maxDist - Raycast maximum distance
If hit a player it returns:
1. `table` player - casted player
2. `Vector` hitSphere - player's sphere which was hit
3. `number` distance - distance from hit pos
4. `string` hitPart - Which part of body was hit: `Head`, `Body` or `Legs`

***

## TDMP_FixedTime
```lua
TDMP_FixedTime()
```
Returns current real time, not scaled by current timestep/fps. Mostly used internally, but also can be used for getting current date, as for example.

***

## TDMP_SetShapeParent
```lua
TDMP_SetShapeParent(number childShape, number parentBody, Transform localTransform)
```
Used internally and not recommended for a use. Parents shape to the body. Used by default tools and buggy with physics
1. `number` childShape - shape handle which we want to parent to something
2. `number` parentBody - body handle which we want to be "parented" to
3. `Transform` localTransform - Optional. Position of the shape in body's local transform

***

## TDMP_AnyPlayerInteractShape
```lua
TDMP_AnyPlayerInteractShape()
```
Returns shape handle if any player on the level pressed "interact" button on interactable shape. Equal to this in vanilla game:
```lua
local interactShape = GetPlayerInteractShape() ~= 0 and InputPressed("interact")
if interactShape and interactShape == ourButton then ...
```
and equal to this in TDMP (what is actually TDMP is doing when calling that function):
```lua
local plys = TDMP_GetPlayers()
local interactShape
for i, v in ipairs(plys) do
	local ply = Player(v.steamId)

	local shape = ply:GetInteractShape()
	if ply:IsInputPressed("interact") and shape then
		interactShape = shape
		break
	end
end
if interactShape and interactShape == ourButton then ...
```
1. `number` childShape - shape handle which we want to parent to something
2. `number` parentBody - body handle which we want to be "parented" to
3. `Transform` localTransform - Optional. Position of the shape in body's local transform