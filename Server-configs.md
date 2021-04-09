This page briefly summarizes the serverside configuration variables and what they do.

* `sv_drc_movement` : (Default: 1) This setting enables the movement & jump modifiers from weapons, and is enabled by default. Set to 0 to disable ability for weapons to modify player movements.

* `sv_drc_movesounds` : (Default: 1) Enables sound effects to be played alongside the given movement action in tandem with the system above. Set to 0 to disable.

* `sv_drc_callofdutyspread` : (Default: 1) Enables unrealistic "Call of Duty" spread modification settings on weapons, where guns spread cone is magically decreased just because the user is looking down their sights. Set to 0 to disable.

* `sv_drc_force_sprint` : (Default: 0) Forces all weapons to use a passive sprint, where the weapon is lowered & holdtype switched while sprinting. Set to 1 to enable.

* `sv_drc_disable_distgunfire` : (Default: 0) Disables distant sound effects from weapons-fire due to the current implementation of this being potentially taxing on a server's networking performance. **This setting will be removed when an alternative that is not intensive is found & implemented.**

* `sv_drc_inspections` : (Default: 1) Enables weapons to use the "inspection screen" which shifts the weapon's perspective, hides the crosshair, and brings up a screen showing the weapon's general statistics. Set to 0 to disable.

* `sv_drc_inspect_hideHUD` (Default: 0) Hides the HUD associated with weapon inspection for all players. For servers / gamemodes that utilize toggled inspections for gameplay elements.

* `sv_drc_passives` : (Default: 1) Enables weapons to go into passive mode in its entirety. Oveerrides sprint passives. Set to 0 to disable all passive mode functionality of Draconic weapons.

* `sv_drc_forcebasegameammo` : (Default: 0) Forces weapons utilizing the bullet profile system to use base-game ammunition, if they aren't already. Included mainly for people who want to use weapon packs on the workshop that utilize custom ammunition types in places like Half-Life 2.