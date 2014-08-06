To add customization files to config/roguelike_dungeons/settings/

## Structure

* "name" : required field - can be whatever you want, but make it unique or you'll overwrite previous settings files with the same name.
* "inherit" : optional field - a list of previous settings files to apply to the current one. overrides from left to right, meaning that same setting in the right most file will override a setting from the ones on the left.
* "criteria" : optional field - a spawn criteria object. If left blank, this setting will not generate, however it can be inherited from. A blank criteria object will cause this setting to spawn globally, and override built-in themes.
* "[levels](https://github.com/Greymerk/minecraft-roguelike/wiki/Level-Settings)" : optional field - an object containing optional level settings from 0 to 4. You may leave this blank if you just want to define a settings file as a combo using inheritance. I recommend only inheriting in files without a levels field, but that's up to you.

## Organizing files

Files are parsed in alphabetical order. Rename them so that files that inherit are defined after files that define a setting that is inherited from.




