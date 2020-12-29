[S] : Server-sided<br>
[C] : Client-sided<br>
[S/C] : Both realms.<br>

[S/C] : `CTFK(<tab> table, <value> string)`<br>
"Check Table For Key". Runs through a `table` and returns true/false if it contains the given string or not.
 * `tab` : The table to run through
 * `value` : The string (key) to look for.

[C] : `ReturnKey( <action> string )`<br>
Gets the key bound to a given keybind string. e.g. `+attack". Returns "```<NO KEY>```" string if no key is bound. Returns the bound key as a string otherwise.

[S] : `DRCSound(<source> entity, <near> sound, <far> sound, <distance> integer)`<br>
The function used to play a scripted sound with near/far non-mono sounds.
 * `source`: The entity that the sound originates from
 * `near` : The sound to play when inside the minimum `distance`
 * `far` : The sound to play when outside the minimum `distance`, on top of `near`.
 * `distance` : The distance the player must be from the `source` to hear the `far` sound.