# Getting started
TDMP uses it's own ballistics system, which is whole based on Lua (What makes it easier to mod). To use TDMP's ballistics, include this file:
```lua
#include "tdmp/ballistics.lua"
```
# Usage
TDMP ballistics has only one function, which is called `Ballistics:Shoot`
## Ballistics:Shoot
```lua
Ballistics:Shoot(table projectileData)
```
1. `table` data - Table of projectile's settings which contains:
* `enum` `Type` - Type of the projectile.
Can be one of these: `Ballistics.Type.Bullet`, `Ballistics.Type.Laser`, `Ballistics.Type.Rocket`, `Ballistics.Type.Buckshot` or `Ballistics.Type.Melee`
* `string` `Owner` - Owner of the projectile, aka the player who shot it. This must be the player's Steam ID.
* `Vector` `Pos` - Position where shoot from
* `Vector` `Dir` - Direction where shoot at (Normalised vector)
* `Vector` `Vel` - Velocity of the projectile (Vector)
* If `Type` field is "Bullet", then use these parameters for damage:<br>
&emsp;1. `float` `Soft` = Hole radius for soft materials<br>
&emsp;2. `float` `Medium` = Hole radius for medium materials. Default `0`.<br>
&emsp;3. `float` `Hard` = Hole radius for hard materials. Default `0`.<br>
* Otherwise if `Type` field is "Rocket", then use these parameters for damage:<br>
&emsp;`float` `Explosion` = Explosion size from 0.5 to 4.0<br>
* `number` `Damage` - damage to player (0-1). Default zero
* `bool` `NoHole` - if true, then do not create a hole
* `number` `Life` - how many penetrations(like how many walls can pass through) can be?
* `number` `Gravity`(optional) - Gravity of the projectile (-1 for example would drag projectile to the ground)
* `bool` `HitPlayerAndContinue`(optional) - if true, projectile won't be removed after it hit a player. Otherwise, once projectile hit a player, it would be removed
* `number` `Impulse` (optional) - How much impulse to apply to the hitten body? Default `0`

***

## Ballistics:RejectPlayerEntities
```lua
Ballistics:RejectPlayerEntities()
```
Rejects all player entities (except ragdoll) from raycasting. Example from drawing players nicks:
```lua
function draw()
	if not GetBool("savegame.mod.tdmp.disableplayernicks") and not GetBool("tdmp.forcedisablenicks") then
		local cam = GetPlayerCameraTransform()
		local dir = GetAimDirection(cam)

		Ballistics:RejectPlayerEntities() -- so it won't hit player's tool's body or player model and would normally raycast player
		local ply = TDMP_RaycastPlayer(cam.pos, dir, false, 3)

		if ply then
			UiPush()
				UiAlign("center middle")
				UiTranslate(UiCenter(), UiMiddle() + 18)
				
				UiFont("bold.ttf", 18)
				UiText(ply.nick)
			UiPop()
		end
	end
end
```
