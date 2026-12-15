- **Internal/Weapon Base**: Added a deadzone aiming system. This is a clientside preferential option & serverside enforcement system for servers which may want to enforce this for their own settings. Associated convars & settings:
- - `cl_drc_deadzone 0`: Enable/disable deadzone aiming on Draconic SWEPs
- - `cl_drc_deadzone_movetype 1`: Whether your movement should move towards your camera forward (1) or your aim (0)
- - `cl_drc_deadzone_autocenter 0`: Whether deadzone should auto-center idly
- - `cl_drc_deadzone_sensitivity 1`: Mouse sensitivity specifically for deadzone aiming, relative to your own.
- - `sv_drc_deadzoneaim 1`: Whether players should be allowed to access deadzone aiming or not.
- - `sv_drc_deadzoneaim_autocenter 1`: Whethers players should be allowed to use deadzone auto-centering or not.
- - `sv_drc_deadzoneaim_forced 0`: Set to 1 if you want to force players to use deadzone aiming on Draconic SWEPs.
- **Weapon Base**: New setting `SWEP.DeadZoneScale = 1`. Used to increase or decrease the amount of deadzone aim viewmodel offsetting which occurs.
- **Weapon Base**: Added `SWEP.FireModes_Default = <string>` setting for determining which firing mode a newly created SWEP should default to. Accepts `Auto`, `Semi`, and `Burst`.
- **Weapon Base**: Fixed an error that could occur on true c_model weapons due to animation translations & validity.
- **Weapon Base**: Fixed old nonfunctional parameters `SWEP.Primary.AutoReload` & `SWEP.Secondary.AutoReload`
- **Weapon Base**: Now that I have a PC which can run gmod at high framerates I can finally see & fix the interpolation speeds. Sprint interpolation speed for scripted positions is no longer snappy, and the crouch modifier that made it super slow has been fixed.
- **Weapon Base**: New setting `SWEP.Secondary.IronsightsHoldType`. Only does something when defined. Lets you change a weapon's holdtype based on if the player is currently using the weapon's sights.
- **Weapon Base**: Fixed muzzle flashes becoming non-functional due to some kind of gmod update where overwriting `ENTITY:MuzzleFlash()` no longer works/fires automatically on SWEPs. This function is now `DoMuzzleFlash` instead & is invoked by the base itself.
- **Weapon Base**: Added native support for `SWEP.DeploySounds = {}`, `SWEP.ReloadSounds = {}`, and `SWEP.ReloadSoundsEmpty = {}` (the latter of the three inherits the second if not defined). Completely optional tables of sounds that internally use the weapon base's `SoundChain` function. Example table setup:
```lua
SWEP.DeploySounds = {
	[1] = {"draconic.IronInGeneric", 0.1}, -- sound to play, time in seconds before it plays
	[2] = {"vsw.draw_metallic", 0.33},
	[3] = {"draconic.IronOutGeneric", 0.5},
}
```
- **Weapon Base**: Added support for staged reloading & melee/swap interrupts. This functions entirely in script and needs no special animations. Setup example:
```lua
SWEP.ReloadStages = {
	[1] = 0.71,
	[2] = 1.6,
	[3] = 2,
}
SWEP.ReloadStagesEmptyExit = 2
```
The stages table holds the time duration for each reload stage i.e. mag out, mag in, prime. The `ReloadStagesEmptyExit` is optional and defines an "early out" for reloading in case your weapon is designed like L4D2's where only the empty reload animation exists. This setting will make the reload exit early. There is also additionally an extra, optional, table for `SWEP.ReloadStagesEmpty` for weapons with unique empty reload animations. If left undefined they will just use `SWEP.ReloadStages`.
- **Weapon Base**: Fixed errors which could occur if an NPC/Nextbot triggers a secondary reload.
- **Projectile Base**: Dynamic lights created by projectiles now use the `DRC:DLight` function instead of manually creating lights, which adds the benefit of HDR-aware lighting
- **Thirdperson**: Added a new profile setting internally for use with overrides: `ShoulderSwap`. True by default. Setting to false will forcibly disable shoulder swapping whenever that profile is active.
- **Thirdperson**: Sights down on weapons now forcibly disables freelook.
- **VoiceSets**: Tweaked internal behaviour so that stuff like jumps won't interrupt other dialogue as frequently. (it's a server <-> client issue now instead of always happening, at least.)
- **Experimental First Person**: All bugs and outstanding issues fixed. I completely rewrote the entire script because it was a total shitshow of bad ideas from my early days of learning lua. Likely to encounter issues I missed during the rewrite process.
- **Material Proxies**: Update so that `drc_ReflectionTint_Entity` now reads directly from `$color2` instead of the entity's actual set colour which allows for content to have multiple materials utilizing this proxy.
- **Material Proxies**: Added a safety net check to the old legacy proxy `drc_CurHeat` for ArcCW weapons which lack someone's custom heat implementation, so this should no longer error.