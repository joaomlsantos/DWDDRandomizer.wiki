Offsets:
[326CC00 - 327C800] for Digimon World Dusk
[326CA00 - 327C600] for Digimon World Dawn


- Most entries for the digivolution are divided in pages of 8 entries
- Each page is composed by:
  - Page header (usually 32 bytes, where each 4-byte value indicates how many bytes to skip to retrieve the desired entry)
  - 8 Digimon digivolution entries (112 bytes each):
    - First 16 bytes of each entry correspond to 4 digimon ids w/ 4 bytes each
      - Pre-digivolution + up to three digivolutions
    - For each of the digimon ids a set of 3 conditions is defined, where each condition has 8 bytes each
      - Condition has the condition id (4 bytes) and condition value (4 bytes)