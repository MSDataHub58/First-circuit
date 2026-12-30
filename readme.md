# My first 4-LED Arduino Uno Circuit

My first electronics project built and simulated in **Tinkercad Circuits**, featuring an **Arduino Uno R3** controlling four LEDs (Red, Yellow, Green, and Blue) with current-limiting resistors and a common ground connection.

![Circuit Preview](screenshot.png)

## Components Used
* **1×** Arduino Uno R3
* **4×** LEDs (Red , Yellow , Green , Blue)
* **4×** 100Ω Resistors 

## Pinout & Wiring

| Component | Resistor | Arduino Pin | Ground |
| :--- | :--- | :--- | :--- |
| Red LED   | `RR1` (100Ω) | Digital Pin `9` | Common `GND` |
| Yellow LED| `RR2` (100Ω) | Digital Pin `8` | Common `GND` |
| Green LED | `RR3` (100Ω) | Digital Pin `7` | Common `GND` |
| Blue LED  | `RR4` (100Ω) | Digital Pin `6` | Common `GND` |

## Project Files
* `screenshot.png` — circuit layout screenshot from Tinkercad
* `first circuit.pdf` — Schematic 
* `Arduino Uno Circuit.brd` — PCB layout file

## Future Improvements
* Add custom Arduino code (`sketch.ino`) for sequential blinking and lighting patterns.
* Swap 100Ω resistors for 220Ω/330Ω when assembling on physical hardware.
* Design a custom 3D-printed enclosure for the board.

## Author
* **Shabi** ([@MSDataHub58](https://github.com/MSDataHub58))
* Built with Tinkercad Circuits 