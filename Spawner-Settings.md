#Spawner Settings

The level settings are defined for each level in a dungeon. The idea behind these settings is to replace a vanilla spawner type with some other mob. For example, replace vanilla zombies with "Thaumcraft.BrainyZombie".

# Structure

* Object
  * SpawnerType : Object
    * Array : Spawnable (Object)

# SpawnerType

SpawnerType refers to a set of enum constants defined in Roguelike Dungeons. The available options are as follows:

* CREEPER
* CAVESPIDER
* SPIDER
* SKELETON
* ZOMBIE
* SILVERFISH
* ENDERMAN
* WITCH
* WITHERBOSS
* BAT
* LAVASLIME
* BLAZE
* SLIME
* PRIMEDTNT
* PIGZOMBIE

# Spawnable (Object)

A Spawnable is includes all the information needed to set up a spawner.

## Strucure

* Object
  * "name" : String (required) (MobIDString)
  * "equip" : boolean (optional) (false if you want this spawner to not equip mobs with roguelike gear. true by default)
  * "meta" : Object (optional) (NBTCompound - custom mob nbt data) 

# MobIDStrings

The simplest way to test what's a valid MobIdString is to go into the game and type `/summon <mobid> ~0 ~1 ~0` where <mobid> is the ID you want to test.

A list of vanilla MobIDStrings can be found [here](http://minecraft.gamepedia.com/Data_values#Entity_IDs)