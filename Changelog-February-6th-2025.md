- **Internal**: Removed a print I accidentally left in a matproxy.
- **Weapon Base**: Added `SWEP.Primary.KickVisualScale = 1`
- **Weapon Base**: Added `SWEP.Secondary.KickVisualScale = 1`
- **Weapon Base**: Added `SWEP.OCKickVisualScale = 1`
- **Weapon Base**: Added `SWEP.Primary.Screenshake = <table>` (and Secondary.Screenshake, and OCScreenshake). Nil by default. Formatting  example:<br>
```lua
SWEP.Primary.Screenshake = {
	["amplitude"] = 2.5,
	["frequency"] = 50,
	["duration"] = 0.25
}
```
- **Weapon Base**: Fixed `SWEP.Secondary.UsesPrimaryMag`.
- **Weapon Base**: Fixed `SWEP.Secondary.ScopeZoomTime`.
- **Weapon Base**: Fixed melee weapon automatic lunge checks failing for characters (players/npcs/nextbots).
- **Weapon Base**: Fixed melee weapon automatic lunge distance being overridden by aim assist distance instead of using max lunge distance.
- **Material Proxies**: Fixed fallback cubemaps failing to apply if the cubemap has a `.hdr` variant while on an LDR map.
- **Material Proxies**: Made `drc_PlayerSpray` able to set the spray as the `$phongexponenttexture` with `exponent` set to `1` in the proxy parameters. This can be used to create a painted-on appearance.
- **Material Proxies**: Fixed an issue with the camo system where `$drc_camoscale` would only pull from the firstmost material of the entity. It now properly pulls from the relevant original material.