Unit, building, and weapon values for cost, HP, build time, movement speed, attack damage, attack speed are currently not all set up correctly to match the original game. But I have set up some units and their values correctly - note that movement speed, projectile speed, and reload speed are currently not matching the original values.

Building construction times are currently set very low for development purposes.

Original unit values are taken from DARK\deftxtEx:

* [Build.txt](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/Build.txt)
* [Weapon.txt](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/Weapon.txt)
* [Units.txt](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/Units.txt)

And dr_zaphod's unit & building values:

* [english.txt](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/english.txt)

### Unit conversion

Cost: (no change)
Health: (no change)
Build Time: (no change), but with BuildDurationModifier: 2486  (Manually calculated value to match the build time)
View range: (no change)
Movement speed: x10 definition value, feels ok, perhaps a little slow
Attack damage: (no change)
Reload delay: (no change), but feels too fast
Projectile speed: (english.txt value (pix per frame)) * (1024 / 24) # WPos tile max div tile pixel size. Feels too fast.
Projectile damage spread: (english.txt value (pix per frame)) * (1024 / 24) # WPos tile max div tile pixel size. Feels too large.
