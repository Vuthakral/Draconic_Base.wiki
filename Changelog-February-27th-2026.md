- **Internal**: New function `DRC:TickGate(entity, id, tickrate)`. Example use:
```lua
if DRC:TickGate(ply, "healthdraincheck", 5) then
	ply:TakeDamage(1)
end
```
- - Optimized tick-limited handler which spreads ticks dynamically by-entity instead of running something on a bunch of entities in a single tick. Intended for think/tick related functions & hooks.
- - In simpler terms, instead of 50 players ticking your code at once it will spread them over time relative to your server's tickrate, so you don't spike performance/cpu usage. 7-15 players processed per tick vs 50 in one singular tick.
- - This example will cause every targeted player to lose 1 health every 0.2 seconds, but they will all be handled on varying ticks per-player so instead of 50-100 players taking damage on a single tick & creating a massive CPU spike they will all take this damage at different "offsets" of time, creating a smoother performing experience without compromising gameplay.
- **Internal**: Rewrote the "Interact" system to not rely on NWBools and instead manually sync the variables, removing idle network overhead.
- **Internal**: Changed battery ammo internal functionality. It's now safe to use the console command `givecurrentammo` with a battery weapon equipped & it will refill the battery.
- **Internal**: Rewrote the "viable weapon check" system entirely. This is what governed manual pickup weapons & battery base weapon swapping. The new system uses simple squared distances and runs at an optimized interval per-player rather than every-player-per-interval.
- **Internal/Weapon Base**: Moved a lot of stuff from NW to NW2 that could be. This should reduce network overhead for massive servers with 50+ players that have all DRC weapons equipped at once during all-out warfare moments.
- **Weapon Base**: The most recently fired projectile can now be referenced by reading `self:GetNWEntity("Projectile")`. This is primarily aimed at custom code-enabled content.
- **Weapon Base**: Added `SWEP.Primary.MeleeMissActivityOH`, optionally define an activity to use for melee attacks while the weapon is overheated.
- **Weapon Base**: Altered how sway & etc is calculated so it should no longer be affected by your latency (ping) to a server in multiplayer.
- **Weapon Base**: More server-aware internal code changes to fix oddities such as firing sounds playing multiple times, some animation cutoffs, firing effects when melee attacking, etc.
- **Projectile Base**: New function `ENT:SetPhysGravity(bool)`, enable/disable gravity on the projectile's physics.
- **Projectile Base**: Fixed `ENT.DoNotAffectSimilar`.
- **Projectile Base**: Altered how projectile tracking is calculated to avoid "flying up" issues when projectiles are fed direction-relative vectors.
- **Thirdperson**: Added an interpreter for controller support to the third person camera inputs.
- **Thirdperson**: Added parameter for people coding custom systems `["LockPitch"] = true/false`. Will lock the player's world aim to a centered pitch (i.e. a twin-stick shooter setup). False by default for obvious reasons. This will disable if the player's movetype is not MOVETYPE_WALK as to not break ladders/etc.
- **Thirdperson**: Added parameter for people coding custom systems `["Entity"] = ent`. Will make the camera system based upon a different entity instead of the player. Nil by default for obvious reasons.
- **Thirdperson**: Added parameter for people coding custom systems `["EntityAngles"] = true/false`. Will lock the camera to the ["Entity"]'s angles. False by default.
- **Material Proxies**: Added `voice` as a supported input to `drc_Function`. Pulls an interpolated voice volume value from the player the material is on.