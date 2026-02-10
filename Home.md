1. [What is Cobbled Levels?](https://github.com/Slaxlax/cobbledlevels/wiki#what-is-cobbled-levels)
2. [Which scaling methods does Cobbled Levels provide?](https://github.com/Slaxlax/cobbledlevels/wiki#which-scaling-methods-does-cobbled-levels-provide)
3. [How do these scaling methods interact?](https://github.com/Slaxlax/cobbledlevels/wiki#how-do-these-scaling-methods-interact)

# What is Cobbled Levels?

Cobbled Levels is a [Cobblemon](https://cobblemon.com/en) sidemod that adds configurable **level scaling and progression control** to wild Pokémon spawns, designed especially to improve exploration and progress on multiplayer servers and in singleplayer worlds!

The mod dynamically adjusts Pokémon levels based on nearby players' party strength, helping keep encounters challenging or making them easier. Server owners can fine-tune how scaling behaves through multiple options, including scaling strengths, variances, biases, and restrictions.

# Which scaling methods does Cobbled Levels provide?

As of version 2.0.0, Cobbled Levels provides the following scaling methods:
* [Dimension Scaling](https://github.com/Slaxlax/cobbledlevels/wiki/Dimension-Scaling)
* [Biome Scaling](https://github.com/Slaxlax/cobbledlevels/wiki/Biome-Scaling)
* [Structure Scaling](https://github.com/Slaxlax/cobbledlevels/wiki/Structure-Scaling)
* [Party Scaling](https://github.com/Slaxlax/cobbledlevels/wiki/Party-Scaling)
* [Distance Scaling](https://github.com/Slaxlax/cobbledlevels/wiki/Distance-Scaling)
* [Difficulty Scaling](https://github.com/Slaxlax/cobbledlevels/wiki/Difficulty-Scaling)
* [Depth Scaling](https://github.com/Slaxlax/cobbledlevels/wiki/Depth-Scaling)
* [Species Scaling](https://github.com/Slaxlax/cobbledlevels/wiki/Species-Scaling)

Those scaling methods can be further customized with the [General Options](https://github.com/Slaxlax/cobbledlevels/wiki/General-options).

# How do these scaling methods interact?

The different scaling methods each influence the final level. With every option enabled, the following applies:
1. **Party Scaling**: The level is set based on the player's party.
2. **Distance Scaling**: The level is then being increased based on the distance from the spawn.
3. **Difficulty Scaling**: Afterwards, the level is being increased based on the local difficulty.
4. **Depth Scaling**: It may then be increased based on the depth.
5. **Dimension Clamp**: If there are any dimension clamps applicable, the level will be scaled to be inside the specified range.
6. **Biome Clamp**: If there are any biome clamps applicable, the level will be scaled to be inside the specified range.
7. **Structure Clamp**: If the Pokémon spawned near a structure with a specified level range, the level will be scaled to match it.
8. **Evolution Stages**: It will be ensured that the level doesn't drop below the level required for the evolution of the Pokémon.
9. **Species Clamp**: If a level range for a the Pokémon's species has been set, the mod ensures that the Pokémon's level will be inside this range.


