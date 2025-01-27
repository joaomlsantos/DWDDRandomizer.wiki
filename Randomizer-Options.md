
## Starter Packs

Randomize the available starter packs in the beginning of the game. 

Randomization settings available:
- **Random (same digivolution stages):** Keeps the original stage (Rookie/Champion/Ultimate) of the digimon in the starter pack. Champion/Ultimate digimon will be swapped with another Champion/Ultimate, and Coronamon/Lunamon will be swapped with another Rookie digimon.
- **Random (completely):** Fully randomizes the digimon in each starter pack without any constraints.


Additional optional settings:

- **Nerf First Boss:** Enabling this option reduces the total HP of the first boss (virus that attacks the city) by half. This fight usually relies on the lvl 20 Coronamon/Lunamon to be cleared. This option is recommended if randomizing the starter packs, as any other digimon will be set to rookies at lvl 1 (even the digimon that are already rookies).

**NOTE:** If the randomized digimon's APTITUDE stat is lower than the original digimon's LVL, the randomized digimon's LVL is set to the same value as its APTITUDE stat. (Example: if Biyomon replaces Coronamon/Lunamon, then its starting level will be 18 instead of 20 as its starting aptitude is 18)


## Wild Digimon

Randomize the wild digimon encountered in each area of the game.

Randomization settings available:
- **Random (same digivolution stages):** Replaces each wild digimon by another digimon of the same stage. In-Training digimon will be swapped with other in-training digimon, rookies by other rookies, etc.

- **Random (completely):** Replaces each wild digimon by another digimon of any stage. This means that, for example, an In-Training digimon can be replaced by a Mega.


Due to the nature of the wild encounters in the game, the current area randomization implementation swaps each digimon with another digimon, and then generates the stats of the new digimon given the original digimon's level.


### Stat Generation
The stats for the new digimon are generated using the same formula for the level-ups in the game, which depends on the digimon's base stats (stats at lvl 1) and the digimon's Type (Balance/Attacker/Tank/Technical/Speed/HPtype/MPtype). 

Upon levelling up, there is a range of possible values by which each stat can increase, and as such, for the wild digimon encounters, it is possible for each digimon to be stronger or weaker depending on their level-ups.

Thus, there are four possible level-up mode settings:
- **Random:** A random value from the possible level-up values is picked for each stat upon each level-up operation. This is likely to result in an average stat distribution for the digimon, but is less deterministic than **Median**.
- **Lowest:** The **lowest value** from the possible level-up values is always picked for each stat upon each level-up operation. This gives the wild digimon a weaker stat constitution, thus granting an **easier** game experience.
- **Median:** The **median value** from the possible level-up values is always picked for each stat upon each level-up operation. This gives the wild digimon a **median** stat constitution.
- **Highest:** The **highest value** from the possible level-up values is always picked for each stat upon each level-up operation. This gives the wild digimon a stronger stat constitution, thus granting a **harder** game experience.

## Digivolutions

Randomizes the digivolution paths for each digimon.

Randomization settings available:

- **Random:** Randomizes each digimon's digivolutions, creating up to three different digivolutions for each digimon. If a digimon did not have any digivolution conditions, a set of conditions will be generated for it.

Additional optional settings:

- **Similar Species:** Digivolutions will be more likely to follow the digimon's original species. Example: a holy digimon will be more likely to evolve into other holy digimon.

As stated above, each digimon can have up to three digivolutions; depending on the digimon's current stage, their odds of having N digivolutions differ, as shown in the table below:


| | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| In-Training | 0% | 20% | 40% | 40% |
| Rookie | 0% | 25% | 55% | 20% |
| Champion | 25% | 40% | 30% | 5% |
| Ultimate | 30% | 50% | 18% | 2% |
| Mega | 100% | 0% | 0% | 0%

Just to examplify, the table above states that an in-training digimon has a 0% chance of having zero digivolutions, 20% chance of having one digivolution, and 40% chance each of having either two or three digivolutions.

There may occur cases where a rookie digimon has no digivolutions despite the table stating 0%, such as if the randomizer does not have any remaining champion digimon to attribute as digivolutions to the given rookie digimon (as each digimon may only have a single de-evolution).


Regarding the similar species option, if it is activated, the total odds for digimon of the same species to be picked as digivolutions will be 90%, while the total odds for digimon of other species will be 10%. If there are no remaining digimon of the same species to be picked, then the bias will not apply for that remaining selection.

## Digivolution Conditions

Randomizes the digivolution conditions for each digimon.


Randomization settings available:

- **Random:** Randomizes each digimon's digivolution conditions, creating up to three different conditions for each digimon. **Lvl will always be the first condition.**

Additional optional settings:

- **Follow Species EXP:** Digivolutions will be less likely to need EXP from different species than their own. Example: a digivolution from the HOLY species will be less likely to have AQUAN/DARK/etc EXP as a requirement. This can be applied to newly generated digivolutions even if the base conditions are not randomized (if a digimon did not have any digivolution conditions, it will follow this rule).

The amount of created conditions depends on the digimon's current digivolution stage:


| | 1 | 2 | 3 |
| --- | --- | --- | --- | 
| In-Training | 100% | 0% | 0% | 
| Rookie | 30% | 60% | 10% | 
| Champion | 5% | 40% | 55% |
| Ultimate | 1% | 19% | 80% | 
| Mega | 0% | 5% | 95% | 

To exemplify, the above table states that a digivolution from Ultimate to Mega has 5% chance of having 2 digivolution conditions, and 95% chance of having 3 digivolution conditions.

Each condition has a minimum and maximum associated value: for a given digivolution stage, its digivoution condition will be generated between the specified minimum and maximum values:


<table>
  <thead>
    <tr>
      <th style="border-right: 2px solid black;"></th>
      <th colspan="2" style="border-right: 2px solid black;">In-Training</th>
      <th colspan="2" style="border-right: 2px solid black;">Rookie</th>
      <th colspan="2" style="border-right: 2px solid black;">Champion</th>
      <th colspan="2" style="border-right: 2px solid black;">Ultimate</th>
      <th colspan="2" style="border-right: 2px solid black;">Mega</th>
    </tr>
    <tr>
      <th style="border-right: 2px solid black;"></th>
      <th>Min</th>
      <th style="border-right: 2px solid black;">Max</th>
      <th>Min</th>
      <th style="border-right: 2px solid black;">Max</th>
      <th>Min</th>
      <th style="border-right: 2px solid black;">Max</th>
      <th>Min</th>
      <th style="border-right: 2px solid black;">Max</th>
      <th>Min</th>
      <th style="border-right: 2px solid black;">Max</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border-right: 2px solid black;">LEVEL</td>
      <td>1</td>
      <td style="border-right: 2px solid black;">5</td>
      <td>7</td>
      <td style="border-right: 2px solid black;">16</td>
      <td>17</td>
      <td style="border-right: 2px solid black;">30</td>
      <td>32</td>
      <td style="border-right: 2px solid black;">45</td>
      <td>46</td>
      <td style="border-right: 2px solid black;">65</td>
    </tr>
    <tr>
      <td style="border-right: 2px solid black;">DRAGON EXP</td>
      <td>0</td>
      <td style="border-right: 2px solid black;">0</td>
      <td>100</td>
      <td style="border-right: 2px solid black;">500</td>
      <td>300</td>
      <td style="border-right: 2px solid black;">1000</td>
      <td>1500</td>
      <td style="border-right: 2px solid black;">8000</td>
      <td>5000</td>
      <td style="border-right: 2px solid black;">30000</td>
    </tr>
    <tr>
      <td style="border-right: 2px solid black;">BEAST EXP</td>
      <td>0</td>
      <td style="border-right: 2px solid black;">0</td>
      <td>100</td>
      <td style="border-right: 2px solid black;">500</td>
      <td>300</td>
      <td style="border-right: 2px solid black;">1000</td>
      <td>1500</td>
      <td style="border-right: 2px solid black;">8000</td>
      <td>5000</td>
      <td style="border-right: 2px solid black;">30000</td>
    </tr>
    <tr>
      <td style="border-right: 2px solid black;">AQUAN EXP</td>
      <td>0</td>
      <td style="border-right: 2px solid black;">0</td>
      <td>100</td>
      <td style="border-right: 2px solid black;">500</td>
      <td>300</td>
      <td style="border-right: 2px solid black;">1000</td>
      <td>1500</td>
      <td style="border-right: 2px solid black;">8000</td>
      <td>5000</td>
      <td style="border-right: 2px solid black;">30000</td>
    </tr>
    <tr>
      <td style="border-right: 2px solid black;">BIRD EXP</td>
      <td>0</td>
      <td style="border-right: 2px solid black;">0</td>
      <td>100</td>
      <td style="border-right: 2px solid black;">500</td>
      <td>300</td>
      <td style="border-right: 2px solid black;">1000</td>
      <td>1500</td>
      <td style="border-right: 2px solid black;">8000</td>
      <td>5000</td>
      <td style="border-right: 2px solid black;">30000</td>
    </tr>
    <tr>
      <td style="border-right: 2px solid black;">INSECTPLANT EXP</td>
      <td>0</td>
      <td style="border-right: 2px solid black;">0</td>
      <td>100</td>
      <td style="border-right: 2px solid black;">500</td>
      <td>300</td>
      <td style="border-right: 2px solid black;">1000</td>
      <td>1500</td>
      <td style="border-right: 2px solid black;">8000</td>
      <td>5000</td>
      <td style="border-right: 2px solid black;">30000</td>
    </tr>
    <tr>
      <td style="border-right: 2px solid black;">MACHINE EXP</td>
      <td>0</td>
      <td style="border-right: 2px solid black;">0</td>
      <td>100</td>
      <td style="border-right: 2px solid black;">500</td>
      <td>300</td>
      <td style="border-right: 2px solid black;">1000</td>
      <td>1500</td>
      <td style="border-right: 2px solid black;">8000</td>
      <td>5000</td>
      <td style="border-right: 2px solid black;">30000</td>
    </tr>
    <tr>
      <td style="border-right: 2px solid black;">DARK EXP</td>
      <td>0</td>
      <td style="border-right: 2px solid black;">0</td>
      <td>100</td>
      <td style="border-right: 2px solid black;">500</td>
      <td>300</td>
      <td style="border-right: 2px solid black;">1000</td>
      <td>1500</td>
      <td style="border-right: 2px solid black;">8000</td>
      <td>5000</td>
      <td style="border-right: 2px solid black;">30000</td>
    </tr>
    <tr>
      <td style="border-right: 2px solid black;">HOLY EXP</td>
      <td>0</td>
      <td style="border-right: 2px solid black;">0</td>
      <td>100</td>
      <td style="border-right: 2px solid black;">500</td>
      <td>300</td>
      <td style="border-right: 2px solid black;">1000</td>
      <td>1500</td>
      <td style="border-right: 2px solid black;">8000</td>
      <td>5000</td>
      <td style="border-right: 2px solid black;">30000</td>
    </tr>
    <tr>
      <td style="border-right: 2px solid black;">SPECIES EXP</td>
      <td>0</td>
      <td style="border-right: 2px solid black;">0</td>
      <td>300</td>
      <td style="border-right: 2px solid black;">1500</td>
      <td>1000</td>
      <td style="border-right: 2px solid black;">3000</td>
      <td>4500</td>
      <td style="border-right: 2px solid black;">20000</td>
      <td>15000</td>
      <td style="border-right: 2px solid black;">90000</td>
    </tr>
    <tr>
      <td style="border-right: 2px solid black;">ATK STAT</td>
      <td>0</td>
      <td style="border-right: 2px solid black;">0</td>
      <td>50</td>
      <td style="border-right: 2px solid black;">90</td>
      <td>90</td>
      <td style="border-right: 2px solid black;">150</td>
      <td>130</td>
      <td style="border-right: 2px solid black;">225</td>
      <td>200</td>
      <td style="border-right: 2px solid black;">400</td>
    </tr>
    <tr>
      <td style="border-right: 2px solid black;">DEF STAT</td>
      <td>0</td>
      <td style="border-right: 2px solid black;">0</td>
      <td>50</td>
      <td style="border-right: 2px solid black;">90</td>
      <td>90</td>
      <td style="border-right: 2px solid black;">150</td>
      <td>130</td>
      <td style="border-right: 2px solid black;">225</td>
      <td>200</td>
      <td style="border-right: 2px solid black;">400</td>
    </tr>
    <tr>
      <td style="border-right: 2px solid black;">SPEED STAT</td>
      <td>0</td>
      <td style="border-right: 2px solid black;">0</td>
      <td>50</td>
      <td style="border-right: 2px solid black;">90</td>
      <td>90</td>
      <td style="border-right: 2px solid black;">150</td>
      <td>130</td>
      <td style="border-right: 2px solid black;">225</td>
      <td>200</td>
      <td style="border-right: 2px solid black;">400</td>
    </tr>
    <tr>
      <td style="border-right: 2px solid black;">SPIRIT STAT</td>
      <td>0</td>
      <td style="border-right: 2px solid black;">0</td>
      <td>50</td>
      <td style="border-right: 2px solid black;">90</td>
      <td>90</td>
      <td style="border-right: 2px solid black;">150</td>
      <td>130</td>
      <td style="border-right: 2px solid black;">225</td>
      <td>200</td>
      <td style="border-right: 2px solid black;">400</td>
    </tr>
    <tr>
      <td style="border-right: 2px solid black;">APTITUDE STAT</td>
      <td>0</td>
      <td style="border-right: 2px solid black;">0</td>
      <td>15</td>
      <td style="border-right: 2px solid black;">25</td>
      <td>25</td>
      <td style="border-right: 2px solid black;">40</td>
      <td>40</td>
      <td style="border-right: 2px solid black;">50</td>
      <td>50</td>
      <td style="border-right: 2px solid black;">65</td>
    </tr>
    <tr>
      <td style="border-right: 2px solid black;">FRIENDSHIP % STAT</td>
      <td>0</td>
      <td style="border-right: 2px solid black;">0</td>
      <td>50</td>
      <td style="border-right: 2px solid black;">70</td>
      <td>60</td>
      <td style="border-right: 2px solid black;">70</td>
      <td>70</td>
      <td style="border-right: 2px solid black;">80</td>
      <td>90</td>
      <td style="border-right: 2px solid black;">100</td>
    </tr>
    <tr>
      <td style="border-right: 2px solid black;">DIGIMON ID IN PARTY</td>
      <td>0</td>
      <td style="border-right: 2px solid black;">0</td>
      <td>0</td>
      <td style="border-right: 2px solid black;">0</td>
      <td>0</td>
      <td style="border-right: 2px solid black;">0</td>
      <td>0</td>
      <td style="border-right: 2px solid black;">0</td>
      <td>0</td>
      <td style="border-right: 2px solid black;">0</td>
    </tr>
    <tr>
      <td style="border-right: 2px solid black;">BEFRIENDED DIGIMON ID</td>
      <td>0</td>
      <td style="border-right: 2px solid black;">0</td>
      <td>0</td>
      <td style="border-right: 2px solid black;">0</td>
      <td>0</td>
      <td style="border-right: 2px solid black;">0</td>
      <td>0</td>
      <td style="border-right: 2px solid black;">0</td>
      <td>0</td>
      <td style="border-right: 2px solid black;">0</td>
    </tr>
  </tbody>
</table>

If a condition has 0 as its minimum and maximum values, then that condition cannot be generated for the given digivolution stage (thus, in-training digimon can only have LVL as a digivolution (or in this case, de-evolution) condition).


If the digivolutions are randomized but not the digivolution conditions, the digimon that did not have digivolution lines before the randomization will have their digivolution conditions generated by the above criteria.


## Near-Future Randomization Features

The following randomization features are in a relatively explored stage of research and will likely be in line to be developed soon:

Digimon base info
- Randomize species (holy/dark/etc)
- Randomize base stats 
- Randomize elemental resistances
- Randomize learned traits
- Randomize type
- Randomize learned moves


Digivolutions
- Randomize DNA digivolutions

Quests
- Randomize quest rewards
- Randomize password rewards

Items
- Randomize overworld items (chests)
- Randomize consumable effects
- Randomize equipment effects

Moves
- Randomize move effects