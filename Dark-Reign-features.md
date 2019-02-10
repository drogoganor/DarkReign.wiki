The original Dark Reign had several features that were quite unique for RTSes of the time, and the mod currently does not implement all of them. Each of these features will need to be implemented at some point if this mod is to work like the original game.

Detailed information on DR features can also be found in the [Tactics Engine](http://drogoganor.net/dr/te.pdf) and [Construction Kit](http://drogoganor.net/dr/ckmanual.pdf) PDFs which are also available for download from the Auran site
([TE](https://www.auran.com/games/darkreign/drengine.htm), [CK](https://www.auran.com/games/darkreign/drconstructf.htm)). These manuals are made available under the following license: [legalman.txt](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/legalman.txt)

Please note that this is not a comprehensive list and we may be aware of other missing Dark Reign features. Please examine the [Issues list](https://github.com/drogoganor/DarkReign/issues) if you wish to lodge an issue about a missing feature.

## Features list

* [Water and Taelon resources](#water-and-taelon-resources)
* [Tile masking](#tile-masking)
* [Tile elevation](#tile-elevation)
* [Line of sight fog reveal](#line-of-sight-fog-reveal)
* [Unit orders menu](#unit-orders-menu)

### Water and Taelon resources

![DR resources 1](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/images/resources.jpg) ![DR resources 2](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/images/resources2.jpg) ![DR credits](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/images/drcredits.jpg)

[Issue#3](https://github.com/drogoganor/DarkReign/issues/3)

Resources in the original game were credits, water, and taelon. Water is harvested from fresh water springs, and when deposited at the Water Launch Pad, fills up the water meter. Once this water meter is filled, the player is credited with 3000 credits, and the water meter is depleted by a certain amount.

In OpenRA, we just deposit these resources directly as credits for now.

Taelon is harvested by freighters too, and when returned to power generators, fills up the Taelon meter. This Taelon increases the output of power generators by a significant amount. This is currently not implemented in any fashion in this mod.

### Tile masking

![DR tile masking 1](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/images/masking.jpg) ![no masking](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/images/masking2.jpg)

DR used monochrome mask images to combine two tile types together as transition tiles. OpenRA doesn't support this yet, though there is a TerrainRenderer class which could be filled out to achieve this.

The tile masking is used in several ways:
- To blend between tiles, including between shore edges and land
- To render a shadow effect cast by nearby elevated (or depressed) terrain. Tiles in the shadowed area are rendered with a darkened palette, with masked edges.
- To render darkened water tiles depending on tile elevation

It should be noted that the DR map format has 4 values for each tile, representing the terrain value at each corner. The Tactics Engine uses this to devise whether a tile should be a corner or edge and mask tiles accordingly. Tile placement and unit navigation uses the tile corners, instead of the tile center like OpenRA does.

For more information on how the original game tilesets work, see page 16 of the Tactics Engine manual.

### Tile elevation

![Elevation example with shadows](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/images/drelevation.jpg)

A unique feature of DR, the map also had an elevation layer. This is used in generating elevation shadowing as previously mentioned, but also applied a unit movement penalty. Elevation can be painted in the Construction Kit along with the terrain tile brush. Elevation is also used in the Auto-Ridge feature in the Construction Kit, which alters areas of steep terrain to use rougher tiles like cliffs.

Tile elevation can even be used to render deeper water. Shadowing is also applied to the water depending on the depth.

### Line of sight fog reveal

![DR line of sight](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/images/drlos.jpg)

DR has a unique way of calculating view through the shroud. It considers trees, rocks, etc. and also elevation. OpenRA doesn't currently support this (that I know of).

### Unit orders menu

![DR unit command menu](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/images/drcommandmenu.jpg)

DR had a sophisticated unit orders menu (leftmost).  OpenRA has a few of these features like unit command queueing and attack stances, but DR takes it a step further with a 3x3 behavior settings matrix, and distinct Scout, Harass, and Search & Destroy orders.