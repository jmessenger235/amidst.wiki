## Roadmap

### Amidst v4.0

We currently aim for the stable version Amidst v4.0. It contains support for many Minecraft 1.9 features and most of the features of AmidstExporter. It will be released as soon as Minecraft 1.9 is release.

### Amidst v4.1

Since we are not ready to include all features of [AmidstExporter](https://github.com/Treer/AmidstExporter) in Amidst v4.0, we plan to release another stable version Amidst v4.1, which includes all features of AmidstExporter.

The advantage of merging the tools is that it allows the users to use all functionality of both tools without installing both of them. Also, it reduces the development overhead.

## Release notes for the stable v4.0 release (will be removed from the wiki)

This is a summary of the notable changes since Amidst v3.7, which is the last release in [the old repository](https://github.com/skiphs/AMIDST). For more detailed information have a look at #1 and the releases notes for the v4.0 beta versions.

**New features displayed in the world**
* igloos
* mineshafts
* ocean monuments
* 1.9 strongholds
* the end dimension
* the end cities
* reduced false positives for villages
* increased accuracy of structures
* fixed nether fortress locations
* fixed player locations for the nether
* renamed the biome "Sky" to "The End"
* the world spawn is now read from the save game

**Player loading, moving and saving**
* improved workflow for player moving
* fixed the player in the sky issue by asking the user for the new y coordinate when a player is moved
* fixed player moving context menu on linux (did not show up on right click)
* added support for the `playerdata` directory, which is how players are stored since Minecraft 1.7.6 (saving and loading)
* added implementation of another web-service to request player names and skins by uuid
* added implementation of another web-service to request player uuids by name
* reworked how save games are recognised as single- or multiplayer

**GUI**
* reworked menu structure
* reworked keyboard shortcuts and Mnemonics
* added scale widget
* added world type widget
* added menu entry switch profile
* added menu entry goto spawn
* added menu entry reload player locations
* added menu entry how can I move a player?
* debug widget prevented the user to enter the biome highlight mode
* updated information in About window

**Changes under the hood**
* changed the update mechanism to work with the new project location
* increased the system requirements to Java version 8
* improved the command line interface
* removed google analytics tracker
* removed unused libraries and code
* cleaned up the source code
* used a code formatter (from eclipse)
* added documentation
* automated the build process
* added tests to ensure the world generation is not changed by accident