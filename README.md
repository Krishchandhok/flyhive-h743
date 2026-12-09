# FlyHive H743: a flight controller with an AI chip on board

I'm Krish, 16, from Mumbai. I build aircraft. My quarter scale aircraft CT0 (8 motors on 4 coaxial arms, carbon frame) flew on its first try on 4 December 2026: [first flight video](https://drive.google.com/file/d/123QhiZhjOZB3Wc4s9q0QzlvkqUxRKRBy/view)

Setting CT0 up showed me the slowest part of flying is the flight controller. This is the board I designed for FlyHive's aircraft.

![top](hardware/renders/top.png) ![bottom](hardware/renders/bottom.png)

## The board
- 36 x 36 mm, 30.5 mm mounting, 6 layers
- STM32H743 (480 MHz) runs ArduPilot and flies the aircraft
- ESP32-S3 co-processor with WiFi and Bluetooth, on its own chip, isolated from flight control
- Dual IMU (BMI088 + ICM-42688-P) and an MS5607 barometer
- 3S to 6S input, 12 motor outputs, GPS + compass, ELRS, telemetry, CAN, USB-C, microSD
- Status: routed, DRC clean, ready for manufacturing at JLCPCB. Not built yet.

Full spec: [SPEC_SHEET.md](SPEC_SHEET.md)

## What's in this repo
- `hardware/FlyHive_H743.kicad_pcb`: PCB layout (KiCad)
- `hardware/gerbers/`: manufacturing files
- `hardware/3d/FlyHive_H743.step`: 3D model of the assembled board
- `hardware/FlyHive_H743_netlist_ipc2581.xml`: netlist
- `hardware/FlyHive_H743_BOM_JLCPCB.csv`, `hardware/FlyHive_H743_CPL_JLCPCB.csv`: assembly files
- `BOM.csv`: parts list with prices and links

The software that runs on the co-processor is closed source for now.
