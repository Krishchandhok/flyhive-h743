# FlyHive H743 Physical AI Flight Controller: spec sheet (v1, 7 Dec 2026)

Status: designed, routed (100% connected, DRC clean), BOM and placement files ready. Not manufactured yet.

## Board
- 36 x 36 mm, 30.5 x 30.5 mm mounting (M3, grommet holes)
- 6 layer PCB, two solid ground planes, ENIG finish, white solder mask, black silkscreen, FlyHive logo
- Parts on both sides; every plug faces the board edge

## Brains
- Flight computer: STM32H743, 480 MHz Cortex M7, 2 MB flash, 1 MB RAM. Runs ArduPilot; pinout follows the proven MatekH743
- AI co-processor: ESP32-S3 (dual core 240 MHz, 4 MB flash, 2 MB PSRAM, vector instructions for on-chip AI), WiFi + Bluetooth LE, U.FL antenna socket
- The two talk over a dedicated UART; the H743 controls the ESP32's reset and boot pins, so it can reflash the AI chip in the field

## Sensors
- Dual IMU on separate SPI buses: Bosch BMI088 (vibration-tolerant) + TDK ICM-42688-P
- Barometer: MS5607 (I2C)
- IMUs and baro on their own quiet 3.3 V regulator, away from the power stage
- Compass: through the GPS plug (I2C)

## Power
- Battery in through the ESC plug, 3S to 6S (5 V buck rated to 36 V)
- 5 V / 3 A switching regulator (LMR33630, 1.4 MHz)
- 3.3 V / 2 A switching regulator (TLV62569) for the H743, ESP32 and SD card
- Separate low-noise 3.3 V LDO for the sensors
- Can be powered from USB-C on the bench without back-feeding the cable
- Battery voltage sense (x11 divider) and current sense from each ESC plug

## Connectors (JST, MicoAir style)
- 2 x ESC plugs (8 pin, standard 4-in-1 order): 8 motor outputs + ESC telemetry + current
- 4 spare motor outputs (M9 to M12) + LED strip output on pads (12 PWM outputs total)
- GPS + compass (6 pin, Pixhawk order)
- RC receiver, ELRS/CRSF (4 pin)
- Telemetry UART (4 pin)
- CAN bus (4 pin), TJA1051 transceiver, 120 ohm termination, for DroneCAN GPS/ESCs/sensors
- USB-C with ESD protection
- microSD slot (4-bit SDMMC) for high-rate logs and Lua scripts
- Pads: buzzer, SWD debug, ESP32 native USB

## Other
- Status LEDs + power LED, boot button
- 8 MHz main crystal, 40 MHz ESP32 crystal
- RF matching parts left unpopulated for tuning

## What it will do (software in development, closed source)
- Sets itself up: works out which motor is which and which way it spins, no manual motor mapping
- Tunes itself
- Reads its own black box after every flight and says in plain words what went wrong
- Checks itself before takeoff and refuses to arm if a sensor, motor or battery looks wrong
- Flight report and setup on your phone over WiFi, no laptop or cable
- Updates itself over WiFi
- Backup sensors: two IMUs, so one failing doesn't take it down

## Known limits of v1
- Two crystal traces are longer than ideal (accepted for the prototype)
- Antenna match not tuned yet
