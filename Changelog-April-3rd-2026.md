- **Weapon Base**: New setting for melees `SWEP.Primary/Secondary.Continuous` & `.LungeContinuous`. When set to true it will make a swing continue even after an impact, think lightsabers that keep damaging for every tick of the swing and not just the first impact.
- **Weapon Base**: Added an animation activity speed scaling system via the table `SWEP.AnimSpeeds`. Simply add an animation enum as a key and set its value to the desired playback speed multiplier.
- **Weapon/Attachment Base**: Added setting `DamageCustom` to bullet profiles to be able to directly set a custom damage type for more advanced custom systems so people don't have to write a sidestepping hook to do/inject this.
- **Projectile Base**: Added setting `self.DamageCustom` to be able to directly set a custom damage type for more advanced custom systems.
- **Shields**: Fixed shield pop sounds playing any time damage is taken when shields are down.
- **Material Proxies**: As the list of targets for the `Function` matproxy has grown it's far exceeded an if elseif chain and has been converted to a table to greatly increase performance.
- **Material Proxies**: The following new inputs have been added to the `Function` matproxies:
- - `hit_pos`: Returns the vector position of a hitpos of the entity's looking angle.
- - `hit_dist`: Returns the distance of the above.
- - `hit_health`: Returns a fraction of the hit entity's remaining health.

----------
Changes undocumented from various hotfixes between the last update and this one:

- Hotfix for NPCs using guns
- Hotfix for Draconic Colour Toolgun not working
- Hotfix for GetActiveWeapon & KeyDown harmless but annoying error spam
- Added a new serverside var & option in the settings menu: `sv_drc_spreadstyle` (0 by default). This setting when set to 1 will force ALL Draconic SWEPs to use arcade-styled spread calculations where movement will not affect the spread gain/decay factors and is always consistent with standing idle spread behaviour.
- Updated the "Server Settings" part of the Draconic Menu to have hover-tips better explaining all settings.
- Mini-update to add a new function: `DRC:RegisterSpecialWeaponSkin("swep_class", "name", "description", "material")` -- This is used to add special weapon skins to existing weapons from outside their code, in case you either want to make your own or separate them into their own addon to save on space for a main weapon pack or something.
- hotfix to remove debug prints
- added isvalid check to thirdperson toggle function to avoid clientside error