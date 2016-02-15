## Which Minecraft versions are supported?

We support Minecraft versions from 1.0 up to the latest snapshot. If you find an issue with a specific Minecraft version, [please report it](https://github.com/toolbox4minecraft/amidst/issues/new).

### Can I use Amidst with the Windows 10, Console or Pocket Edition of Minecraft?

No. Amidst only supports the PC/Mac edition of Minecraft. It does not support the Windows 10, Xbox, Playstation and Pocket Edition.

### Can I use Amidst with a modded Minecraft version?

In general, Amidst is not designed to support modded Minecraft versions. Especially, it cannot display biomes that are introduced by mods. However, if it is a mod that does not alter the biome generation, Amidst might just work fine with it. As always: Do this at your own risk. We consider all bug reports about modded Minecraft versions to be invalid.

## How can I run Amidst?

To run Amidst, you directly executed the Amidst jar file. You do **not** need to insert it into the Minecraft jar file, like it is the case for many other mods. If you need more control, you can use the [Command Line Interface](https://github.com/toolbox4minecraft/amidst/wiki/Command-Line-Interface).

### What are the System Requirements to run Amidst?

* Operating System: Any
* Java Version: at least Java 8

## What is all the information in the window title?

The window title contains the following information:

* the Amidst version
* the selected Minecraft launcher profile
* the selected Minecraft version
* the recognised Minecraft version

### What is the difference between the Minecraft version and launcher profile?

A Minecraft version is a specific version of the Minecraft game code.

The Minecraft launcher allows you to create multiple profiles. You can choose a custom name for each profile and assign a Minecraft version that should be used for it. You can also specify a custom directory for the profile, that is used to store the save games.

### What is the difference between the selected and the recognised Minecraft version?

The selected Minecraft version is the Minecraft version associated with the selected launcher profile.

The recognised Minecraft version depends on information that is taken from the actual Minecraft game code (the jar file).

### Why do you extract the recognised Minecraft version from the jar file?

We use the recognised version to determine which Amidst features should be activated, e.g. the used mineshaft algorithm. We do this, because it allows Amidst to be executed only from the jar file, without knowing the Minecraft version.

However, the algorithm to extract the recognised Minecraft version from the Minecraft game code is not as good as it should be. This means, some actually different Minecraft versions are mapped to the same recognised Minecraft version. For example, the versions 1.8.9, 1.8.8, 1.8.7, 1.8.6, 1.8.5 and 1.8.4 are all mapped to the recognised Minecraft version 1.8.9. This means, we cannot enable or disable Amidst features for one of the given versions, but only for all of them.

## How can I move a player?

If you load the world from a Minecraft save folder, you can change the player locations.

* Scroll the map to and right-click on the new player location, this opens a popup menu.
* Select the player you want to move to the new location.
* Enter the new player height (y-coordinate).
* Save player locations.

**WARNING**: This will change the contents of the save folder, so there is a chance that the world gets corrupted. We try to minimize the risk by creating a backup of the changed file, before it is changed. If the backup fails, we will not write the changes. You can find the backup files in a sub folder of the world, named `amidst/backup`. Especially, make sure to not have the world loaded in Minecraft during this process.

## When I load a world file I am asked whether I want to load the Singleplayer or Multiplayer players. What does that mean?

Minecraft worlds have three different locations to store player information:

* the `level.dat` file contains the singleplayer player
* the `players` directory contains all multiplayer players by name, this was used before Minecraft 1.7.6
* the `playerdata` directory contains all multiplayers players by uuid, this is used since Minecraft 1.7.6

If the `players` and the `playerdata` directory exist, we will simply ignore the `players` directory, since it contains outdated information. However, other situations cannot be decided automatically. If the world was only used by a server, there will be no player information in the `level.dat`, so we will just load the multiplayer players. However, if the map was ever loaded as a singleplayer world, the `level.dat` file will create singleplayer information. Also, the `playerdata` directory will contain information about all the players that used the world as singleplayer world. Of course we could just display the singleplayer player and the multiplayer players, however this might lead to an issue when you want to move the singleplayer player. When the world is loaded as singleplayer world, Minecraft will simply ignore and overwrite the information in the multiplayer directory, that belongs to the player that opened the world. Thus, if you move your player instead of the singleplayer player, this will have no effect.

**tl;dr** If you use the world just as a singleplayer world, simply choose Singleplayer.

## How can I get in contact?

Please have a look at [the README](https://github.com/toolbox4minecraft/amidst/blob/master/README.md). If that does not fit your intend please create a post in the minecraftforum thread. If you still want to get in contact, for example to submit confidential information, please mail to toolbox4minecraft+amidst@gmail.com

## How can I report a bug?

Before reporting a bug please try to find a solution for it in [the wiki](https://github.com/toolbox4minecraft/amidst/wiki) and [FAQ](https://github.com/toolbox4minecraft/amidst/wiki/FAQ). If you cannot find it there, please collect as many information as possible and [create a new issue](https://github.com/toolbox4minecraft/amidst/issues/new). Please include the following information:
* the error message, if any
* the used Minecraft version
* the used Java version
* the used operating system