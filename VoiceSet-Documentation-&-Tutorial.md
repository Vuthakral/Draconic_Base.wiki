# Overview
**VoiceSets** is a simplistic to use system for adding Counter-Strike / Team Fortress style of voice command menu to Garry's Mod. In the gamemode Sandbox players are capable of freely picking a VoiceSet to use, however in other gamemodes this is restricted, and depends on gamemode authors / server hosts to write code to assign a VoiceSet's ID to players.

![VoiceSet Menu](https://i.imgur.com/4EdClOc.png)

# Setting up your own VoiceSet
### **[1]** Add your sounds.
While you can just add sound files directly to the code given in step 2, it is **HIGHLY RECOMMENDED** that you use `sound.Add` to give your audio the proper voice channel, which helps the audio spatial effects. Copy & modify this codeblock below into an autorun script for your addon/server/etc:
```lua
sound.Add({
	name = "vs_yourthing.soundtype",
	channel = CHAN_VOICE,
	volume = 1,
	level = 75,
	pitch = { 100, 100 },
	sound = { "vo/npc/male01/pain01.wav",
	"vo/npc/male01/pain04.wav",
	"vo/npc/male01/ow01.wav",
	"vo/npc/male01/startle02.wav" }
})
```

This above example will play random Half-Life 2 rebel male pain sounds whenever `vs_yourthing.soundtype` is called. In order to set this up, you can add your sound files in there instead, and change the `name` to what you want to be called. For the sake of making your editing easier, I suggest keeping a good naming convention. For example, in the Half-Life 2 VoiceSet pack these are named in the ways such was `vs_rebelmale.pain_minor`, `vs_rebelmale.respawn`, `vs_rebelmale.greeting`, etc. **IMPORTANT NOTE** These *MUST* be unique! If they are not unique then you will overwrite or have your sound overwitten with another!

**Notes**:
- You should ALWAYS use `CHAN_VOICE` for your sounds **EXCEPT** for death sounds. The engine is hard-coded to mute CHAN_VOICE audio if the entity playing the sound is dead. Set death sounds to `CHAN_AUTO`

### **[2]** Set up your VoiceSet.
Setting up the VoiceSet is the easier part of this whole process. Simply copy this table below into an autorun file, fill in the required bits, and then remove anything your VoiceSet does not need. The command called at the end will register your VoiceSet with the Draconic Base.

```lua
local NameThisTableAnything = {
	["ID"] = "SOMETHING_UNIQUE_NO_SPACES_NUMBERS_OR_SPECIAL_CHARACTERS",
	["Name"] = "Change to your VoiceSet's name.",
	["Pain"] = {
		["Minor"] = {""},
		["Medium"] = {""},
		["Major"] = {""},
		["Death"] = {""},
	},
	["Respawn"] = {""},
	["Reload"] = {""},
	["Hello"] = {""},
	["MoveIt"] = {""},
	["Agree"] = {""},
	["Disagree"] = {""},
	["Apologize"] = {""},
	["Question"] = {""},
	["RequestHelp"] = {""},
	["Insult"] = {""},
	["Compliment"] = {""},
	["Spotting"] = {
		["DeadBody"] = {""},
		["Generic_Enemy"] = {""},
		["Generic_Friendly"] = {""},
	},
	["Taunts"] = {
		["Cheer"] = {""},
		["Muscle"] = {""},
		["Dance"] = {""},
		["Zombie"] = {""},
		["Robot"] = {""},
		["Pers"] = {""},
		},
	},
}
DRC:RegisterVoiceSet(NameThisTableAnything)
```

**Notes**:
- You can remove anything from a VoiceSets table if it is unused.
- If you want to have something be a random chance of not playing, you can simply make the entry a multi-table entry and have one or more of the entries set to `draconic.silence`.
- The spotting system supports adding unique spot lines by entity class. This means within the "Spotting" section you can add another value of `["npc_headcrab"] = {""}` and the spotting system will pull this information to use this line when the player using your VoiceSet spots a headcrab.
- While VoiceSets does not currently support adding custom calls, this will be added in the near future.