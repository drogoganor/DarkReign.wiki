Unit, building, and weapon values for reload delay, movement speed, build time, projectile speed and projectile damage spread are currently not all set up correctly to match the original game. But I have set up some units and their values correctly to match the original game.

Building construction times are currently set very low for development purposes.

Original unit values are taken from DARK\deftxtEx:

* [Build.txt](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/Build.txt)
* [Weapon.txt](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/Weapon.txt)
* [Units.txt](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/Units.txt)

And dr_zaphod's unit & building values:

* [english.txt](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/english.txt)

### Unit conversion

| Property                 | Conversion                            | Comment
| ------------------------ | ------------------------------------- | ------------- |
| Cost                     | (no change)                           | 
| Health                   | (no change)                           | 
| View range               | (no change)                           | 
| Attack damage            | (no change)                           | 
| Reload delay             | (no change)                           | Feels too fast
| Movement speed           | x10 value                             | Feels ok, perhaps a little slow
| Build Time               | (no change)                           | BuildDurationModifier: 2486  (Manually calculated to match the build time)
| Projectile speed         | (value (pix per frame)) * (1024 / 24) | WPos tile max / tile pixel size. Feels too fast.
| Projectile damage spread | (value (pix per frame)) * (1024 / 24) | WPos tile max / tile pixel size. Feels too large.

Projectile speed, spread, and attack reload delay values are from [english.txt](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/english.txt)