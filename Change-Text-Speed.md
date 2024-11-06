
## TL;DR

Change a hex line from `10 00 10 E3` to `03 00 10 E3` to achieve text speedup (aka no need to press A or B to advance the text). 

## ROM Addresses

Address for Digimon World Dawn: `00040314`

Address for Digimon World Dusk: `00040328`

## Explanation

To accomplish the text speed quality-of-life patch, we modify one of the functions in the ROM which, upon entering a dialogue, checks for a key press at every frame.

The original line was `10 00 10 E3`, which corresponds to the asm operation `TST R0, #0x10` (which in turn corresponds to a bitwise `AND` comparison). If the result of this operation is 1, the text is skipped (indicating an A or B key press); otherwise, the text is not skipped.

In this specific line, depending on the user's key press, the value of R0 can be `03` (no keypress), `13` (A pressed) or `1B` (B pressed).


In binary:
 
| Key Press | Hex | Binary |
| --- | --- | --- |
| None | 03 | 00011 |
| A | 13 | 10011 |
| B | 1B | 11011 |

As `0x10` corresponds to `10000` in binary, the bitwise AND between `0x10` and the value stored in R0 will only be 1 if there is an A or B key press:

`10000 & 00011 = 0`

`10000 & 10011 = 1`

`10000 & 11011 = 1`

By changing the above instruction to `03 00 10 E3`, the value in R0 will be compared to `0x03` instead, and the result of the comparison will always be 1 regardless if the value of R0 is `03`, `13` or `1B`, ensuring that the text is skipped:

`00011 & 00011 = 1`

`00011 & 10011 = 1`

`00011 & 11011 = 1`

