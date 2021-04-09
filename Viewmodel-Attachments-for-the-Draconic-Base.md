This page describes the **required** orientation & naming for attachments on viewmodels for guns on the Draconic Base.

### Muzzles
The #1 rule of thumb for muzzles: All rotation values must be set to 0. More specifically, please observe the following image:
<hr>

![](https://i.imgur.com/OJipP83.png)

<hr>

But why is this so important? Because the dynamic camera movements are relative to the muzzle attachment. An upside-down muzzle attachment, or one facing sideways, will result in snappy camera movements, or the camera randomly rolling sideways during animations.

Rule #2 of muzzle attachments on the Draconic base, they **MUST** be named `muzzle`!
Any attempts to use a muzzle attachment on a weapon viewmodel on the Draconic Base is very likely to result in visual errors with effects.

### Ejection ports

Quick and easy, just name it "1", and make sure the X axis (red line) is facing the direction you want the shell to eject towards. Make sure the Z axis (blue line) is pointing relatively upwards to the ejection port.