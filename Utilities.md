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