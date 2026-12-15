# Wario Land DX

Wario Land DX brings Game Boy Color graphics to *Wario Land: Super Mario Land 3*. All 40 courses and seven regions have been colorized, from the opening chase on the water to the six endings. The tide at Rice Beach and the lake in Parsley Woods change with the story. The color work follows the original Game Boy sprite outlines and animation timing.

[Download the v1.2 patch and readme](https://github.com/Buyukcaglar/WarioLandDX/releases/download/v1.2/WarioLandDX-v1.2.zip)

### Changes in v1.2

- Corrected Wario's climbing poses and separated the colors of his face, gloves, overalls and boots. Updated his map, treasure room and ending sprites.
- Fixed the two-pixel wobble when riding the Pouncer in Rice Beach Course 4. Enemies no longer cover the counters when the game is paused.
- Repaired gaps in the forest canopy and corrected underwater doors, cliff shadows, sand, surf, tree trunks and the sky behind coins.
- Corrected the Heart Game enemy colors and the Coin Game pails, side walls and sign.

![Title screen with DX on the lower-right corner of the sign](screenshots/01-title.png) ![Rice Beach](screenshots/02-rice-beach.png) ![Mt. Teapot](screenshots/03-mt-teapot.png)

![Sherbet Land](screenshots/04-sherbet-land.png) ![Stove Canyon](screenshots/05-stove-canyon.png) ![Parsley Woods](screenshots/06-parsley-woods.png)

## Installation

1. For a fresh install or an upgrade, extract the release ZIP and make a copy of your own 524,288-byte World-region Game Boy cartridge dump. Its CRC32 should be `40BE3889`.
2. Apply `Wario Land DX.ips` to the copy with an IPS patcher and save the result as `Wario Land DX.gbc`.
3. Run the patched game in Game Boy Color mode. Back up your save before importing it. Gambatte and mGBA were used for emulator testing.

| File | SHA-256 |
| --- | --- |
| Original Game Boy cartridge dump | `ac1682f17abcf590311a233289ee325214c2d71ab3a5aa175004002d85075e56` |
| v1.2 IPS patch | `deef836bc9bb968fd67e283b45a7368c07851e5e3e351abb9241e6b740a1f13c` |
| Patched 2 MiB Game Boy Color image | `1a20ff4bec1486013e8b8334c131b7d5dfe5473f210545673ee9c5328da8ba1d` |

The project used [Kak2X’s Wario Land disassembly](https://github.com/Kak2X/wl/tree/2e2f3095c07d36bef85951e6ed981275bf4fcb88) to identify and verify the original game routines.
