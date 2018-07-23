Welcome to the Dark Reign mod for OpenRA wiki!

This mod uses the content files from the freely available Dark Reign demo release. Alternatively you can install the content files from the original and expansion CD's.

## Installing the mod

- Download the latest version of the DarkReign mod repository from https://github.com/drogoganor/DarkReign/archive/DarkReign.zip.
- Unzip it and run `make all` (in the command line) on Windows and `make` on Unix systems.
- Use `launch-game.cmd` on Windows and `launch-game.sh` on Unix systems to run Dark Reign.

## Installing the content

When you run the game, you will be prompted to install content from the demo or the original game.

![Content install prompt](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/images/install1.jpg)

You can select Quick Install, which will retrieve the game files from a mirror of the freely available demo of Dark Reign.

![Advanced install prompt](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/images/install2.jpg)

You can also select Advanced Install, if you want to install from original game discs, or download optional tilesets and music.

### Installing from Disc
If you own the original CDs:

1. Insert or mount the disc.
2. Select "Advanced Install" from the Content manager menu.
3. Select "Detect Disc or Installation".
4. Your disc should show up in the menu. Select Continue to copy files.

![DR disc content install prompt](https://github.com/drogoganor/DarkReign/blob/master/mods/dr/reference/images/install3.jpg)

Once this is complete, click "Continue" to start the game.

## Development Notes
If you're developing on Windows with Visual Studio you'll probably need to set the OpenRA.Game command line arguments to "Game.Mod=dr Engine.ModSearchPaths=..\mods"