# CrossRoad LAB MEGA 1284P

![Revision](https://img.shields.io/badge/revision-1.5-blue.svg) ![ATmega1284P-PU](https://img.shields.io/badge/ATmega1284P--PU-lightgrey.svg) ![License](https://img.shields.io/badge/license-GPL--3.0-green.svg)

**An open-source ATmega1284P development board built entirely with through-hole components.**

It has more memory and more I/O than an ATmega328P board, works with the Arduino IDE through MightyCore, and can be assembled with a basic soldering iron.

![3D render of the MEGA 1284P board](docs/images/render.jpg)

## Contents

- [Features](#features)
- [Microcontroller](#microcontroller)
- [Power supply](#power-supply)
- [Pinout](#pinout)
- [Getting started](#getting-started)
- [Hardware](#hardware)
- [Gallery](#gallery)
- [Order the PCB](#order-the-pcb)
- [Related projects](#related-projects)
- [License](#license)

## Features

- **ATmega1284P-PU** in a DIP-40 package.
- **All through-hole components**, suitable for hand soldering.
- **32 I/O pins** on female headers: 24 digital and 8 analog.
- **On-board 5 V and 3.3 V regulators**, both available on the power header.
- **ICSP header** for the bootloader and **serial header** with automatic reset.
- Reset button, power LED and user LED on D13.
- Four 2 mm mounting holes.

## Microcontroller

| Parameter | Value |
| :--- | :--- |
| Microcontroller | ATmega1284P-PU |
| Clock | 16 MHz external crystal |
| Flash | 128 KB |
| SRAM | 16 KB |
| EEPROM | 4 KB |
| Digital I/O | 24, plus the 8 analog pins |
| Analog inputs | 8, 10-bit |
| PWM outputs | 8 |
| Timers | 2 × 8-bit, 2 × 16-bit |
| Serial interfaces | 2 × UART, 1 × SPI, 1 × I²C |
| I/O logic level | 5 V |

## Power supply

Use **one** source at a time.

| Input | Voltage | Notes |
| :--- | :--- | :--- |
| `VIN` | 8 to 12 V recommended | Goes through D9 (1N4007) and the 7805 regulator |
| `5V` on the serial header | 5 V regulated | Bypasses the 7805 |

The 3.3 V rail comes from an LM317 supplied by the 5 V rail, so it works with both inputs.

> [!WARNING]
> 35 V is the absolute maximum input of a typical 7805, not a working voltage. The regulator turns the excess voltage into heat: at 12 V and 200 mA it already dissipates more than 1 W. Fit a heatsink if you need more current or a higher input voltage.

## Pinout

![Pinout](https://user-images.githubusercontent.com/83240004/118370481-2b44e280-b5a8-11eb-859b-e33b96628943.png)

| Pin | Port | Functions |
| :--- | :--- | :--- |
| D0 to D1 | PB0 to PB1 | Digital I/O |
| D2 | PB2 | INT2, AIN0 |
| D3 | PB3 | PWM (OC0A), AIN1 |
| D4 | PB4 | PWM (OC0B), SPI SS |
| D5 | PB5 | SPI MOSI |
| D6 | PB6 | PWM (OC3A), SPI MISO |
| D7 | PB7 | PWM (OC3B), SPI SCK |
| D8, D9 | PD0, PD1 | UART0 RX, TX |
| D10, D11 | PD2, PD3 | UART1 RX1, TX1, INT0, INT1 |
| D12 | PD4 | PWM (OC1B) |
| D13 | PD5 | PWM (OC1A), on-board LED |
| D14 | PD6 | PWM (OC2B) |
| D15 | PD7 | PWM (OC2A) |
| **D16** | PC0 | **I²C SCL** |
| **D17** | PC1 | **I²C SDA** |
| D18 to D21 | PC2 to PC5 | Digital I/O, JTAG |
| D22 to D23 | PC6 to PC7 | Digital I/O |
| A0 to A7 | PA0 to PA7 | Analog inputs, digital I/O |

> [!WARNING]
> **Silkscreen error.** The `SCL` label on the top of the PCB is printed next to D18. The I²C clock is on **D16**, as shown in the schematic and in the table above. The `SDA` label next to D17 is correct.

## Getting started

### 1. Install MightyCore

1. In the Arduino IDE, open **File > Preferences** and add this address to **Additional Boards Manager URLs**:

   ```
   https://mcudude.github.io/MightyCore/package_MCUdude_MightyCore_index.json
   ```

2. Open **Tools > Board > Boards Manager**, search for **MightyCore** and install it.
3. Select these options in the **Tools** menu:

   | Option | Value |
   | :--- | :--- |
   | Board | ATmega1284 |
   | Variant | 1284P |
   | Clock | External 16 MHz |
   | Pinout | Standard pinout |

See the [MightyCore documentation](https://github.com/MCUdude/MightyCore) for the remaining options.

### 2. Burn the bootloader

A new ATmega1284P has no bootloader. This step is needed once.

1. Connect an ISP programmer to the **ICSP** header. An Arduino board running the *ArduinoISP* sketch also works: see the [Arduino guide](https://docs.arduino.cc/built-in-examples/arduino-isp/ArduinoISP/).
2. Select the programmer in **Tools > Programmer**.
3. Click **Tools > Burn Bootloader**.

| ICSP | Left column | Right column |
| :--- | :---: | :---: |
| Row 1 | MISO (pin 1) | 5V |
| Row 2 | SCK | MOSI |
| Row 3 | RES | GND |

Alternatively, program the bare DIP-40 chip with the [MightyCore Programmer](https://github.com/CrossRoadLAB/MightyCore-Programmer) shield before fitting it on the board.

### 3. Upload a sketch

Use a USB to serial (TTL) converter with a DTR output, such as the [CrossRoad LAB USB to Serial TTL converter](https://github.com/CrossRoadLAB/FTDI-USB-to-SERIAL-TTL).

| Converter | MEGA 1284P | Notes |
| :--- | :--- | :--- |
| 5V | 5V | Powers the board. Leave it disconnected if you use VIN |
| GND | GND | |
| TX | RX | |
| RX | TX | |
| DTR | DTR | Automatic reset before the upload |
| 3.3V | Not connected | |

> [!CAUTION]
> Use individual jumper wires and follow the labels. The serial header of this board and the one on the CrossRoad LAB converter have a **different pin order**. A straight 6-pin cable would swap 5V with 3.3V and DTR with GND.

Select the port in **Tools > Port** and click **Upload**. To test the board, blink the LED on pin `13`. Use the number in the sketch: `LED_BUILTIN` may refer to another pin in MightyCore.

## Hardware

The board has two layers and measures 91.4 × 50.8 mm.

| Top | Bottom |
| :---: | :---: |
| ![Top view](docs/images/render-top.jpg) | ![Bottom view](docs/images/render-bottom.jpg) |

### Schematic

![Schematic](docs/Schematic_CrossRoad_LAB_MEGA_1284P_Rev1.5.png)

### Files

| File | Contents |
| :--- | :--- |
| [`PCB/Gerber_CrossRoad_LAB_MEGA_1284P_Rev1.5.zip`](PCB/Gerber_CrossRoad_LAB_MEGA_1284P_Rev1.5.zip) | Gerber and drill files, ready for production |
| [`PCB/BOM_CrossRoad_LAB_MEGA_1284P_Rev1.5.csv`](PCB/BOM_CrossRoad_LAB_MEGA_1284P_Rev1.5.csv) | Bill of materials with LCSC part numbers |
| [`docs/3d/CrossRoad_LAB_MEGA_1284P_Rev1.5.glb`](docs/3d/CrossRoad_LAB_MEGA_1284P_Rev1.5.glb) | Detailed 3D model with textures |
| [`docs/3d/CrossRoad_LAB_MEGA_1284P_Rev1.5.step`](docs/3d/CrossRoad_LAB_MEGA_1284P_Rev1.5.step) | CAD model for enclosure design |

The 3D models were generated from the Gerber files. In the STEP file the board outline and holes are exact, while components are simplified volumes. Check the dimensions of your parts before manufacturing an enclosure.

### Bill of materials

| Ref. | Component | Package | Qty | LCSC |
| :--- | :--- | :--- | :---: | :--- |
| C1, C2 | 22 pF capacitor | Radial, 2.54 mm | 2 | [C9316](https://www.lcsc.com/search?q=C9316) |
| C5, C6, C9 | 100 µF capacitor | Radial, 6.3 mm | 3 | [C47891](https://www.lcsc.com/search?q=C47891) |
| C3, C4, C7, C8 | 100 nF capacitor | Radial, 2.54 mm | 4 | [C72322](https://www.lcsc.com/search?q=C72322) |
| C10 | 100 nF capacitor | Radial, 2.54 mm | 1 | [C72322](https://www.lcsc.com/search?q=C72322) |
| D9 | 1N4007 | DO-41 | 1 | [C106903](https://www.lcsc.com/search?q=C106903) |
| H6 | Male pin header 1×6 | 2.54 mm | 1 | [C37208](https://www.lcsc.com/search?q=C37208) |
| H7 | Male pin header 2×3 | 2.54 mm | 1 | [C65114](https://www.lcsc.com/search?q=C65114) |
| LED, ON | 5 mm red LED | 5 mm THT | 2 | – |
| P1 | Female pin header 1×8 | 2.54 mm | 1 | [C27438](https://www.lcsc.com/search?q=C27438) |
| P2 | Female pin header 1×14 | 2.54 mm | 1 | [C66987](https://www.lcsc.com/search?q=C66987) |
| P6 | Female pin header 1×24 | 2.54 mm | 1 | [C50981](https://www.lcsc.com/search?q=C50981) |
| R1 | 10 kΩ resistor | Axial, 7.62 mm | 1 | – |
| R2, R3 | 220 Ω resistor | Axial, 7.62 mm | 2 | – |
| R4 | 390 Ω resistor | Axial, 7.62 mm | 1 | – |
| R5 | 240 Ω resistor | Axial, 7.62 mm | 1 | – |
| RESET | Tactile push button | 6 × 6 mm THT | 1 | [C59980](https://www.lcsc.com/search?q=C59980) |
| U1 | ATMEGA1284P-PU | PDIP-40 | 1 | [C116839](https://www.lcsc.com/search?q=C116839) |
| U2 | 7805 | TO-220 | 1 | [C305416](https://www.lcsc.com/search?q=C305416) |
| U3 | LM317 | TO-220 | 1 | [C22147](https://www.lcsc.com/search?q=C22147) |
| X1 | 16 MHz crystal | HC-49US | 1 | [C295075](https://www.lcsc.com/search?q=C295075) |

## Gallery

| Detail | Back |
| :---: | :---: |
| ![Detail view](docs/images/render-detail.jpg) | ![Rear view](docs/images/render-back.jpg) |

**The assembled board**

<img src="https://user-images.githubusercontent.com/83240004/116134702-7c139a80-a6d0-11eb-828c-61c4d66212f6.png" alt="Photo of the assembled board" width="600">

## Order the PCB

You can order the bare PCB from its [PCBWay project page](https://www.pcbway.com/project/shareproject/CROSSROAD_LAB_MEGA_1284P_REV__1_5.html) and support the project, or send the Gerber file to any manufacturer.

## Related projects

| Project | Description |
| :--- | :--- |
| [MICRO 1284P](https://github.com/CrossRoadLAB/CROSSROAD-LAB-MICRO-1284P) | Compact SMD ATmega1284P board |
| [MICRO 1284P + LoRa](https://github.com/CrossRoadLAB/CROSSROAD-LAB-MICRO-1284P-LoRa) | ATmega1284P board with USB and a 433 MHz LoRa module |
| [USB to Serial TTL](https://github.com/CrossRoadLAB/FTDI-USB-to-SERIAL-TTL) | USB to serial converter for programming the boards |
| [MightyCore Programmer](https://github.com/CrossRoadLAB/MightyCore-Programmer) | Arduino Uno shield for burning the bootloader on DIP-40 chips |

## License

Released under the [GNU General Public License v3.0](LICENSE).

Designed by **CrossRoad LAB**
