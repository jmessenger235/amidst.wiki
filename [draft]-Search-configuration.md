### Search configuration file

You should add a file called search.json next to the Amidst jar file. Here's an sample configuration:

```
{
  "continuousSearch": false,
  "biomeFilters": [
    {"distance": 1024, "biomes": ["Mesa (Bryce)", "Mesa Plateau F M", "Mesa Plateau M"] },
    {"distance": 4096, "biomes": ["Mushroom Island", "Mushroom Island M"]}
  ],
  "structureFilters": [
    {"distance": 1024, "structure": "Village", "minimum": 1}
  ]
}
```

If continuous search is set to true, the search keeps finding new seeds and setting them in the main window. You should run this with the history logger, then review the seeds it found. Defaults to false.

The biome filters match if ANY of the list of biomes are present within the distance from 0,0. The names of the biomes must match the listing in amidst.mojangapi.world.biome.Biome.java.

The structure filters match if there are at least minimum count of that structure within the distance from 0,0.

All distances must be a multiple of 512.

### Biome names for version 1.9

Ocean, Plains, Desert, Extreme Hills, Forest, Taiga, Swampland, River, Hell, The End, Frozen Ocean, Frozen River, Ice Plains, Ice Mountains, Mushroom Island, Mushroom Island Shore, Beach, Desert Hills, Forest Hills, Taiga Hills, Extreme Hills Edge, Jungle, Jungle Hills, Jungle Edge, Deep Ocean, Stone Beach, Cold Beach, Birch Forest, Birch Forest Hills, Roofed Forest, Cold Taiga, Cold Taiga Hills, Mega Taiga, Mega Taiga Hills, Extreme Hills+, Savanna, Savanna Plateau, Mesa, Mesa Plateau F, Mesa Plateau, Ocean M, Sunflower Plains, Desert M, Extreme Hills M, Flower Forest, Taiga M, Swampland M, River M, Hell M, Sky M, Frozen Ocean M, Frozen River M, Ice Plains Spikes, Ice Mountains M, Mushroom Island M, Mushroom Island Shore M, Beach M, Desert Hills M, Forest Hills M, Taiga Hills M, Extreme Hills Edge M, Jungle M, Jungle Hills M, Jungle Edge M, Deep Ocean M, Stone Beach M, Cold Beach M, Birch Forest M, Birch Forest Hills M, Roofed Forest M, Cold Taiga M, Cold Taiga Hills M, Mega Spruce Taiga, Mega Spruce Taiga (Hills), Extreme Hills+ M, Savanna M, Savanna Plateau M, Mesa (Bryce), Mesa Plateau F M, Mesa Plateau M

### Supported structure names

Stronghold, Jungle Temple, DesertTemple, Igloo, Witch Hut, Village, Ocean Monument, Mineshaft

Search currently does not support End or Nether structures.
