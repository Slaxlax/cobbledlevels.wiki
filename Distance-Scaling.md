1. [What is Distance Scaling?](https://github.com/Slaxlax/cobbledlevels/wiki/Distance-Scaling#what-is-biome-scaling)
2. [Available options](https://github.com/Slaxlax/cobbledlevels/wiki/Distance-Scaling#available-options)
3. [Scaling types](https://github.com/Slaxlax/cobbledlevels/wiki/Distance-Scaling#scaling-types)

# What is Distance Scaling?

Distance Scaling increases the levels of wild Pokémon the further they spawn away from the spawn area.

# Available options

`"Enabled": true/false`

Enables/Disables distance scaling.

`"LevelNearSpawn": 1`

**LevelNearSpawn** sets the level wild Pokémon should have around the spawn area.

`"MaxLevel": 100`

**MaxLevel** sets the maximum level that wild Pokémon can gain through distance scaling.

`"ScalingArea": -1`

The **ScalingArea** is a distance in blocks around the spawn in which wild Pokémon can be affected by distance scaling. Outside of this radius, distance scaling will only have an effect if _LockLevelAtMax_ is enabled. Set to -1 to apply distance scaling globally.

`"LockLevelAtMax": true/false`

**LockLevelAtMax** toggles whether distance scaling still has an effect outside the _ScalingArea_.

**Example**: Enabling LockLevelAtMax will cause wild Pokémon outside the _ScalingArea_ to spawn with at least a level equal to the highest possible one inside the _ScalingArea_.

`"Influence": 0.6`

The **Influence** defines how much the level should be influenced by the distance. A value of 1.0 completly overrides party scaling.

**Range**: 0.0 - 1.0

`"ScalingType": LINEAR_SCALING/POWER_SCALING/LOG_SCALING`

Selects which of the **Scaling Types* below should be used.

# Scaling types

<img width="872" height="547" alt="image" src="https://github.com/user-attachments/assets/8040e8ff-92fe-4e8b-9f35-aa67427017ef" />

## Linear scaling

`"PercentagePerDistance": 0.02`

**PercentagePerDistance** sets the _percentage_ at which the level should increase per _DistancePerIncrease_.

**Example**: A value of 0.02 would increase the level by 2% every _DistancePerIncrease_ blocks.

**Range**: 0.0 - 1.0

`"LevelPerDistance": 0.5`

**LevelPerDistance** sets the _levels_ or part of a level that should be added after every _DistancePerIncrease_.

**Example**: A value of 0.5 would cause the level to increase by one after 2 * _DistancePerIncrease_.

**Range**: 0.0 - 1.0

`"DistancePerIncrease": 100`

**DistancePerIncrease** is the amounts of blocks after which _IncreasePerDistance_ and _LevelsPerDistance_ apply.

## Power Scaling

`"DistanceForMaxLevel": 20000`

**DistanceForMaxLevel** is the amount of blocks after which the _MaxLevel_ (see above) should be reached if the _Influence_ was 1.0. If the _Influence_ is lower than 1.0, Pokémon can only spawn at _MaxLevel_ through other scaling methods.

`"Exponent": 2.0`

The **Exponent** defines how steep the scaling curve should be. A value between 0.0 and 1.0 will cause the levels to increase faster near the spawn and slower in the distance. A value above 1.0 will cause the levels to increase slower near the spawn and faster in the distance.

<img width="936" height="556" alt="image" src="https://github.com/user-attachments/assets/188d4e0b-47b3-4270-9bb2-a23e4d012ec0" />

## Logarithmic Scaling

`"BaseDistance": 1024`

**BaseDistance** controls how quickly levels increase with distance in logarithmic scaling. The lower the value, the faster the levels will increase near the spawn.
