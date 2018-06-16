The original Dark Reign had several features that were quite unique. This page is intended to document these features for those unfamiliar with Dark Reign. Each of these features will need to be implemented at some point if this mod is to work like the original game.

Detailed information on DR features can also be found in the [Tactics Engine](http://drogoganor.net/dr/te.pdf) and [Construction Kit](http://drogoganor.net/dr/ckmanual.pdf) PDFs.

### Building construction using Construction Rigs

![DR rig construction 1](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/images/drrig.jpg)
![DR rig construction 2](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/images/drrig2.jpg)

Building in the original had you pick a building from the build palette, place it, and having the rig move to the site and begin building - much like Starcraft or Warcraft.

OpenRA doesn't really support this yet. Instead for the DR mod, we have a single, tough Construction Rig that can build and acts as a mobile base provider. Something more like a commander in TA or Supcom.

### Water and Taelon resources

![DR resources 1](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/images/resources.jpg) ![DR resources 2](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/images/resources2.jpg) ![DR credits](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/images/drcredits.jpg)

Resources in the original game were credits, water, and taelon. Water and Taelon have their own bars, and when the player fills up either bar, they get ~3000 credits.

In OpenRA, we just deposit these resources directly as credits.

### Tile elevation

![Elevation example with shadows](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/images/drelevation.jpg)

A unique feature of DR, the map also had an elevation layer. Firing from an elevated position had stat benefits. It was also used for line of sight calculations, and even rendered shadows as you can see in the example above.

### Line of sight fog reveal

![DR line of sight](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/images/drlos.jpg)

DR has a unique way of calculating view through the fog. It considers trees, rocks, etc. and also elevation.

### Tile masking

![DR tile masking 1](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/images/masking.jpg) ![no masking](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/images/masking2.jpg)

DR used masks to combine two tile types together as transition tiles. OpenRA doesn't support this yet.

### Unit orders menu

![DR unit command menu](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/images/drcommandmenu.jpg)

DR had a sophisticated unit orders menu (leftmost).  OpenRA has a few of these features like unit command queueing and attack stances, but DR takes it a step further with a 3x3 behavior settings matrix, and distinct Scout, Harass, and Search & Destroy orders.