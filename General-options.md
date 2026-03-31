2. [Available options](https://github.com/Slaxlax/cobbledlevels/wiki/General-Options#available-options)

# Available options

`"RespectEvolutionStages": true/false`

**RespectEvolutionStages* can be enabled to prevent evolved Pokémon from being scaled to levels below the level required for their respective evolution.

Example: Charizard will never spawn below level 36. 

`"OnlyScaleUpwards": true/false`

Enabling **OnlyScaleUpwards** will cause Cobbled Levels to only increase levels but never decrease them.

`"PreferLatestMoves": true/false`

Enabling **PreferLatestMoves** causes wild Pokémon to always spawn with their highest level moves active. Disabling it will choose the moves at random.

`"StartScalingOnLvl": 0`

Any Pokémon that spawns with a level below **StartScalingOnLvl** will not be subject to any scaling method.

`"StopScalingOnLvl": 100`

Any Pokémon that spawns with a level above **StopScalingOnLvl** will not be subject to any scaling method.

`"ExclusionInterval": 0`

Any number (x) above 0 set in **ExclusionInterval** will cause every x-th Pokémon to not be subject to any scaling method and instead spawn at their original level.

`"DimensionBlacklist": []`

A list of dimensions in which Cobbled Levels should be disabled.

**Format**: "namespace:dimension", e.g. "minecraft:overworld"

`"ExcludedPokemon": []`

Any species in **ExcludedPokemon** will not be subject to any scaling method.

**Format**: "namespace:species", e.g. "cobblemon:articuno"