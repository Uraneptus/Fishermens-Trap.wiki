# When and where does the Trap catch anything?
- Only in Biomes of the `forge:is_water` tag
- Only if Block is surrounded by Water
- Only if Block is Waterlogged

# What does the Trap catch?
This depends on what is put inside the bait slot. What items can be put inside this slot and which baits can catch certain loot can be modified using datapacks. This is explained later.

For this mod the baits with their loot are as follows:
- **Bread** -> Any Fish [Cod (weight: 60); Salmon (weight: 25); Tropical Fish (weight: 2); Pufferfish (weight: 13)]
- **Beetroot** -> Only Cod
- **Sweet Berries** -> Only Salmon
- **Melon Slice** -> Only Tropical Fish
- **Golden Carrot** -> Only Pufferfish
- **Nothing in Bait slot** -> anything from the `minecraft:gameplay/fishing/junk` loot table

# How much does the Trap catch?
An in-game day in minecraft takes 24,000 ticks.
The Fishtrap has a counter that selects an item to catch every 4800 - 8000 ticks.
If the fishtrap is placed at the beginning of a new minecraft day, the Trap will catch between 3 - 5 items per day.
This can be changed by using the config file provided by this mod.

**Note:** If a bait that can catch several items is put in the bait slot, but is restricted to only catch one of the possible items (by a nearly full inventory for example) then less items are catched per day.