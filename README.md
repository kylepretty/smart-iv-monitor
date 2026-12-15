# Smart IV Monitor

Hardware design for a battery-powered IV monitor that weighs the bag with a load
cell, senses flow with an infrared emitter/detector pair, and drives a servo,
OLED display, rotary encoder and buzzer from an ESP32-C6.

Memorial University of Newfoundland, Capstone Group 10.

## Current design

The through-hole version is the current implementation:
[`through-hole/smart-iv-monitor-tht/`](through-hole/smart-iv-monitor-tht/).
Built in KiCad 10.0.5. Open `smart-iv-monitor-tht.kicad_pro` in KiCad 10.

- [Schematic PDF](through-hole/smart-iv-monitor-tht/smart-iv-monitor-tht.pdf)
- [BOM export](through-hole/smart-iv-monitor-tht/smart-iv-monitor-tht.csv)

> **The PCB file is out of date.** `smart-iv-monitor-tht.kicad_pcb` still reflects
> an earlier schematic: it lacks J8 and
> the battery monitor (R21, R22, C21), has parts that were since removed, and has
> conflicting nets. Run *Tools > Update PCB from Schematic* and finish the layout
> before ordering boards from it.

### Power

12 V battery → 2 A fuse (F1) → TVS clamp (D2) → undervoltage cutoff (Q3, U5) → 5 V converter
(PS3, TSR 3-2450N). The 3.3 V rail comes from the regulator on the ESP32 dev board.

With a nominal 1.24 V reference, the cutoff turns on at about 10.2 V and off at
about 9.3 V (calculated from R7, R8 and R15, not measured).

JP1 connects the 5 V rail to the dev board's 5V pin. Remove the jumper before
connecting USB, so USB and the converter don't drive the same rail.

R21, R22 and C21 scale `PROTECTED_12V` for the ESP32 ADC on GPIO0. Battery voltage
is the pin voltage × 8.15: 12.6 V reads 1.55 V and the 9.3 V cutoff reads 1.14 V.
Measure while the servo is idle, because its load pulls the battery voltage down.

F1, a 2 A blade fuse, goes in the Crivnhar battery adapter and is not on the board.
The schematic draws it after J5 for clarity, so on the board wire J5 pin 1 straight to D2.
If the adapter came with a higher-rated fuse, replace it before connecting a battery.

#### Power budget without the servo

Worst case assumes everything peaks at once. Rows marked * are estimates; measure
them on the build.

| Load | Rail | Typical | Worst case |
|---|---|---|---|
| ESP32-C6 with Wi-Fi | 3.3 V | 100 mA* | 382 mA |
| IR emitter, on continuously | 3.3 V | 37 mA | 40 mA |
| Transistor base drive | 3.3 V | 6 mA | 7 mA |
| OLED | 3.3 V | 20 mA* | 30 mA* |
| NAU7802 and load cell | 3.3 V | 8 mA* | 10 mA* |
| Rotary encoder board | 3.3 V | 5 mA* | 10 mA* |
| Encoder NeoPixel | 3.3 V | 20 mA* | 60 mA* |
| Dev board USB bridge and LED | 3.3 V | 12 mA* | 15 mA* |
| Buzzer circuit | 5 V | 0 mA | 5 mA |
| **Total from the 5 V converter** | 5 V | **208 mA, 1.0 W** | **559 mA, 2.8 W** |

The dev board makes 3.3 V with a linear regulator, so each 3.3 V milliamp also
draws one from 5 V.

### ESP32-C6-DevKitM-1 pins

| GPIO | Net | Use |
|---|---|---|
| 0 | `BAT_SENSE` | Battery voltage, ADC1 channel 0 |
| 1 | `STATUS_BUZZ` | Buzzer LS1, via Q2 |
| 2 | `IR_IN` | IR detector, 10k pull-up to 3.3 V |
| 3 | `DRDY` | NAU7802 data ready |
| 6 | `SDA` | I²C data: NAU7802, OLED, rotary encoder |
| 7 | `SCL` | I²C clock: NAU7802, OLED, rotary encoder |
| 21 | `SERVO_PWM` | Servo signal, via 220 Ω |
| 22 | `IR_LED` | IR emitter, via Q1 |

### Connectors

| Ref | Connects to | Pins, from 1 |
|---|---|---|
| J1 | Adafruit NAU7802 load cell ADC | filtered 3.3 V, not connected, GND, SCL, SDA, DRDY |
| J3 | IR detector | IR_IN, GND |
| J4 | OLED | SCL, SDA, 3.3 V, GND |
| J5 | 12 V battery | +12 V, GND |
| J6 | Servo | GND, 5 V, signal |
| J7 | IR emitter | anode, cathode |
| J8 | Adafruit I²C rotary encoder | SCL, SDA, 3.3 V, GND |

### Parts

| Refs | Part | Mouser number |
|---|---|---|
| U1 | ESP32-C6-DevKitM-1 | 356-ESP32C6DKITM1-N4 |
| PS3 | TSR 3-2450N | 495-TSR3-2450N |
| U5 | TLV431ALPRAG | 863-TLV431ALPRAG |
| Q1, Q2 | KSP2222ABU | 512-KSP2222ABU |
| Q3 | FQP27P06 | 512-FQP27P06 |
| D2 | P6KE15A | 821-P6KE15A |
| LS1 | PS1420P02CT | 810-PS1420P02CT |
| C4, C7, C16, C21 | 100 nF | 594-K104K15X7RF53L2 |
| C5, C20 | 10 µF, 10 V | 810-FG24X7R1A106KRT6 |
| C6 | 10 nF | 810-FG18X7R1H103KNT6 |
| C8 | 1 µF | 810-FG18X7R1E105KRT0 |
| C17 | 47 µF, 10 V | 710-860010272003 |
| C18 | 470 µF, 16 V | 710-860020374012 |
| C19 | 22 µF, 35 V | 710-870055673002 |
| R4 | 220 Ω | 603-MFR-25FTF52-220R |
| R6, R8, R9, R13, R22 | 10 kΩ | 603-MFR-25FBF52-10K |
| R7, R21 | 71.5 kΩ | 603-MFR-25FRF52-71K5 |
| R10 | 470 Ω | 603-MFR25SFTF52-470R |
| R11, R20 | 100 kΩ | 603-MFR-25FRF52100K |
| R12 | 47 Ω | 603-MFR25SFRF52-47R |
| R14 | 4.7 Ω | 603-MFR-25FTE52-4R7 |
| R15 | 732 kΩ | 603-MFR-25FBF52-732K |
| R18 | 1 kΩ | 603-MFR-25FTF52-1K |
| R19 | 2.2 kΩ | 603-MFR25SFRF52-2K2 |
| J3, J5, J7 | 2-way 5.08 mm screw terminal | 490-TB006-508-02BE |
| J1, J4, J6, J8, JP1 | 2.54 mm pin header, cut to length | 910-HDR100IMP40MGVTH |
| JP1 | Shunt | 649-68786-102LF |
| Off-board, J1 | Adafruit NAU7802 | 485-4538 |
| Off-board | 5 kg load cell | 485-4541 |
| Off-board, J3 | TEFT4300 phototransistor | 782-TEFT4300 |
| Off-board, J7 | TSAL4400 IR emitter | 782-TSAL4400 |
| Off-board, J4 | Grove 0.96" OLED (SSD1315) | 713-104020249 |
| Off-board, J6 | DFRobot 6 kg servo | 426-SER0057 |
| Off-board, J8 | Adafruit I²C rotary encoder | 485-5880 |
| F1, in the Crivnhar battery adapter | 2 A blade fuse | 576-0287002.PXCN |

## KiCad libraries

The schematic embeds its symbols, so it opens without extra setup. To edit or
refresh parts, KiCad also needs these in its global library tables:

- `Espressif` symbols and `PCM_Espressif` footprints, from the Plugin and Content Manager
- `SamacSys_Parts` symbols and `SamacSys` footprints, from Library Loader

## Repository layout

| Path | Contents |
|---|---|
| `through-hole/` | Current design |
| `datasheets/` | Datasheets for parts in the current design |
| `archive/surface-mount/` | First design, custom surface-mount board (previously `eda/`), and its datasheets |
| `archive/hybrid/` | Mixed surface-mount and through-hole variant |
| `archive/through-hole-old/` | August exports and unused libraries from the through-hole project |
