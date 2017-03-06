Add customization files to config/roguelike_dungeons/settings/

The "settings" directory is not created automatically, you need to manually add it.

Settings files can be named whatever you like, but order matters when using inheritance.

## Organizing files

Files are parsed in alphabetical order. Rename them so that files that inherit are defined after files that define a setting that is inherited from.

## Structure
* Object
  * "name" : String - required field - can be whatever you want, but make it unique or you'll overwrite previous settings files with the same name.
  * "inherit" : Array - optional field - a list of inherited previous settings.
     * String - Name of previous setting to use. Interpreted from left to right.
  * "criteria" : Object - see [Criteria](https://github.com/Greymerk/minecraft-roguelike/wiki/Criteria)
  * "tower" : Object - optional - see [Tower](https://github.com/Greymerk/minecraft-roguelike/wiki/Tower-Settings)
  * "overrides" : Array (Setting Types) - optional
    * String (LOOT, LOOTRULES, SECRETS, ROOMS, THEMES, SEGMENTS, SIZE, GENERATORS)
  * "loot_rules" : Array - optional - 
    * Object - see [Loot](https://github.com/Greymerk/minecraft-roguelike/wiki/Loot-Customisation)
  * "levels" : Object - (optional)  
    * "0" to "4" or "all" : Object - see [Level Setting](https://github.com/Greymerk/minecraft-roguelike/wiki/Level-Settings)
