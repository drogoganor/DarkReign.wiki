The original Dark Reign had several features that were quite unique. This page is intended to document these features for those unfamiliar with Dark Reign. Each of these features will need to be implemented at some point if this mod is to work like the original game.

Detailed information on DR features can also be found in the [Tactics Engine](http://drogoganor.net/dr/te.pdf) and [Construction Kit](http://drogoganor.net/dr/ckmanual.pdf) PDFs.

### Water and Taelon resources

![DR resources 1](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/images/resources.jpg) ![DR resources 2](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/images/resources2.jpg) ![DR credits](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/images/drcredits.jpg)

[Issue#3](https://github.com/drogoganor/DarkReign/issues/3)

Resources in the original game were credits, water, and taelon. Water is harvested from fresh water springs, and when deposited at the Water Launch Pad, fills up the water meter. Once this water meter is filled, the player is credited with 3000 credits, and the water meter is depleted by a certain amount.

In OpenRA, we just deposit these resources directly as credits for now.

Taelon is harvested by freighters too, and when returned to power generators, fills up the Taelon meter. This Taelon increases the output of power generators by a significant amount. This is currently not implemented in any fashion in this mod.

### Tile elevation

![Elevation example with shadows](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/images/drelevation.jpg)

A unique feature of DR, the map also had an elevation layer. Firing from an elevated position had stat benefits. It was also used for line of sight calculations, and even rendered shadows as you can see in the example above.

### Line of sight fog reveal

![DR line of sight](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/images/drlos.jpg)

DR has a unique way of calculating view through the fog. It considers trees, rocks, etc. and also elevation.

### Tile masking

![DR tile masking 1](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/images/masking.jpg) ![no masking](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/images/masking2.jpg)

DR used masks to combine two tile types together as transition tiles. OpenRA doesn't support this yet, though there is a TerrainRenderer class which could be filled out to achieve this.

The tile masking is used in several ways:
- To blend between tiles, including shore edges
- To render a shadow effect cast by nearby elevated (or depressed) terrain. Tiles in the shadowed area are rendered with a darkened palette, masked by the tile mask images.
- To render darkened water tiles depending on tile elevation

It should be noted that the DR map format has 4 values for each tile, representing the terrain value at each corner. The Tactics Engine uses this to devise whether a tile should be a corner or edge and mask tiles accordingly. Tile placement and unit navigation uses the tile corners, instead of the tile center like OpenRA does.

For more information on how the original game tilesets work, see page 16 of the [Tactics Engine manual](http://drogoganor.net/dr/te.pdf).

### Unit orders menu

![DR unit command menu](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/images/drcommandmenu.jpg)

DR had a sophisticated unit orders menu (leftmost).  OpenRA has a few of these features like unit command queueing and attack stances, but DR takes it a step further with a 3x3 behavior settings matrix, and distinct Scout, Harass, and Search & Destroy orders.