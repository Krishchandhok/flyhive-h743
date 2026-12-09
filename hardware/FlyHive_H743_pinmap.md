# FlyHive H743 Physical AI FC: pin map v1 (7 Dec 2026, layout v4)

MCU: STM32H743VIT6 (LQFP100). Pins follow ArduPilot's proven MatekH743 hwdef (same chip and package) so timers and DMA are known to work; changes for us are marked **ours**.

## motors (12 DShot outputs, 4 timer groups, no shared-timer surprises)
| out | pin | timer | connector |
|---|---|---|---|
| M1 | PB0 | TIM8_CH2N | ESC1 pin 1 |
| M2 | PB1 | TIM8_CH3N | ESC1 pin 2 |
| M3 | PA0 | TIM5_CH1 | ESC1 pin 3 |
| M4 | PA1 | TIM5_CH2 | ESC1 pin 4 |
| M5 | PA2 | TIM5_CH3 | ESC2 pin 1 |
| M6 | PA3 | TIM5_CH4 | ESC2 pin 2 |
| M7 | PD12 | TIM4_CH1 | ESC2 pin 3 |
| M8 | PD13 | TIM4_CH2 | ESC2 pin 4 |
| M9 | PD14 | TIM4_CH3 | spare pad (ct1) |
| M10 | PD15 | TIM4_CH4 | spare pad (ct1) |
| M11 | PE5 | TIM15_CH1 | spare pad |
| M12 | PE6 | TIM15_CH2 | spare pad |
| LED strip | PA8 | TIM1_CH1 | pad |

## sensors
| part | bus | pins |
|---|---|---|
| IMU1 BMI088 (accel + gyro) | SPI1 | SCK PA5, MISO PA6, MOSI PD7, CS accel PC15, CS gyro PC13 (**ours**: bmi088 needs 2 cs) |
| IMU2 ICM-42688-P | SPI4 | SCK PE12, MISO PE13, MOSI PE14, CS PE11 (RESV pins: 2, 3, 7 to GND, 10 to VDDIO, 11 floating, per TDK) |
| barometer MS5611 | I2C2 | SCL PB10, SDA PB11 (PS high = I2C, address 0x77) |
| external compass (in gps) | I2C1 | SCL PB6, SDA PB7 (on the GPS connector) |

## serial ports
| port | pins | use |
|---|---|---|
| USART1 | TX PA9, RX PA10 | **ESP32-S3 AI chip** (mavlink, 921600) **ours** |
| USART2 | TX PD5, RX PD6 | GPS (JST-GH 6) |
| USART3 | TX PD8, RX PD9 | ELRS receiver (crsf) |
| UART4 | TX PB9, RX PB8 | ESC1 telemetry (rx) |
| UART7 | TX PE8, RX PE7 | ESC2 telemetry / spare telemetry radio |
| UART8 | TX PE1, RX PE0 | spare (pads) |

## ESP32-S3 control (**ours**)
| signal | stm32 pin | why |
|---|---|---|
| ESP_EN (reset) | PE2 | the flight chip can reset the ai chip |
| ESP_BOOT (gpio0) | PD4 | the flight chip can put the ai chip into flash mode, so the ai firmware updates over the fc's usb |
| esp32 native usb D+/D- | test pads | factory flashing |

## other
| function | pins |
|---|---|
| USB (OTG FS) | PA11 DM, PA12 DP |
| SWD debug | PA13 SWDIO, PA14 SWCLK (5 pad header) |
| CAN1 | RX PD0, TX PD1, silent PD3 → TJA1051T/3 |
| microSD (SDMMC1, 4 bit), Molex 104031-0811 on the bottom, slot at the right edge | D0 PC8, D1 PC9, D2 PC10, D3 PC11, CK PC12, CMD PD2 |
| battery voltage / current (ESC1 plug) | PC0 / PC1 (ADC1) |
| battery 2 voltage / current (ESC2 plug) | PA4 / PA7 |
| LEDs | PE3 (blue), PE4 (green) |
| buzzer | PA15 |

## connectors (standard pinouts)
- **ESC1, ESC2:** JST-SH 8 pin: VBAT, GND, CURR, TLM, M1, M2, M3, M4 (betaflight/ardupilot standard 4-in-1 order; matches ct0's two SEQURE 4-in-1s)
- **GPS:** JST-GH 6 pin pixhawk order: 5V, TX, RX, SCL, SDA, GND
- **RX (ELRS):** JST-SH 4 pin: 5V, GND, RX, TX
- **CAN:** JST-GH 4 pin: 5V, CAN_H, CAN_L, GND
- **USB-C** on the board edge
