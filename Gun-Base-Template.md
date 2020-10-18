# Gun Base Template

On this page you can find a template for a working gun with ironsights capability. I highly recommend you copy and paste the *first* code block without comments, and then use the rest of the page here as reference for what each setting does.

Start by making a new lua file in your lua\weapons\ folder and name it what you want. e.g. `drc_swepname.lua`
_____

## Clean Paste

```
SWEP.Base			= "draconic_gun_base"

if ( CLIENT ) then
	SWEP.WepSelectIcon = surface.GetTextureID( "vgui/entities/drc_default" )
end

SWEP.HoldType			= "ar2"
SWEP.ReloadHoldType		= "ar2"
SWEP.Auhtor				= "Vuthakral"
SWEP.Contact			= ""
SWEP.Purpose			= "Example lua template for a Draconic gun"
SWEP.Instructions		= ""

SWEP.Category			= "Draconic"
SWEP.PrintName			= "Draconic Gun Template"
SWEP.InfoName			= "Example"
SWEP.Manufacturer		= ""
SWEP.InfoDescription	= ""

SWEP.Spawnable			= true
SWEP.AdminSpawnable		= false

SWEP.Slot				= 1
SWEP.SlotPos			= 0

SWEP.ViewModelFlip		= false
SWEP.UseHands			= true
SWEP.DoesPassiveSprint	= false
SWEP.ViewModel			= "models/weapons/c_pistol.mdl"
SWEP.WorldModel			= "models/weapons/w_pistol.mdl"
SWEP.ViewModelFOV		= 54
SWEP.VMPos = Vector(0, 0, 0)
SWEP.VMAng = Vector(0, 0, 0)
SWEP.VMPosCrouch = Vector(0, 0, 0)
SWEP.VMAngCrouch = Vector(0, 0, 0)
SWEP.IronSightsPos = Vector(-5.854, -8.4, 3)
SWEP.IronSightsAng = Vector(0.206, -1.349, 1.666)
SWEP.PassivePos = Vector(5, 0, 3)
SWEP.PassiveAng = Vector(-15, 25, 0)
SWEP.SS = 1
SWEP.BS = 1

SWEP.Primary.NumShots 		= 1
SWEP.Primary.IronRecoilMul	= 0.5
SWEP.Primary.Spread			= 3.5
SWEP.Primary.SpreadDiv		= 100
SWEP.Primary.Kick			= 0.5
SWEP.Primary.RecoilUp		= 1
SWEP.Primary.RecoilDown		= 1
SWEP.Primary.RecoilHoriz	= 1
SWEP.Primary.Force			= 0.2
SWEP.Primary.Damage			= 12
SWEP.Primary.Ammo			= "pistol"
SWEP.Primary.ReloadHoldType	= "pistol"
SWEP.Primary.Automatic		= false
SWEP.Primary.RPM			= 444
SWEP.Primary.ClipSize		= 18
SWEP.Primary.DefaultClip	= 18
SWEP.Primary.APS			= 1
SWEP.Primary.Tracer			= 1
SWEP.Primary.Sound = Sound("weapon_pistol.Single")

SWEP.Secondary.Ironsights	= true
SWEP.Secondary.IronFOV		= 80
```
_____

## SWEP Settings

This is the part of the page that tells you what every setting on this hunk of code does:

### Definitions
* SWEP.Base // What defines which base to use for your weapon.
* SWEP.WepSelectIcon = surface.GetTextureID( "" ) // Assign a material to use for a weapon select icon (Must be a 1:1 image, e.g. 256x256, 512x512)
* SWEP.Holdtype // The standing holdtype of your weapon. [https://wiki.garrysmod.com/page/Hold_Types](https://wiki.garrysmod.com/page/Hold_Types)
* SWEP.CrouchHoldtype ^^^
* SWEP.IdleSequence // The idle animation of your weapon's viewmodel. This is used for idle/walking animations.
* SWEP.WalkSequence ^^^
* SWEP.Author // The name that will appear under the name/icon in the weapon select menu.
* SWEP.Contact // ^^^
* SWEP.Purpose // ^^^
* SWEP.Instructions // ^^^
* SWEP.Spawnable // The setting that must be set to true for your weapon to appear in the spawnmenu.
* SWEP.AdminSpawnable // A setting that, if set to true, will make it so only admins can spawn your weapon.
* SWEP.Slot // The inventory slot which hte weapon will be categories into. It starts from 0. Slot 0 is your "1" key ingame.
* SWEP.SlotPos // How far down in the slot your weapon will be placed. Again, 0 is the start.

* SWEP.Category // The category in the spawnmenu in which your weapon will appear. Also appears as the header for the stats screen.
* SWEP.PrintName // The name that will appear on the HUD & stats screen for your weapon.
* SWEP.InfoName // The shorthand name which will appear when switching firing modes, and will appear in the stats screen in the inspection mode.
* SWEP.Manufacturer // Company/organization that manufactures the weapon. Appears in the stats screen.
* SWEP.InfoDescription // Short description that appears in the stats screen. Use "\n" to start a new line.

### Models
* SWEP.ViewmodelFOV // The field of view of the viewmodel. Source displays your current weapon on a unique FOV.
* SWEP.ViewModelFlip // The setting which will flip your viewmodel from left -> right or right -> left.
* SWEP.UseHands // The setting to tell the weapon whether or not it should use Garry's Mod's c_hands system
* SWEP.ViewModel // The setting to define what model to use for the first person model of your weapon
* SWEP.WorldModel // The setting to define what model to use for the third person model of your weapon
* SWEP.VMPos // The offset position of your SWEP.
* SWEP.VMAng // ^ but for angles
* SWEP.IronSightsPos // The setting to set the position for your weapon's ironsights
* SWEP.IronSightsAng // ^ but for angles
* SWEP.PassivePos // ^ The setting to set the position for your weapon's possive position in first person
* SWEP.PassiveAng // ^ but for angles
* SWEP.SS // The sway scale built into source. Defaulted to 1. Sway is the movement when you move your character's vision around.
* SWEP.BS // The bob scale built into source. Defaulted to 1. Bob is the movement when you move your character around in the world.

### Firing Settings
* SWEP.LoadAfterShot // See [This page](https://github.com/Vuthakral/Draconic_SWEP_Base/wiki/LoadAfterShot,-LoadAfterReloadEmpty,-and-ManualReload-settings)
* SWEP.LoadAfterReloadEmpty // See [This page](https://github.com/Vuthakral/Draconic_SWEP_Base/wiki/LoadAfterShot,-LoadAfterReloadEmpty,-and-ManualReload-settings)
* SWEP.ManualReload // See [This page](https://github.com/Vuthakral/Draconic_SWEP_Base/wiki/LoadAfterShot,-LoadAfterReloadEmpty,-and-ManualReload-settings)
* SWEP.MagazineEntity // The entity which can be dropped from the weapon when reloading, if set. If unset this does nothing.

* SWEP.FireModes_CanAuto // Can the firing mode be switched to fully automatic
* SWEP.FireModes_CanBurst // Can the firing mode be switched to burst
* SWEP.FireModes_CanSemi // Can the firing mode be switched to semi-automatic
* SWEP.FireModes_BurstShots // How many times the weapon should fire when burst fired
* SWEP.FireModes_SwitchSound // The sound which is made when the weapon switches firing modes.

### Primary Attack
* SWEP.Primary.NumShots // The number of bullets the weapon will fire every shot
* SWEP.Primary.Spread // The amount of spread a weapon has. This isn't really in any form of measurable unit.
* SWEP.Primary.SpreadDiv // The amount the spread is divided by. It goes through more math than just this behind the scenes.
* SWEP.Primary.Kick // The amount of visual screen kick the weapon gives every time it firs.
* SWEP.Primary.RecoilUp // The amount of aim offset the weapon gives upward every time it fires.
* SWEP.Primary.RecoilDown // The amount of aim offset the weapon gives downward every time it fires.
* SWEP.Primary.RecoilHoriz // The amount of aim offset the weapon gives to the left & right every time it fires.
* SWEP.Primary.Force // The amount of physics force applied to an object hit by a bullet.
* SWEP.Primary.Damage // The amount of damage a bullet deals.
* SWEP.Primary.Ammo // The ammo type the weapon's primary fire uses.
* SWEP.Primary.Automatic // Whether the weapon is automatic or not
* SWEP.Primary.RPM // The rounds per minute of the weapon
* SWEP.Primary.ClipSize // How large every magazine is
* SWEP.Primary.DefaultClip // How much ammo the gun comes pre-loaded with when created
* SWEP.Primary.DropMagReload // Whether or not the weapon should drop the currently loaded magazine's ammo upon being reloaded. AKA if you have 22/30 rounds and you reload, if this is set to true you lose those 22 rounds. If set to false, you only lose the 8 rounds already shot.
* SWEP.Primary.APS // How much ammo is consumed per shot
* SWEP.Primary.Tracer //  [https://wiki.garrysmod.com/page/Effects](https://wiki.garrysmod.com/page/Effects)
* SWEP.Primary.ImpactEffect // [https://wiki.garrysmod.com/page/Effects](https://wiki.garrysmod.com/page/Effects) -- Leave set to "nil" or just omit this line from your SWEP to have no fancy impact effects.
* SWEP.Primary.ReloadHoldType // Holdtype that is used when the reload is called. [https://wiki.garrysmod.com/page/Hold_Types](https://wiki.garrysmod.com/page/Hold_Types)
* SWEP.Primary.Sound // Weapon's firing sound
* SWEP.Primary.NPCSound // Firing sound used when an NPC has this weapon. If set to nil, will default to SWEP.Primary.Sound
* SWEP.Primary.Projectile // Entity to fire, if set to nil fires bullet(s) instead.
* SWEP.Primary.ProjSpeed // Speed at which to fire the entity.
* SWEP.Primary.ProjInheritVelocity // Whether the entity inherits velocity from the player or not

### Ironsights
* SWEP.Secondary.Ironsights // Whether the weapon uses ironsights as a secondary function or not
* SWEP.Secondary.SightsSuppressAnim // Prevents firing animations while sights are down
* SWEP.Secondary.IronFOV // FOV the player's view is transitioned into.

* See this page for reference on how to use the scope system

### Secondary Attack
* SWEP.Secondary.NumShots is the number of bullets the weapon will fire every shot
* SWEP.Secondary.Spread The amount of spread a weapon has. This isn't really in any form of measurable unit.
* SWEP.Secondary.SpreadDiv The amount the spread is divided by. It goes through more math than just this behind the scenes.
* SWEP.Secondary.Kick The amount of visual screen kick the weapon gives every time it firs.
* SWEP.Secondary.RecoilUp The amount of aim offset the weapon gives upward every time it fires.
* SWEP.Secondary.RecoilDown	The amount of aim offset the weapon gives downward every time it fires.
* SWEP.Secondary.RecoilHoriz The amount of aim offset the weapon gives to the left & right every time it fires.
* SWEP.Secondary.Force The amount of physics force applied to an object hit by a bullet.
* SWEP.Secondary.Damage The amount of damage a bullet deals.
* SWEP.Secondary.Ammo // The ammo type the weapon's secondary fire uses.
* SWEP.Secondary.Automatic // Whether the weapon is automatic or not
* SWEP.Secondary.RPM // The rounds per minute of the weapon
* SWEP.Secondary.ClipSize // How large every magazine is
* SWEP.Secondary.DefaultClip // How much ammo the gun comes pre-loaded with when created.
* SWEP.Secondary.DropMagReload // Whether or not the weapon should drop the currently loaded magazine's ammo upon being reloaded. AKA if you have 22/30 rounds and you reload, if this is set to true you lose those 22 rounds. If set to false, you only lose the 8 rounds already shot.
* SWEP.Secondary.APS // How much ammo is consumed per shot
* SWEP.Secondary.Tracer //  [https://wiki.garrysmod.com/page/Enums/TRACER](https://wiki.garrysmod.com/page/Enums/TRACER)
* SWEP.Secondary.ReloadHoldType // Holdtype that is used when the reload is called. [https://wiki.garrysmod.com/page/Hold_Types](https://wiki.garrysmod.com/page/Hold_Types)
* SWEP.Secondary.Sound // Weapon's firing sound
* SWEP.Secondary.ChargeSound // Blanked by default and will do nothing unless defined. This sound plays when the secondary attack is triggered, whereas SWEP.Secondary.Sound is triggered after ProjectileSpawnDelay is finished.
* SWEP.Secondary.NPCSound // Firing sound used when an NPC has this weapon. If set to nil, will default to SWEP.Secondary.Sound
* SWEP.Secondary.Projectile // Entity to fire, if set to nil fires bullet(s) instead.
* SWEP.Secondary.ProjSpeed // Speed at which to fire the entity
* SWEP.Secondary.ProjInheritVelocity // Whether the entity inherits velocity from the player or not
* SWEP.Secondary.ProjectileSpawnDelay // How long of a delay (in seconds) the weapon should wait before executing a secondary attack after the button is pressed.

###  NPC Settings

* SWEP.Weight // NPCs are able to pick up weapons based on the "weight", of the weapon. The higher the number then the more priority it has to an NPC. See the [Half-Life: 2 Weapon Weights page](https://github.com/Vuthakral/Draconic_SWEP_Base/wiki/Half-Life-2-Weapon-Weights) for a list of relative weight numbers. 
* SWEP.NPCBurstShots // How many shots an NPC using this weapon will fire when the trigger is pulled, on a delay relative to the weapon's RPM.
* SWEP.NPCLoadingTime // How long of a delay (in seconds) an NPC will have in delay before they can fire the weapon again when SWEP.LoadAfterShot is set to true