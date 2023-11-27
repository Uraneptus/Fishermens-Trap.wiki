If you want to make this mod work with other items, even items from other mods, you can easily do that by creating a custom datapack.

# Step 1: The Bait
First you have to determine which items count as a bait. This is done by adding those items to the `fish_baits` tag. This tag file must be located in `data/fishermens_trap/tags/items/`!

# Step 2: The Loot table
In order to associate the bait with the items it should catch, you have to add a loot table. Inside the loot table you can add all items that are possible to be caught with a weight that determines common it is for the item to be caught. 
Note that it is untested whether or not conditions and functions in the loot table work with the fishing system. 
It is important that this loot table has the same name as the bait item. So if your bait should be a Diamond your loot table would be called `diamond.json`.
This file is located in `data/fishermens_trap/loot_tables/gameplay/fishtrap_fishing[bait_namespace]/`. Here it's important that `[bait_namespace]` is the mod id of the mod your bait item belongs to. If it is a vanilla bait, the mod id is simply `minecraft`.

# Step 3: Jei integration
Fishermens Trap has built in jei integration. If you want your items to be shown in jei as well then you have to add your output items to another tag.
This tag should be located here: `data/fishermens_trap/tags/items/jei_display_results/[bait_namespace]/bait_name.json`. 
For `[bait_namespace]` and for the json files apply the same rules as for the loot table. Inside this tag you have to add all items that could be results for the corresponding bait. 

# Example Pack
Here you can find an example datapack that you can use as reference. It also includes an example for how mod compat should work. For any further questions please join our [discord](https://discord.gg/3EjQQWKaTF).  


[Download Example Pack](https://github.com/Uraneptus/Fishermens-Trap/files/13479570/fishermens_trap_example_pack.zip)
