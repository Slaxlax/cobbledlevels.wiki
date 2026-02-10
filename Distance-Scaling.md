1. [What is Distance Scaling?](https://github.com/Slaxlax/cobbledlevels/wiki/Distance-Scaling#what-is-biome-scaling)
2. [Available options](https://github.com/Slaxlax/cobbledlevels/wiki/Distance-Scaling#available-options)

# What is Distance Scaling?

Distance Scaling increases the levels of wild Pokémon the further they spawn away from the spawn area.

# Available options

`"Enabled": true/false`

Enables/Disables distance scaling.

`"LevelNearSpawn": 1`

**LevelNearSpawn** sets the level wild Pokémon should have around the spawn area.

`"IncreasePerDistance": 0.02`

**IncreasePerDistance** sets the _percentage_ at which the level should increase per _DistancePerIncrease_.

Example: A value of 0.02 would increase the level by 2% every _DistancePerIncrease_ blocks.

`"LevelPerDistance": 0.2`

**LevelPerDistance** sets the _levels_ or part of a level that should be added after every _DistancePerIncrease_.

Example: A value of 0.2 would cause the level to increase by one after 5 * _DistancePerIncrease_.

`"DistancePerIncrease": 100`

**DistancePerIncrease* is the amounts of blocks after which _IncreasePerDistance_ and _LevelsPerDistance_ apply.

`"Influence": 0.6`

The **Influence** defines how much the level should be influenced by the distance. A value of 1.0 completly overrides party scaling.

