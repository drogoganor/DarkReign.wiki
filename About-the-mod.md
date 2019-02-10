![DR logo](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/images/drcoverart.png)

This mod was created in March 2018 after I discovered the [OpenRA](http://www.openra.net/) real-time strategy engine. In truth I am not a Dark Reign fanatic from way back but I have a friend who was, and having played a few LAN matches with him over the years I grew fond of DR.

Most of the mod's yaml was created by hand referencing the values in DR's deftextex definition files. Some values could not be directly translated to OpenRA's engine so they were converted according to the values in [this spreadsheet](https://github.com/drogoganor/DarkReign/raw/master/mods/dr/The%20Spreadsheet.xlsx) (MS excel format; sorry!)

Many questions still remain about how to implement certain features as summarized on the [Dark Reign features page](https://github.com/drogoganor/DarkReign/wiki/Dark-Reign-features).

The mod does not include the original campaign maps and might never due to the complexity of some of the scripting which would need to be converted by hand to OpenRA's map format. However, there is a map importing feature to import multiplayer or single player maps - minus scripting, paths, etc.

Thanks to the OpenRA developers and Dark Reign community members who have helped me create this mod!

## The Dark Reign community

A new [Discord channel](https://discord.gg/hJ2KtwX) has popped up and the old [darkreign.ws](https://darkreign.ws) community site has been revamped with an updated community release of the game. If you're interested in the original game and want to play some online multiplayer, feel free to join the Discord.

## Converting Dark Reign maps

You can convert a multiplayer map to the OpenRA format by copying the DR map folder to the `engine` directory and running the following command:

`OpenRA.Utility.exe dr --import-dr-map "MULTI/2drybed/2drybed.MAP"`

Or if you want to convert a single player map (excluding scripting, paths, etc), you can use the following:

`OpenRA.Utility.exe dr --import-dr-campaign-map "FIXED/M01F/M01F.MAP"`

This will convert the map and place the result in the main folder as `2drybed.oramap`, for example. Once converted, you must copy this map to your OpenRA Dark Reign maps folder at `<OpenRA Documents Directory>/maps/dr/<release version>/`

## Other OpenRA mods

There are some other superb mods for OpenRA which you might want to check out:

* [Krush, Kill 'n' Destroy](https://www.kknd-game.com/)
* [Shattered Paradise](https://www.moddb.com/mods/shattered-paradise/downloads), a mod based on Tiberian Sun.