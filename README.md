# MCU Datalogger | KiCad 10

This board is designed to record sensor readings with a date and time. The ATmega328P microcontroller reads an external sensor, gets a timestamp from a DS1337 real-time clock and saves the record in EEPROM over I²C. Two 24LC1025 EEPROMs provide 256 KiB of storage and retain saved records when power is removed.

I started with Peter Dalmaris’s *PCB Design with KiCad* course on Udemy to learn schematic capture, footprint assignment and PCB routing. I routed the circuit on two layers first, then created a four-layer version. After the course, I independently reviewed the four-layer design and applied what I knew about decoupling, oscillator layout and current return paths to a second revision.

**Project status:** The revised four-layer layout passed KiCad’s Design Rules Check (DRC). Neither board has been fabricated, assembled or tested. The project focuses on PCB design and does not include logging firmware.

![KiCad 3D render of the revised four-layer datalogger](assets/PCB_3D_top.png)
<sub><i>Top view of the 4-layer board showing component placement and connector labels.</i></sub>

## Second revision · Four-layer PCB

During the review, I traced the supply connections from the schematic to the MCU pads and found an unconnected VCC pin. I also looked at how far current would travel between each decoupling capacitor and the IC it serves.

| Area | What I changed and why |
|---|---|
| MCU supply | Connected the previously unconnected VCC pin 6 on U4 so both digital supply pins receive power. |
| Decoupling | Moved C1 beside the RTC supply pin and C5 closer to the MCU’s VCC pins to shorten the paths for transient current. |
| 16 MHz oscillator | Moved C2 and C3 closer to crystal Y2 and shortened their connections to limit stray capacitance. |
| Power and ground | Moved signal routing to the outer layers. I dedicated In1.Cu to GND to provide a continuous return path beneath top-layer signals and In2.Cu to VCC for power distribution. |
| Ground connections | Added stitching vias to connect the bottom ground pour to the inner ground plane. |

![Revised four-layer routing with front traces in red and back traces in blue](assets/4_layer_PCB_layout.png)

## Two layers or four?

The two-layer layout accommodated the same circuit at a lower quoted cost. The four-layer layout gave me more room to route signals around the MCU while keeping the inner planes continuous.

![Original two-layer PCB routing](assets/2_layer_PCB_layout.png)

I compared PCBWay quotes for five boards of each design using the same dimensions (52.83 mm × 34.31 mm) and standard fabrication options.

| Layout | Quoted cost for 5 boards | Estimated fabrication time |
|---|---:|---:|
| Two layers | ~$5.00 | ~24 hours |
| Four layers | ~$31.16 | 4–5 days |

For a first prototype, I would choose the two-layer board on cost grounds. The four-layer revision gave me a way to explore dedicated planes and return paths. I would need measurements to compare the electrical performance of the two layouts.

## Interfaces

| Header | Purpose |
|---|---|
| J1 · I²C | External sensors on the same SDA and SCL lines as the RTC and EEPROMs |
| J2 · GPIO | Seven digital I/O lines, D2 through D8 |
| J3 · UART | Serial communication through RX and TX |
| J4 · ICSP | In-circuit programming with an AVR programmer |

## Schematics

![ATmega328P, DS1337 real-time clock and two 24LC1025 EEPROMs](assets/schematic.svg)

![Pin assignments for the I²C, GPIO, UART and ICSP headers](assets/Connectors_schematic.svg)

## Before prototyping

I would add local decoupling capacitors for the remaining MCU supply connections and each EEPROM. For the first hardware test, I would check the supply rails, program the MCU through J4 and verify UART output. I would then test RTC timekeeping and confirm that a timestamped record survives a power cycle.
