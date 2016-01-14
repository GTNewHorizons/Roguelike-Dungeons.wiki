The in-game commands are mainly intended for debugging and testing.

## Dungeons commands

* `roguelike dungeon X Z`
  * where X and Z are the X/Z parts of the coordinates where you want to spawn the dungeon
* `roguelike dungeon here`
  * spawn a dungeon at the location of the caller
* `roguelike dungeon nearby`
  * spawn a dungeon somewhere near the caller
* `roguelike dungeon [here | nearby | X Z] setting`
  * where setting is a name defined in a [Dungeon Setting](https://github.com/Greymerk/minecraft-roguelike/wiki/Dungeon-Settings)
* `roguelike config reload`
  * reload the [Config File](https://github.com/Greymerk/minecraft-roguelike/wiki/Config-File) settings at runtime