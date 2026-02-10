1. [What is Party Scaling?](https://github.com/Slaxlax/cobbledlevels/wiki/Party-Scaling#what-is-biome-scaling)
2. [Available options](https://github.com/Slaxlax/cobbledlevels/wiki/Party-Scaling#available-options)

# What is Party Scaling?

Party Scaling adjusts the level of wild Pokémon to be around the median level of the closest player's party.

# Available options

`"Enabled": true/false`

Enables/Disables party scaling.

`"MinVariance": 7`

**MinVariance** defines the minimum range around the party's median level in which wild Pokémon should spawn. 

Example: If the player's party has a median level of 40 and the **MinVariance** is set to 7, wild Pokémon can spawn with levels between 33 and 47.

Please note that the variance can be higher if the level difference between the weakest and strongest Pokémon of a player exceeds the **MinVariance**.

`"Bias": "NORMAL"/"ONLY_LOWER"/"ONLY_HIGHER"`

**"NORMAL"**: Wild Pokémon will spawn with a level between (median level - variance) and (median level + variance).

**"ONLY_LOWER**: Wild Pokémon will spawn with a level between (median level - variance) and the median level.

**"ONLY_HIGHER**: Wild Pokémon will spawn with a level between the median level and (median level + variance)
