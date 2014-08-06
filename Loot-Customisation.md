#Loot Customization

All loot categories must be a predefined loot category, any number of them you like. see below.
"Loot Category": Object - WeightedLoot

##Loot Categories

* WEAPON: a weapon that spawns in weapon chests (Bows & Swords by default)
* ARMOUR: Armour that spawns in armour chests.
* BLOCK: spawns in the storage room, and in tool chests
* JUNK: The random bits and bobs that spawn in all chests
* ORE: Spawns in ore chests and in tool chests
* TOOL: spawns in tool chests
* POTION: spawns in potion and weapon chests
* FOOD: spawns in starter, food and weapon chests
* ENCHANTBOOK: spawns in middle slot in enchanting chests
* ENCHANTBONUS: spawns 2 in enchanting chests
* SUPPLY: spawns in supply chests
* MUSIC: A record that spawns in the music room.
* SMITHY: The sword in the anvil dungeon.

## WeightedLoot Structures

These are recursive forms

* Object: (A single item)
  * "weight": int - numeric weight for randomization
  * "loot": Object weighted Loot
* Array: (weighted list of loot)
  * WeightedLoot

## Loot definition

* "name": String - Item/Block name
* "meta": int - Item damage/metadata
* "min": int - min stack size
* "max": int - max stack size
* "nbt": Object - NBT compound

## NBT compound

END, BYTE, SHORT, INT, LONG, FLOAT, DOUBLE, BYTEARRAY, STRING, LIST, COMPOUND, INTARRAY

Tags are represented in JSON as: "TagName" : NBT

### NBT

* BYTE: Object
  * "type" : "BYTE"
  * "value" : int
* SHORT: Object
  * "type" : "SHORT"
  * "value" : int
* INT: Object
  * "type" : "INT"
  * "value" : int
* LONG: Object
  * "type" : "LONG"
  * "value" : int
* FLOAT: Object
  * "type" : "FLOAT"
  * "value" : double
* DOUBLE: Object
  * "type" : "DOUBLE"
  * "value" : double
* BYTEARRAY: Object
  * "type" : "BYTEARRAY"
  * "value" : Array
    * int
* STRING: Object
  * "type" : "STRING"
  * "value" : int
* LIST: Object
  * "type" : NBTType
  * Array
    * NBTValues
* INTARRAY: Object
  * "type" : "INTARRAY"
  * Array
    * int




