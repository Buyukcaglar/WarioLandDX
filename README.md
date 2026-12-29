# Wario Land DX

Wario Land DX brings Game Boy Color graphics to *Wario Land: Super Mario Land 3*. All 40 courses and seven regions have been colorized, from the opening chase on the water to the six endings. The tide at Rice Beach and the lake in Parsley Woods change with the story. The color work follows the original Game Boy sprite outlines and animation timing.

[Download the v1.5 patch and readme](https://github.com/Buyukcaglar/WarioLandDX/releases/download/v1.5/WarioLandDX-v1.5.zip)

## Changes in v1.5

- Hearts and Garlic, Bull, Jet and Dragon Pots now show their own colors as they pop out of item boxes. Course 1 keeps its original colors.
- Wario's yellow shirt and skin tones now show on the Kitchen Island map and all seven area maps.
- Corrected the colors of Wario's arms and gloves on File Select, when he stands or crouches, and in rooms with treasure chests.
- Fixed glove colors in the Stove Canyon and Genie boss rooms. The Genie's outline keeps its v1.4 timing in Course 40.

## Changes in v1.4

- Wario's nose now matches its gameplay pink throughout the treasure room, with all four hats and in both directions.
- Removed stray purple shading from his arms and gloves when he crouches to throw treasure, counts coins, shrugs, folds his arms or blinks.

## Changes in v1.3

- Restored the blinking cursor in the status bar editor. Pause during a course and press Select 16 times. Hold B and press Left or Right to move, or Up or Down to change a digit.
- Wario's nose now stays pink in all five forms, including when he turns, climbs or swims. His cheeks and the highlights on his nose keep their original colors.
- Wario also has a pink nose in the opening chase, on both the portrait and moving figure at file select, and on the island and regional maps.
- Removed stray purple pixels under Wario's chin during the opening jump, the boat landing and the three front-facing poses.

Syrup Castle keeps the original DX map and its brief flash. The darker sky, lightning bolts and thunder are exclusive to Wario Land RE.

## Screenshots

Captured from v1.3 at 160 × 144 pixels.

![Title screen with DX on the lower-right corner of the sign](screenshots/01-title.png) ![Rice Beach](screenshots/02-rice-beach.png) ![Mt. Teapot](screenshots/03-mt-teapot.png)

![Sherbet Land](screenshots/04-sherbet-land.png) ![Stove Canyon](screenshots/05-stove-canyon.png) ![Parsley Woods](screenshots/06-parsley-woods.png)

![Wario above the save files](screenshots/07-file-select.png) ![Wario on the Rice Beach map](screenshots/08-rice-beach-map.png) ![The blue sky over Syrup Castle in DX](screenshots/09-syrup-castle.png)

## Installation

1. For a fresh install or an upgrade, extract the release ZIP and make a copy of your own 524,288-byte World-region Game Boy cartridge dump. Its CRC32 should be `40BE3889`.
2. Apply `Wario Land DX.ips` to the copy with an IPS patcher and save the result as `Wario Land DX.gbc`.
3. Back up your save before importing it. Run the patched game in Game Boy Color mode. Tested in Gambatte and mGBA.

| File | SHA-256 |
| --- | --- |
| Original Game Boy cartridge dump | `ac1682f17abcf590311a233289ee325214c2d71ab3a5aa175004002d85075e56` |
| v1.5 IPS patch | `87848b0394ad51fab7413df169e84e294cee515c0c2f0412c310b5dfa2fb6949` |
| Patched 2 MiB Game Boy Color image | `2f0d2dbc700597b56270bf8b6e672dbc979f27ad252c91f9a4d48fd07ce48cd6` |

The project used [Kak2X’s Wario Land disassembly](https://github.com/Kak2X/wl/tree/2e2f3095c07d36bef85951e6ed981275bf4fcb88) to identify and verify the original game routines.

<details>
<summary>Changes in v1.2</summary>

- Corrected Wario's climbing poses and separated the colors of his face, gloves, overalls and boots. Updated his map, treasure room and ending sprites.
- Fixed the two-pixel wobble when riding the Pouncer in Rice Beach Course 4. Enemies no longer cover the counters when the game is paused.
- Repaired gaps in the forest canopy and corrected underwater doors, cliff shadows, sand, surf, tree trunks and the sky behind coins.
- Corrected the Heart Game enemy colors and the Coin Game pails, side walls and sign.

</details>
