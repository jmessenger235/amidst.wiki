When Amidst is started using a Minecraft 1.9 profile, a map of The End is available from the Layers menu.


## What are "Likely" and "Possible" End cities?

Until I get some hard data, I'll estimate there's something like an 85% probability of a city being located where a "Likely End City" is marked, but perhaps only a 10% probably where the Possible End Cities are marked.

Amidst doesn't fully generate the Minecraft terrain, instead it shows a map outlining where and how Minecraft will generate the terrain.

The End map shows all the locations where an End city might be located, but the landscape must reach a certain height for a city to form, so without fully generating the terrain Amidst can't know for certain if the landscape will support a city.

However, Amidst still has a pretty good idea of whether the landscape will support a city, thus "Likely End Cities" vs. "Possible End Cities".

## Why are the miniature islands displayed as a grid pattern?

Unfortunately the miniature islands aren't determined by the world's seed - they depend on which parts of the End you have visited, and in which order. For example, approaching the same location from different directions leads to this: 

![the end rocky shore](https://cloud.githubusercontent.com/assets/6390507/12377647/db1061d6-bd78-11e5-808d-16c7b62b215b.jpg)

So the End map shows a miniature island pattern to indicate the areas where they can be found, rather than showing actual positions.

(Note that the island locations are fixed the first time they are generated - the two images above were taken by creating two separate worlds that shared the same seed. Positions of Chorus trees are similarly not determined by the seed)

##Why does the map show the islands as circles?

The End map gives a good idea of the location and shape of the large land masses, but not their coastlines.

The map is showing the "cores" of the large End islands, in reality the [island coastlines won't be perfectly round and may even join together](http://i.imgur.com/L0tVsxd.jpg) to bridge multiple cores together into one giant island.