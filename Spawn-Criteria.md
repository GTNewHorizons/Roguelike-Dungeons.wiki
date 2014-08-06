Spawn criteria is a setting defined in a settings file used to control where a dungeon will spawn.

## Structure

All fields are optional. Adding no fields will permit the dungeon to spawn anywhere, unless overridden by settings in the global config file.

* "dimensionBL": Array - dimension blacklist
  * int - Dimension ID
* "dimensionWL": Array - dimension blacklist
  * int - Dimension ID
* "biomes": Array
  * String - Biome Name
* "weight": int - If multiple criteria are met, weight will determine the odds of each settings file being picked for generation at the time that a dungeon is spawned.