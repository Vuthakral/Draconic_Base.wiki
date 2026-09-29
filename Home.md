<p align="center">
<img src="https://i.imgur.com/Wrq6sPn.png" width="auto" height="auto" />
</p>

__**ALWAYS**__ use the [workshop version](https://steamcommunity.com/sharedfiles/filedetails/?id=1847505933) when developing an addon or trying to get code for a dedicated server. The github repository can become out of date or home to experimental / test versions at any time with no warning.

This wiki is ~~*mostly* up-to-date~~ no longer maintained. I host a proper wiki off of my website under `/draconic`. Only the changelogs will be updated here. If something isn't clear on here then feel free to [join & ask about it on my Discord server](https://discord.gg/feThY5n8vH), I'm happy to help anyone trying to develop content.

## **General**
* [Server config variables](https://github.com/Vuthakral/Draconic_Base/wiki/Server-configs)
* [Global lua functions added by the Draconic Base](https://github.com/Vuthakral/Draconic_Base/wiki/Lua-functions)
* ["My content I made is out of date, how do I update it?"](https://github.com/Vuthakral/Draconic_Base/wiki/Update-Progression)
* [Changelogs](https://github.com/Vuthakral/Draconic_Base/wiki/Changelog-List)

## **Weapon Base**
<details><summary><b>Click to expand.</b></summary>

* [Force Thirdperson on a player with a Draconic weapon equipped.](https://github.com/Vuthakral/Draconic_Base/wiki/Draconic-SWEPs-Thirdperson-Settings)
* [Modify a player's speeds & jump heights](https://github.com/Vuthakral/Draconic_Base/wiki/Movement-Modifiers,-How-to)
* [Animaton activity events, AKA what activities are called for weapons](https://github.com/Vuthakral/Draconic_Base/wiki/Animation-Activity-Events)
* [Predefined sounds in the Draconic Base](https://github.com/Vuthakral/Draconic_Base/wiki/Draconic-SWEP-Base's-predefined-sounds.)
* [**Free to use custom code for more advanced weapon systems**](https://github.com/Vuthakral/Draconic_Base/wiki/Custom-SWEP-and-Entity-Lua-Repository)

### **Gun Base**
* [**Requirement**: Muzzle Attachment](https://github.com/Vuthakral/Draconic_Base/wiki/Viewmodel-Attachments-for-the-Draconic-Base)
* [Basic Gun Template](https://github.com/Vuthakral/Draconic_Base/wiki/Gun-Base-Template)
* [Manual loading](https://github.com/Vuthakral/Draconic_Base/wiki/LoadAfterShot,-LoadAfterReloadEmpty,-and-ManualReload-settings) (AKA "How do I make a shotgun / bolt action rifle")
* Regeneration: Ammo, Health, Armour
* [Add a melee attack to your gun](https://github.com/Vuthakral/Draconic_Base/wiki/Adding-a-Melee-Attack-To-Your-Guns.)
* 2D Scopes
* [How/where to inject custom lua into a gun](https://github.com/Vuthakral/Draconic_Base/wiki/Where-to-add-custom-lua-to-a-weapon)

### **Battery Base**
(battery base draws the same settings as the gun base)
* Battery settings
* Charging firing modes & how to integrate

### **Melee Base**
* Explanation on the melee arc system
* Simple melee weapon template

### **Attachment Base**
* [Bullet Profiles AKA ammunition modifiers](https://github.com/Vuthakral/Draconic_Base/wiki/Bullet-Profile---Ammunition-Modifier)
</details>

## **Projectile Base**
<details><summary><b>Click to expand.</b></summary>

* [Projectile Base Overview & Examples](https://github.com/Vuthakral/Draconic_Base/wiki/Projectile-Base:-Overview-&-Examples)
* [Projectile types & what they do](https://github.com/Vuthakral/Draconic_Base/wiki/Projectile-Base:-Types-of-Projectiles)
</details>

## **Draconic Features** (Shields, misc systems, etc)
<details><summary><b>Click to expand.</b></summary>

* [Draconic Shield System](https://github.com/Vuthakral/Draconic_Base/wiki/Shield-System)
* Entity interaction system
</details>

## **Playermodels & Player Extensions** (Extra animations, VoiceSets, etc)
<details><summary><b>Click to expand.</b></summary>

* [Draconic Player Registry / Playermodel Extension Values](https://github.com/Vuthakral/Draconic_Base/wiki/Draconic-Playermodel-Registry)
* How to set up extended playermodel colours
* Extended player animations
* [How to set up a VoiceSet](https://github.com/Vuthakral/Draconic_Base/wiki/VoiceSet-Documentation-&-Tutorial)
</details>

## **Material proxies** (Reflections, sprays, etc)
<details><summary><b>Click to expand.</b></summary>

### Functionality & Visual Effects
* drc_Blink
* [drc_Compass](https://github.com/Vuthakral/Draconic_Base/wiki/drc_Compass-Material-Proxy)
* drc_HealthBlend
* drc_LL
* drc_LL_HitPos
* drc_ScrollPitch
* drc_RotateHealth
* drc_ScrollHP
* drc_ScrollHeat
* drc_ScrollMag
* [drc_RotateMag](https://github.com/Vuthakral/Draconic_Base/wiki/drc_RotateMag-Material-Proxy)
* drc_CurBloom
* drc_CurCharge
* drc_CurHeat
* drc_IsLoading

### Player Representation
* drc_PlayerColours
* drc_WeaponColours
* drc_EyeColour
* drc_EnergyColour
* drc_PlayerColour1
* drc_PlayerColour2
* [drc_PlayerSpray](https://github.com/Vuthakral/Draconic_Base/wiki/drc_PlayerSpray)

### Cubemaps / Envmaps & Other Misc. HDR <-> LDR Fixes
* [drc_ReflectionTint](https://github.com/Vuthakral/Draconic_Base/wiki/%22Reflection-Tint%22-material-proxy)
* [drc_ReflectionTint_EntityColour](https://github.com/Vuthakral/Draconic_Base/wiki/%22Reflection-Tint%22-material-proxy)
* [drc_ReflectionTint_EyeColour](https://github.com/Vuthakral/Draconic_Base/wiki/%22Reflection-Tint%22-material-proxy)
* [drc_ReflectionTint_PlayerColour](https://github.com/Vuthakral/Draconic_Base/wiki/%22Reflection-Tint%22-material-proxy)
* [drc_ReflectionTint_PlayerTint1](https://github.com/Vuthakral/Draconic_Base/wiki/%22Reflection-Tint%22-material-proxy)
* [drc_ReflectionTint_PlayerTint2](https://github.com/Vuthakral/Draconic_Base/wiki/%22Reflection-Tint%22-material-proxy)
* [drc_ReflectionTint_WeaponColour](https://github.com/Vuthakral/Draconic_Base/wiki/%22Reflection-Tint%22-material-proxy)
* [drc_EnvmapFallback]()
* [drc_ScalingRimLight]()
</details>
