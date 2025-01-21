
### Randomize Starters

Randomize the available starter packs in the beginning of the game. 

There are currently two randomization settings available:
- **RAND_SAME_STAGE:** Keeps the original stage (Rookie/Champion/Ultimate) of the digimon in the starter pack. Champion/Ultimate digimon will be swapped with another Champion/Ultimate, and Coronamon/Lunamon will be swapped with another Rookie digimon.
- **RAND_FULL:** Fully randomizes the digimon in each starter pack without any constraints.

**NOTE:** If the randomized digimon's APTITUDE stat is lower than the original digimon's LVL, the randomized digimon's LVL is set to the same value as its APTITUDE stat.


### Randomize Area Encounters

Randomize the wild digimon encountered in each area of the game.

Due to the nature of the wild encounters in the game, the current area randomization implementation swaps each digimon with another digimon of the same digivolution stage, and then generates the stats of the new digimon given the original digimon's level.

The stats for the new digimon are generated using the same formula for the level-ups in the game, which depends on the digimon's base stats (stats at lvl 1) and the digimon's Type (Balance/Attacker/Tank/Technical/Speed/HPtype/MPtype). 

Upon levelling up, there is a range of possible values by which each stat can increase, and as such, for the wild digimon encounters, it is possible for each digimon to be stronger or weaker depending on their level-ups.

Thus, there are four possible level-up mode settings:
- **RANDOM:** A random value from the possible level-up values is picked for each stat upon each level-up operation. This is likely to result in an average stat distribution for the digimon, but is less deterministic than **FIXED_AVG**.
- **FIXED_MIN:** The **lowest value** from the possible level-up values is always picked for each stat upon each level-up operation. This results in **weaker** digimon encounters.
- **FIXED_AVG:** The **median value** from the possible level-up values is always picked for each stat upon each level-up operation. This results in **average** digimon encounters.
- **FIXED_MAX:** The **highest value** from the possible level-up values is always picked for each stat upon each level-up operation. This results in **stronger** digimon encounters.
