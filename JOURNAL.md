FlyHive H743 journal

# December 8, 2026: Wrote the whole circuit in Python and picked parts
Started the FlyHive H743. Picked the STM32H743 to run ArduPilot, with pins following the MatekH743 so firmware support is easy. Added an ESP32-S3 co-processor on its own UART, which the H743 can reset and reflash. Two IMUs (BMI088 + ICM-42688-P) on separate SPI buses with a quiet LDO, an MS5607 barometer, CAN, USB-C with ESD protection and microSD. I also caught a wrong pin on the ICM-42688 from its datasheet (pin 11 is an output) and fixed it.

![top render](hardware/renders/top.png)

# December 8, 2026: Placed every part: plugs on the edges, logo on top
36 x 36 mm board with 30.5 mm mounting holes. Every JST plug faces the board edge (I caught two facing inward and flipped them). The ESP32 and its 40 MHz crystal sit in one corner next to the u.FL antenna, and the IMUs sit near the centre, away from the switching regulator. Decoupling caps are placed as close to their pins as possible. White mask, black silkscreen, FlyHive logo on top.

![layout](journal/layout.png)

# December 8, 2026: Routed all 6 layers, 100% connected, DRC clean
6 layers: two solid inner ground planes, with signals on top, two inner layers and bottom. 0.25 mm vias and 0.1 mm clearance to stay inside JLCPCB's rules. Ground pours, stitching vias and heat vias under the 5V regulator. Every net is connected and DRC is clean. The routing was done with an autorouter and then checked and finished by me. The crystal and RF traces are longer than I'd like; I'm accepting that for v1.

![routed board](journal/routed.png)

# December 8, 2026: Design review: caught an overloaded 3.3V rail
Checked every pin against the MatekH743. The big catch: the 3.3V rail was one 500 mA linear regulator feeding the H743, the ESP32-S3 (about 350 mA peaks on WiFi) and the SD card. That's about half a watt in a SOT-23, roughly 100 degrees over ambient. I swapped it for a TLV62569 2 A buck and kept the LDO only for the IMUs and barometer. I also moved to the 1.4 MHz LMR33630B for lower ripple, and swapped the out of stock MS5611 for the pin compatible MS5607.

![bottom render](hardware/renders/bottom.png)

# December 8, 2026: BOM, JLC files, and a log reader for CT0
Made the gerbers, a full BOM with LCSC part numbers, and the pick and place file with rotations for JLCPCB assembly. Matched both crystals to their load caps, and left the antenna matching parts unpopulated for tuning later. Exported a STEP model of the assembled board and priced every part for the BOM.

![top render](hardware/renders/top.png)
