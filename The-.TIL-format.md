The .TIL format used by Dark Reign tilesets is currently unknown. While the .SPR format was cracked by dr_zaphod in his readspr.c utility, the tileset format remains unknown.

For each tileset, there are 16 types of base tile, with 8 art variations each. There are also edge/outer corner/inner corner transition tiles for the edges of where land meets water.

![Dark Reign editor showing tile types and corner types](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/images/dreditor.jpg)

Note the selections R and 1 - 8 under the tile palette on the right. These are to select between the 8 different art variations for each tile. R is Random - it will paint a random art variation when you place tiles on the map.

Some water tiles are animated.

This mod doesn't use the .TIL files for the map tilesets. Instead all tile variations and types for each tileset has been screenshotted from the editor, and processed into an indexed format manually after the fact. It's for this reason that there's no smooth tile type edges in the mod - we don't have the source masks (or the implementation) for drawing a smooth transition between the two.

IceReaper has taken a look at the .TIL format with the following comments:

> The whole file is an uncompressed list of tiles, 24x24 grouped into chunks, every chunk preceded by an int.
> 
> int "should" contain the chunksize, not quite sure yet. could also be multiple byte values or contain a mask.
> 
> The .pal file is BTW also no palette but contains tiles.
> 
> Ha! its not an int, it's a byte per tile.
> 
> Every tileset is basicaly the same. it has 16 different tiles, every tile has 8 variants. Additionally there are masks to generate the shores, etc.
> 
> Tiles may be animated, so there is a frame counter, which is usually 1.

Thanks IceReaper!