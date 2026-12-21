# Amiga Power Distribution · 5 V fan · v1.0b

A 68 × 12 mm power distribution board for Amiga builds. Connect one protected floppy power lead to any of the five Berg headers. The other four headers supply drives and accessories, and the three-pin fan header supplies a fixed 5 V.

![Component side with the five Berg headers on the left and the fan on the right](docs/top.png)

**[Download the v1.0b Gerbers and drill file](../manufacturing/Amiga-Power-Distribution-v1.0b-5V-Fan-Gerbers.zip)** · [Schematic](docs/schematic.pdf) · [1:1 fit template](docs/fit-template.pdf) · [Parts list](docs/BOM.csv)

## Assembly

Print the template at actual size and check that the two mounting centres measure **62 mm**. Dry-fit the headers and check the keys against your cables before soldering.

With the component side facing you and the fan header on the right, read each column of pins from top to bottom. The double line on each outline marks the key side. The rectangular pad identifies pin 1 on both faces.

| Header | Pitch | Top to bottom | Pin 1 |
| --- | --- | --- | --- |
| J1–J5 · 4-pin Berg | 2.50 mm | +5 V, GND, GND, +12 V | Top, +5 V |
| J6 · 3-pin fan | 2.54 mm | NC (tach), +5 V, GND | Bottom, GND |

Both 3.2 mm mounting holes are plated and connected to ground. Metal fixings can bond the supply ground to the chassis. Allow clearance for solder joints under the board.

![Solder side showing the ground plane and the two isolated power tracks](docs/bottom.png)

## Before connecting drives

1. With power disconnected, check each rail for continuity between the Berg headers. Check for shorts between +5 V, +12 V and ground.
2. Connect **one protected supply only**. With no devices attached, measure both rails at the outputs and confirm 5 V between fan pins 2 and 1.
3. Switch off before connecting drives or the fan. Check the combined start-up current against the supply, cable and connector ratings.

The board has no onboard fuse, voltage regulation or reverse-polarity protection. The fan speed signal is isolated. Physical fit and maximum combined load have yet to be bench-tested.

## Fabrication

Upload the manufacturing ZIP unchanged. Select the finish and colours separately when ordering.

| Setting | Specification |
| --- | --- |
| Construction | Two-layer FR-4 TG135, 1.6 mm, 1 oz copper |
| Finish | Black solder mask on both sides, white top silkscreen, ENIG (1 µin gold) |
| Profile | Single PCB, 68 × 12 mm, ±0.2 mm outline tolerance, deburred edges |
| Drilling | 23 plated 1.10 mm connector holes and two plated 3.20 mm mounting holes |
| Production options | Full flying-probe electrical test, remove manufacturer order mark |

## Editing the design

Open [FDD-5V.kicad_pro](KiCad/FDD-5V.kicad_pro) in KiCad 10. Keep the local symbol library, footprint folder and both library tables together in the KiCad directory.

The underside carries both 1.50 mm power tracks and a ground plane with 0.60 mm clearance. The ground pads use thermal relief for hand soldering. Refill the ground plane before running the design checks and plotting new Gerbers.
