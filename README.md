# MCU Datalogger (KiCad Project)

A custom *MCU-based datalogger* board designed in **KiCad 10**. This project was built as part of the *PCB Design with KiCad by Peter Dalmaris* course on Udemy to practice real-world schematic capture, PCB layout, and multi-layer board design.

The board is designed to record readings from external sensors and store each reading with the date and time. An ATmega328P microcontroller communicates with a DS1337 real-time clock and two 24LC1025 EEPROMs over I²C. Together, the EEPROMs provide 256 KiB of storage and retain saved records when power is removed.

**Project status:** Schematic and PCB layout complete. Hardware untested.

## Screenshots & Renders

### 4-Layer Board
![4-Layer PCB Top 3D](assets/PCB_3D_top.png)
<sub><i>Top view of the 4-layer board showing component placement and connector labels.</i></sub>

### 2-Layer vs. 4-Layer Evolution
I first routed the board on 2 layers, then created a 4-layer version of the same circuit. Both versions are preserved in the Git history:

* **`main` / `4-layer` branch:** Final 4-layer layout (Top / GND Plane / VCC Plane / Bottom).
![4-Layer PCB Layout](assets/4_layer_PCB_layout.png)
<sub><i>Front copper traces are shown in red. The inner layers carry ground (GND) and power (VCC).</i></sub>
* **`2-layer` branch:** Original 2-layer layout with routed power traces.
![2-Layer PCB Layout](assets/2_layer_PCB_layout.png)
<sub><i>Red traces run on the front copper layer and blue traces run on the back.</i></sub>

### Schematic
![Schematic of the MCU Datalogger](assets/schematic.svg)
![Connectors Schematic](assets/Connectors_schematic.svg)
<sub><i>Schematics of the MCU Datalogger in KiCad 10</i></sub>

## Main Features & Components

* **Microcontroller:** ATmega328P-AU with an external 16 MHz crystal.
* **Real-Time Clock (RTC):** DS1337 with a 32.768 kHz crystal provides the date and time for log entries.
* **Log Storage:** Two 24LC1025 I²C EEPROMs provide 2 Mbit (256 KiB) of non-volatile storage.
* **Interfaces:** An I²C header for external devices, 7 digital GPIO lines (D2-D8), a UART header for serial communication, and a 6-pin ICSP header for programming the MCU.
* **4-Layer Stackup:** Layer 2 provides the ground reference (GND), and Layer 3 distributes power (VCC).

## Manufacturing & Design Trade-offs

I compared PCBWay fabrication quotes for five boards of each design, using the same board dimensions (52.83 mm × 34.31 mm) and standard fabrication options.

| PCB layout | Quoted price for 5 boards | Quoted fabrication time |
|---|---:|---:|
| 2-layer | ~$5.00 | ~24 hours |
| 4-layer | ~$31.16 | ~4–5 days |

**Conclusion:** The 2-layer layout was the lower-cost option for prototyping. I developed the 4-layer version to practice routing with inner GND and VCC layers and to compare how the stackup changed power distribution and signal routing.

## Key Skills Practiced

* Schematic capture and footprint assignment in KiCad 10.0.
* Routing 2-layer and 4-layer PCB stackups.
* Setting up custom Net Classes for power rails.
* Managing EDA files and PCB branch merges using Git and GitHub Desktop.
