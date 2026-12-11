# Wario Land DX

Wario Land DX brings Game Boy Color graphics to *Wario Land: Super Mario Land 3*. All 40 courses and seven regions have been colorized, from the opening chase on the water to the six endings. The tide at Rice Beach and the lake in Parsley Woods change with the story. Wario, his enemies and the bosses keep the shapes and animations of the original Game Boy artwork.

[Download the v1.1 patch and readme](https://github.com/Buyukcaglar/WarioLandDX/releases/download/v1.1/WarioLandDX-v1.1.zip)

### Changes in v1.1

- Hidden item boxes blend into their surroundings until Wario bumps them. The scenery stays visible behind the bouncing box for nine frames, then the used block appears. Five concealed boxes in the crystal caves of Courses 16, 19 and 26 also received corrected shading.
- During the Course 32 lake-drain sequence, the receding water now reveals the dry lakebed on Kitchen Island.

![Title screen with DX on the lower-right corner of the sign](screenshots/01-title.png) ![Rice Beach](screenshots/02-rice-beach.png) ![Mt. Teapot](screenshots/03-mt-teapot.png)

![Sherbet Land](screenshots/04-sherbet-land.png) ![Stove Canyon](screenshots/05-stove-canyon.png) ![Parsley Woods](screenshots/06-parsley-woods.png)

## Installation

1. Extract the release ZIP and make a copy of your own 524,288-byte World-region Game Boy cartridge dump. Its CRC32 should be `40BE3889`.
2. Apply `Wario Land DX.ips` to the copy with an IPS patcher and save the result as `Wario Land DX.gbc`.
3. Run the patched game in Game Boy Color mode. Back up your save before importing it. Gambatte and mGBA were used for emulator testing.

| File | SHA-256 |
| --- | --- |
| Original Game Boy cartridge dump | `ac1682f17abcf590311a233289ee325214c2d71ab3a5aa175004002d85075e56` |
| v1.1 IPS patch | `8390f77ddd9db2cec9eaf0924f69f1c76c0fe64675e5174992744ca84682d69c` |
| Patched 2 MiB Game Boy Color image | `8264ba27cd996eb2d346431d6ecf8a548a99c878adfa75403d7d6536655f92d8` |

The project used [Kak2X’s Wario Land disassembly](https://github.com/Kak2X/wl/tree/2e2f3095c07d36bef85951e6ed981275bf4fcb88) to identify and verify the original game routines.
