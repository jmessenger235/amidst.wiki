### Warning

These features are currently experimental! They are not yet in any release! They may not work and they may change!

### Building a Search File

To create a search file you will need to create a file named search.json in the same location as the amidst application. This file allows you to define the different criteria for the search. Once you create this file if you run amidst you should see an option under the file menu that says, "Search for random seed". If you press this, it will begin searching using the criteria specified in the search file.

#### High Level Settings

    continuousSearch
This setting is a Boolean and can be either true or false. It defaults to false, and is not a required parameter. If set to true, the search will continue to search for new seeds that match the criteria after it finds the first result. If it is false, then the first result will be found, displayed, and then the search will stop.

    searchName
This is a string value and it is the name of the search. It defaults to "Unnamed Search" if a name is not provided.

    startingSeed
This is a long parameter. It is to specify the seed that amidst should start searching at. If you leave this unchanged when you stop and then restart a search, the same seeds will be searched. This parameter is not required. If you do not provide it, amidst will choose each seed it checks at random.

#### Biome Filter Settings
This is an array of filters, each filter must at least the required criteria from the list below. You do not need to specify any biome filters, but if left unspecified, the search will not look for any biome filters.

    distance
This parameter specifies the maximum distance that from 0,0 that this filter will look for any of the specified biomes. This value must be evenly divisible by 512. This value is required.

    biomes
This is an array of biomes that specifies which biomes will match this filter. It is useful to search for biomes in the same family; such as Mushroom Island and Mushroom Island M. This value is required.

    group
This is the name of the group this filter is part of. This is used to help identify why a seed matched in the search results file. The default value is "Default". This value is not required.

    scoreValue
This is the score that is summed and added to the log if the filter matches. The default value is zero. Meaning that the filter must match in order for a seed to be considered to match the search. This value is not required.

#### Structure Filter Settings
This is an array of filters, each filter must at least the required criteria from the list below. You do not need to specify any structure filters, but if left unspecified, the search will not look for any structures.
    distance
This parameter specifies the maximum distance that from 0,0 that this filter will look for the specified structure. This value must be evenly divisible by 512. This value is required.

    structure
The name of the structure to look for while searching.

    minimum
This is the minimum number of structures required within the specified distance to match this filter. This value is not required.

    group
This is the name of the group this filter is part of. This is used to help identify why a seed matched in the search results file. The default value is "Default". This value is not required.

    scoreValue
This is the score that is summed and added to the log if the filter matches. The default value is zero. Meaning that the filter must match in order for a seed to be considered to match the search. This value is not required.


#### A Complete Example
The following is an example of a complete search file 
```javascript
{
    "continuousSearch": true,
    "searchName": "Example",
    "structureFilters": [
        {"distance": 2048, "structure": "Dual Witch Hut"},
        {"distance": 1024, "structure": "Village"},
        {"distance": 1024, "structure": "Village", "scoreValue": 1}
    ],
    "biomeFilters": [
        {"distance": 512, "biomes": ["Mushroom Island", "Mushroom Island M"], "group": "Mushroom Island Spawn"},
        {"distance": 2048, "biomes": ["Mushroom Island", "Mushroom Island M"]},
        {"distance": 2048, "biomes": ["Jungle M", "Jungle Hills M", "Jungle Edge M"]},
        {"distance": 2048, "biomes": ["Mesa (Bryce)", "Mesa Plateau F M", "Mesa Plateau M"]}
    ]
}
```

#### Recommendations for Effective Usage

The most effective way to use the search is to make sure that you take advantage of the scoring feature for more complex search criteria. Only the things that you must have in a seed should be put as required. Everything else should have a score. This allows you to find more results so that you can then review the seeds that were found based on the scoring to examine them more closely and look at the better ones. This will also help you to get a better feel for how realistic your seed criteria are. Some of the more complex searches can take sometimes an hour or even more sometimes to find even a single result and some others might run for days and not find anything at all because the criteria are so complex.

Now on to the nuts and bolts. What is the best way of going about doing that. Find the farthest distance you are willing to go to get to whatever is in the filter and create all of your filters as required at that level then create a copy of the filters, reduce their distance by half and add a score value that reflects your priority that that biome is close. Although you can do this for all biomes, this strategy is more effective for rare biomes such as jungle or ice plain spikes. 

#### An Example:
For the purposes of this example we are using 4096 as the maximum distance and 2048 as the preferred maximum distance.  For longer distances, it may be prudent to do three or even four distance steps. Based on the scoring below, an ideal seed would appear with a score of 40 (the sum of all the scores).
```javascript
{
    "continuousSearch": true,
    "searchName": "Advanced Weighted Example Search",
    "structureFilters": [
        {"distance": 4096, "structure": "Dual Witch Hut"},
        {"distance": 2048, "structure": "Dual Witch Hut", "scoreValue": 10}
    ],
    "biomeFilters": [
        {"distance": 4096, "biomes": ["Mushroom Island", "Mushroom Island M"]},
        {"distance": 2048, "biomes": ["Mushroom Island", "Mushroom Island M"], "scoreValue": 10},
        {"distance": 4096, "biomes": ["Jungle M", "Jungle Hills M", "Jungle Edge M"]},
        {"distance": 2048, "biomes": ["Jungle M", "Jungle Hills M", "Jungle Edge M"], "scoreValue": 10},
        {"distance": 4096, "biomes": ["Mesa (Bryce)", "Mesa Plateau F M", "Mesa Plateau M"]},
        {"distance": 2048, "biomes": ["Mesa (Bryce)", "Mesa Plateau F M", "Mesa Plateau M"], "scoreValue": 10}
    ]
}
```

### History Format

The search functionality in amidst will always log the search results. These results are logged in SearchResults.txt next to the amidst application.

The results will be  writes a single line per seed. The line has the following format:

    recognized version, time stamp, seed as a long integer, search name, search group, result score 

Note: there is no comma at the end.

### Searchable Structures

The following structures can be searched for using the structure filter section:

* Stronghold
* Jungle Temple
* Desert Temple
* Igloo
* Witch Hut
* Dual Witch Hut
* Triple Witch Hut **(Rare)**
* Quad Witch Hut **(Rare)**
* Village
* Ocean Monument
* Mineshaft

Structures marked as rare are combination structures that can take several hours or more to find on their, depending on your luck. Additional criteria could cause the filter that contains them to run for longer than a day with no results. it is therefore recommended to only require a Dual Witch Hut and then add a score to the values for triple and quad witch huts.

Search currently does not support End or Nether structures.

### Searchable Biomes

The following biomes can be searched for using the biome filter section:

* Ocean
* Plains
* Desert
* Extreme Hills
* Forest
* Taiga
* Swampland
* River
* Hell
* The End
* Frozen Ocean
* Frozen River
* Ice Plains
* Ice Mountains
* Mushroom Island
* Mushroom Island Shore
* Beach
* Desert Hills
* Forest Hills
* Taiga Hills
* Extreme Hills Edge
* Jungle
* Jungle Hills
* Jungle Edge
* Deep Ocean
* Stone Beach
* Cold Beach
* Birch Forest
* Birch Forest Hills
* Roofed Forest
* Cold Taiga
* Cold Taiga Hills
* Mega Taiga
* Mega Taiga Hills
* Extreme Hills+
* Savanna
* Savanna Plateau
* Mesa
* Mesa Plateau F
* Mesa Plateau
* Ocean M
* Sunflower Plains
* Desert M
* Extreme Hills M
* Flower Forest
* Taiga M
* Swampland M
* River M
* Hell M
* Sky M
* Frozen Ocean M
* Frozen River M
* Ice Plains Spikes
* Ice Mountains M
* Mushroom Island M
* Mushroom Island Shore M
* Beach M
* Desert Hills M
* Forest Hills M
* Taiga Hills M
* Extreme Hills Edge M
* Jungle M
* Jungle Hills M
* Jungle Edge M
* Deep Ocean M
* Stone Beach M
* Cold Beach M
* Birch Forest M
* Birch Forest Hills M
* Roofed Forest M
* Cold Taiga M
* Cold Taiga Hills M
* Mega Spruce Taiga
* Mega Spruce Taiga (Hills)
* Extreme Hills+ M
* Savanna M
* Savanna Plateau M
* Mesa (Bryce)
* Mesa Plateau F M
* Mesa Plateau M

