### Introduction:


Originally, the Additional Drop System was intended as an internal mechanism for handling item drops from other mods. However, knowing that many people would like to change or eliminate drops if, for example, a mod's drop rate is too op, I decided to expand the system and allow players to set their own rules. This method is simpler than painstakingly digging into jar files for each mod individually.

The Additional Drop System supports both blocks and mobs and is divided into two parts. You can define drops: 
1) where any defined item can potentially drop, and 
2) where one of the defined items can potentially drop.

***
### Basic information:

The system works in both single-player and server modes (drops are defined only in the server config).

After launching the mod for the first time, a grasses folder will be created in the config folder, containing the additional_drops_<mod_version>.toml file. It is divided into sections:

**[all] i [one_of]** => for blocks

and you can add sections

**[all_mob] i [one_of_mob]** =>  for mobs

**Important**: You must add mob sections under block sections. [all_mob] under [all], [one_of_mob] under [one_of]

Here you can look at example file with each of the 4 section possibilities: [Additional Drop File Example](https://github.com/DanteTooMayCry/Grasses/blob/forge-1.20.1/additional_drops_pattern.toml)

Each rule in a given section is defined according to the pattern:

	[prefix."modName:blockName_HASH"]**
		**chances = "some_chances"**
		**clearOriginalDropsMode = "CLEARMODE"**
		**conditions = ["addAdditionalDropMode=DROPMODE", "key=value"]**
		**items = ["modName:itemName"]

If a mod update adds new rules to the file, and the player has established their own rules, the file with those rules will be renamed to additional_drops_old_version_<mod_version>.toml, and a new file, additional_drops_<mod_version>.toml, will appear in the folder. After joining the world, the game will display a message informing about the update and the need to copy its rules to the new file.

The Additonal Drop System supports all standard loot table drops and all standardly breaking blocks.

**NOTE** - Alternative block break methods, such as using the Auto Pruner, which destroys the entire 
tree crown at once, may and likely will not work without additional logic written in the mod, or may work in an incomplete, non-standard manner. Each non-standard breaking logic is unique.

***
### INSTRUCTIONS (see below for detailed information on each point)

Based on the pattern given above:

1) **"prefix"** => Decide whether all defined items should be dropped or just one - use the prefix "all" or "one_of". [Details](#ad1)
2) **"modName"** => add the mod/game ID (e.g. grasses: / biomesoplenty: / minecraft:) from which the block will come. [Details](#ad2)
3) **"blockName"** => add the name of the block being breaking, e.g. stone, oak_log. [Details](#ad3)
4) **"HASH"** => add your hash (6 lowercase letters and/or numbers). [Details](#ad4)
5) **"some_chances"** => set the drop chance, e.g. "full_chances", [1,1,1,1]. [Details](#ad5)
6) **"CLEARMODE"** => Decide whether the original drop should be cleared or not. And at what point - when destroying the block or when mining. [Details](#ad6)
7) **"DROPMODE"** -> Decide whether an additional drop should be added or not. And at what point - when destroying a block or when mining. [Details](#ad6)
8) **"key"** => If you want to use conditions, define the condition key (e.g. "type", "isBaby"). [Details](#ad8)
9) **"value"** => If you want to use conditions, define the value of the condition (e.g. "bottom", "true"). [Details](#ad8)
10) **"modName"** => add the mod/game ID (e.g. grasses: / biomesoplenty: / minecraft:) from which the item will come from. [Details](#ad10)
11) **"itemName"** => add the name of the item that will drop, e.g. "diamond", "cake". [Details](#ad11)

**Additional info**. The clearOriginalDropsMode line can be omitted if clearing of original drops does not occur.

***
### Details:

<a name="ad1">Re 1)</a> **[all."modName:blockName_HASH"]** or **[one_of."modName:blockName_HASH"]**

<a name="ad2">Re 2)</a> **[prefix."minecraft:blockName_HASH"]** or **[prefix."grasses:blockName_HASH"]**

<a name="ad3">Re 3)</a> **[prefix."modName:stone_HASH"]** or **[prefix."modName:oak_log_HASH"]**

<a name="ad4">Re 4)</a> Sometimes different rules can apply to the same block, so for the system to read them, they must be distinct. This is achieved through a hash, which must consist of 6 characters (lowercase letters and numbers). Make sure that if you set a second or more rules for the same block, the hash is different each time. For example, it could even be aaaaaa or 000000, if it's unique for a given block (it can be repeated across blocks).

**[prefix."modName:blockName_000000"]** or **[prefix."modName:blockName_aaaaaa"]** lub **[prefix."modName:blockName_gh5sd8"]**


MAKE SURE it is 6 characters and only lowercase letters and numbers!

<a name="ad5">Re 5)</a> Can be defined in two ways: as a name or with values.

a) "Predefined names" correlate with the standard leaves drop. Possible options include:

**"normal_leaves_sapling_chances"**, what corresponds to: **[0.05, 0.0625, 0.083333336, 0.1]**
**"half_leaves_sapling_chances"**, what corresponds to: **[0.05/2, 0.0625/2, 0.083333336/2, 0.1/2]**
**"a_third_leaves_sapling_chances"**, what corresponds to: **[0.05/3, 0.0625/3, 0.083333336/3, 0.1/3]**
**"full_chances"**, what corresponds to: **[1, 1, 1, 1]**;


The next numerical values ​​in brackets correspond to the drop:
- without a tool with the Fortune/Looting enchant
- with the Fortune/Looting enchant at level 1
- with the Fortune/Looting enchant at level 2
- with the Fortune/Looting enchantment level 3

b) "Values" ​​are defined directly according to this numerical scheme, i.e., **[1, 1, 1, 1]**. Each value operates in the range 0-1 (e.g., 0.01 = 1% chance, 0.5 = 50% chance, and 1 = 100% chance).

So:

**chances = "normal_leaves_sapling_chances"** or **chances = [0.5, 0.7, 0.85, 1]**

<a name="ad6">Re 6/7) Possible modes are:

* **DESTROY** - when a block is destroyed (e.g., for a stone block, when cobblestone drops)
* **MINE** - when a block is mined (e.g., for a stone block, when that particular stone drops)
* **BOTH** - for both of the above cases
* **NONE** - when drop or clear is not intended

**clearOriginalDropsMode = "DESTROY"** or **clearOriginalDropsMode = "MINE"**
**conditions = ["addAdditionalDropMode=DESTROY", "key=value"]** or **conditions = ["addAdditionalDropMode=MINE", "key=value"]**

<a name="ad8">Re 8/9) Each drop and clear can be based on conditions that the block or mob has. Multiple conditions can be defined by separating them with a comma. Example conditions:

a) Slabs have Bottom, Top, and Double variants => **"type:bottom"** => drop/clear will only work if the block is the bottom slab.
b) A zombie can be a baby => **"isBaby=true"** => drop/clear will only work if the mob is a baby.
c) Mobs can have names => **"customName=Boss"** => drop/clear will only work if the mob is named Boss.
d) Dyed Grass blocks have the FERTILE state => **"fertile=true"** => drop/clear will only work if the block has a fertile state of true.

**conditions = ["addAdditionalDropMode=DROPMODE", "type:bottom"]** or
**conditions = ["addAdditionalDropMode=DROPMODE", "isBaby=true"]** or
**conditions = ["addAdditionalDropMode=DROPMODE", "type:bottom", "fertile=true"]** or
**conditions = ["addAdditionalDropMode=DROPMODE", "isBaby=true", "inWater = false"]**

<a name="ad10">Re 10) **items = ["minecraft:itemName"]** or **items = ["grasses:itemName"]**

<a name="ad11">Re 11) **items = ["modName:stone"]** or **items = ["modName:cake"]** or **items = ["modName:stone_axe"]**

Or you can define multiple items at once:

**["minecraft:stone", "minecraft:cake", "grasess:dirt_slab", "othermod:star"]** => if there was a prefix "all" then any item could drop, and if "one_of" then one of them