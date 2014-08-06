To add customization files to config/roguelike_dungeons/settings/

## Structure

* "name" : String - required field - can be whatever you want, but make it unique or you'll overwrite previous settings files with the same name.
* "inherit" : Array - optional field - a list of previous settings files to apply to the current one. overrides from left to right, meaning that same setting in the right most file will override a setting from the ones on the left.
* "criteria" : Object - See Spawning Criteria below
* "[levels](https://github.com/Greymerk/minecraft-roguelike/wiki/Level-Settings)" : Object - optional field - an object containing optional level settings from 0 to 4. You may leave this blank if you just want to define a settings file as a combo using inheritance. I recommend only inheriting in files without a levels field, but that's up to you.

## Organizing files

Files are parsed in alphabetical order. Rename them so that files that inherit are defined after files that define a setting that is inherited from.

## Spawning Criteria

Spawn criteria is a setting defined in a settings file used to control where a dungeon will spawn.

### Structure

All fields are optional. Adding no fields will permit the dungeon to spawn anywhere, unless overridden by settings in the global config file.

* "dimensionBL": Array - dimension blacklist
  * int - Dimension ID
* "dimensionWL": Array - dimension blacklist
  * int - Dimension ID
* "biomes": Array
  * String - Biome Name
* "weight": int - If multiple criteria are met, weight will determine the odds of each settings file being picked for generation at the time that a dungeon is spawned.

