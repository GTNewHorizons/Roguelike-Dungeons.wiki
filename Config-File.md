The roguelike.cfg file is auto-generated the first time a chunk is loaded. it contains the following fields.

* levelRange=80
  * The distance from the stairs dungeon levels will spread
* levelMaxRooms=30
  * The maximum number of rooms that will spawn in a dungeon
* spawnFrequency=10
  * A roughly inverse logarithmic scale value. see table below
* dimension=0
  * White list of dimensions in which dungeons will spawn
* preciousBlocks=true
  * If set to false, precious blocks like diamond/gold/lapis blocks will be omitted from dungeon generation. (unless included by a theme)
* levelScatter=10
  * how far apart the rooms should be
* generous=true
  * Whether helpful features like brewing stands, ender chests, enchanting stations, anvils should generate.
* doNaturalSpawn=true
  * If set to false dungeons will not naturally spawn, however may still be spawned in using a command.
* looting=0.085
  * A scale of the probability of mob drops. if set to 0 will require looting enchant to get drops.