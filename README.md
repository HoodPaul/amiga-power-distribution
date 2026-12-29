# Amiga Power Distribution

One floppy power lead feeds four drives or accessories and a three-pin fan. Both boards have the same 68 × 12 mm outline, 62 mm mounting centres and five Berg headers carrying both +5 V and +12 V. **Choose the board by the voltage printed on your fan.**

> [!WARNING]
> **Hobbyist project. Build and use at your own risk.**
>
> Developed with AI assistance under human guidance. Designs may contain errors or untested revisions. Always independently verify before manufacturing, assembling or connecting to valuable hardware.
>
> Please read the full [Disclaimer and Safety Notice](DISCLAIMER.md) before proceeding.

## Choose the fan voltage

| Fan supply | Version and assembly guide | Design | Order files |
| --- | --- | --- | --- |
| **5 V** | [v1.0b](5V-FAN/README.md) | [KiCad](5V-FAN/KiCad) / [Schematic](5V-FAN/docs/schematic.pdf) | [5 V Gerber ZIP](manufacturing/Amiga-Power-Distribution-v1.0b-5V-Fan-Gerbers.zip) |
| **12 V** | [v1.0](12V-FAN/README.md) | [KiCad](12V-FAN/KiCad) / [Schematic](12V-FAN/docs/schematic.pdf) | [12 V Gerber ZIP](manufacturing/Amiga-Power-Distribution-v1.0-Gerbers.zip) |

The fan voltage is fixed by the copper track to J6 pin 2. Both versions have ground on pin 1 (rectangular pad) and leave pin 3 disconnected. There is no voltage selector. **Do not connect a 5 V fan to the 12 V board.**

The KiCad renders show both bare boards with black solder mask, white silkscreen and gold pads. The fan voltage is printed beside the three-pin header.

## 5 V fan / v1.0b

![Black v1.0b board with the 5V marking beside the fan header](5V-FAN/docs/kicad-front.png)

[Rear view](5V-FAN/docs/kicad-rear.png) · [Front layout drawing](5V-FAN/docs/top.png) · [Rear layout drawing](5V-FAN/docs/bottom.png)

## 12 V fan / v1.0

![Black v1.0 board with the 12V marking beside the fan header](12V-FAN/docs/kicad-front.png)

[Rear view](12V-FAN/docs/kicad-rear.png) · [Front layout drawing](12V-FAN/docs/top.png) · [Rear layout drawing](12V-FAN/docs/bottom.png)

## Ordering and assembly

Upload the ZIP for your chosen fan voltage from [manufacturing](manufacturing). Each variant folder also contains the individual Gerbers, drill file, KiCad 10 project, parts list and a full-size fit template. Select black solder mask, white silkscreen and ENIG when ordering.

Use one protected supply only. Before attaching any devices, check the marking next to the fan header and measure the voltage between J6 pin 2 and ground. The layouts have passed KiCad checks. Physical fit and load capacity remain untested.

## Reproduction

You may make either board or have it made for **personal and non-commercial use only**. We charge no licence fee. Please [contact us](https://ukcomputing.co.uk/contact-us/) for permission before selling boards or kits or making any other commercial use of the design. See the [reproduction terms](NOTICE.md#permission-to-reproduce).

## Attribution

Our design is based on the fan and floppy drive power board supplied by [arymanx](https://www.amibay.com/members/arymanx.15647/) on AmiBay.

Project collaboration: **Paul, UK Computing Limited; Jon, JMC Electronics; and AI assistance through Codex**. Please retain the project and any template credits. Where UK Computing or JMC artwork is present, please keep it in its existing position on shared versions and manufactured boards. See [attribution and supplied artwork](NOTICE.md).

## Related projects

- [Amiga 2000 EATX power board mount](https://github.com/HoodPaul/amiga-3d-prints/tree/main/amiga-a2000-eatx-power-distribution-mount) · Fit the board across the fan mounting holes in a Fractal Design Focus G case.
- [Amiga 4000 power board mount](https://github.com/HoodPaul/amiga-3d-prints/tree/main/amiga-a4000-power-distribution-mount) · Attach the board to the side of an optical drive.
- [Amiga 4000D IDE expansion](https://github.com/HoodPaul/amiga-4000d-ide-expansion) · Connect additional IDE drives that need separate power.

[Browse all our public Amiga projects on GitHub](https://github.com/search?q=user%3AHoodPaul+topic%3Aamiga+fork%3Atrue+is%3Apublic&type=repositories)
