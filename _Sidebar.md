
### [Increased text speed](https://github.com/joaomlsantos/DWDDRandomizer/wiki/Change-Text-Speed)
In the base games the text is displayed character-by-character, and the player needs to hold A to speed up the dialogue boxes. 

This patch removes the need of holding A for the text to speed up.

### [Player movement speed modifier](https://github.com/joaomlsantos/DWDDRandomizer/wiki/Change-Player-Movement-Speed)
Modifies the player's movement speed in the overworld. 

The default multiplier in the script is set to increase the movement speed by 1.5x of the speed in the base game.

### Encounter rate modifier
Changes the encounter rate of wild digimon in all given areas. This reflects itself in-game by increasing/reducing the amount of steps the player has to take in a given area until a wild digimon encounter is initiated.

Setting this multiplier to a number above 1 makes encounters **more frequent**, while reducing it makes encounters **less frequent**.

The default multiplier in the script is set to reduce the step frequency in all areas by 0.5x (thus, encounters will take double the usual amount of steps to be initiated).


### Increase stat caps

In the base game, the maximum possible value of the HP/MP stats of a given digimon is 9999, while the maximum possible value of the ATK/DEF/SPIRIT/SPEED stats is 999.

This patch changes that cap to 65535 for all stats (which corresponds to the maximum value held by two bytes).
