# Wario Land DX

Wario Land DX brings Game Boy Color graphics to *Wario Land: Super Mario Land 3*. All 40 courses and seven regions have been colorized, from the opening chase on the water to the six endings. The tide at Rice Beach and the lake in Parsley Woods change with the story. Wario, his enemies and the bosses keep the shapes and animations of the original Game Boy artwork.

[Download the v1.0 patch and readme](https://github.com/Buyukcaglar/WarioLandDX/releases/download/v1.0/WarioLandDX-v1.0.zip)

![Title screen with DX on the lower-right corner of the sign](screenshots/01-title.png) ![Rice Beach](screenshots/02-rice-beach.png) ![Mt. Teapot](screenshots/03-mt-teapot.png)

![Sherbet Land](screenshots/04-sherbet-land.png) ![Stove Canyon](screenshots/05-stove-canyon.png) ![Parsley Woods](screenshots/06-parsley-woods.png)

## Installation

1. Extract the release ZIP and make a copy of your own 524,288-byte World-region Game Boy cartridge dump. Its CRC32 should be `40BE3889`.
2. Apply `Wario Land DX.ips` to the copy with an IPS patcher and save the result as `Wario Land DX.gbc`.
3. Run the patched game in Game Boy Color mode. Back up your save before importing it. Gambatte and mGBA were used for emulator testing.

| File | SHA-256 |
| --- | --- |
| Original Game Boy cartridge dump | `ac1682f17abcf590311a233289ee325214c2d71ab3a5aa175004002d85075e56` |
| v1.0 IPS patch | `1ddd5ccbc7239f6142f777b90d12077a34adb0cff33b85a46227645cb6dd65cf` |
| Patched 2 MiB Game Boy Color image | `3a5045c1ada5621b6f399ba02c1ae2e260287d632a7e593678d7863d0b1948e0` |

The project used [Kak2X’s Wario Land disassembly](https://github.com/Kak2X/wl/tree/2e2f3095c07d36bef85951e6ed981275bf4fcb88) to identify and verify the original game routines.
