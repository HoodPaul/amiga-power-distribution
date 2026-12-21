# Amiga Power Distribution

One floppy power lead feeds four drives or accessories and a three-pin fan. Both boards have the same 68 x 12 mm outline, 62 mm mounting centres and five Berg headers carrying both +5 V and +12 V. **Choose the board by the voltage printed on your fan.**

| Fan supply | Version and assembly guide | Design | Order files |
| --- | --- | --- | --- |
| **5 V** | [v1.0b](5V-FAN/README.md) | [KiCad](5V-FAN/KiCad) / [Schematic](5V-FAN/docs/schematic.pdf) | [5 V Gerber ZIP](manufacturing/Amiga-Power-Distribution-v1.0b-5V-Fan-Gerbers.zip) |
| **12 V** | [v1.0](12V-FAN/README.md) | [KiCad](12V-FAN/KiCad) / [Schematic](12V-FAN/docs/schematic.pdf) | [12 V Gerber ZIP](manufacturing/Amiga-Power-Distribution-v1.0-Gerbers.zip) |

The fan voltage is fixed by the copper track to J6 pin 2. Both versions have ground on pin 1 (rectangular pad) and leave pin 3 disconnected. There is no voltage selector. **Do not connect a 5 V fan to the 12 V board.**

## 5 V fan / v1.0b

![Black v1.0b board with the 5V marking beside the fan header](5V-FAN/docs/top.png)

## 12 V fan / v1.0

![Black v1.0 board with the 12V marking beside the fan header](12V-FAN/docs/top.png)

## Ordering and assembly

Upload the ZIP for your chosen fan voltage from [manufacturing](manufacturing). Each variant folder also contains the individual Gerbers, drill file, KiCad 10 project, parts list and a full-size fit template. Select black solder mask, white silkscreen and ENIG when ordering.

Use one protected supply only. Before attaching any devices, check the marking next to the fan header and measure the voltage between J6 pin 2 and ground. The layouts have passed KiCad checks. Physical fit and load capacity remain untested.
