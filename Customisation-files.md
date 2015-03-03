Add customization files to config/roguelike_dungeons/settings/

The "settings" directory is not created automatically, you need to manually add it.

Settings files can be named whatever you like, but order matters when using inheritance.

## Structure
* Object
  * "name" : String - required field - can be whatever you want, but make it unique or you'll overwrite previous settings files with the same name.
  * "inherit" : Array - optional field - a list of previous settings.
     * String - Name of previous setting to use. Interpreted from left to right.
  * "criteria" : Object - See Spawning Criteria below
  * "levels" : Object - optional field - 
    * "0" to "4": Object - [Level Setting](https://github.com/Greymerk/minecraft-roguelike/wiki/Level-Settings)

## Organizing files

Files are parsed in alphabetical order. Rename them so that files that inherit are defined after files that define a setting that is inherited from.

## Spawning Criteria

Spawn criteria is a setting defined in a settings file used to control where a dungeon will spawn.

### Criteria Structure

All fields are optional. Adding no fields will permit the dungeon to spawn anywhere, unless overridden by settings in the global config file.

* "dimensionBL": Array - dimension blacklist
  * int - Dimension ID
* "dimensionWL": Array - dimension blacklist
  * int - Dimension ID
* "biomes": Array
  * String - Biome Name
* "biomeTypes": Array
  * String - Forge Biome Dictionary Name
* "weight": int - If multiple criteria are met, weight will determine the odds of each settings file being picked for generation at the time that a dungeon is spawned.

