# ReflexX UH — Two-Player Arduino Reaction & Memory Console

An interactive, two-player embedded hardware console built on **Arduino Uno** to test and train reaction time, short-term memory, and hand-eye coordination. Designed, simulated, machined, wired, and validated end-to-end as part of *Computer Programming for Electronics Engineers (4FTC2029)* at the University of Hertfordshire (GAF).

![Finished Console](images/console_final.jpg)

---

## Key Features & Game Modes

Players navigate a main menu on a **16×2 I2C LCD** using tactile push buttons to select from three distinct modes:

1. **Memory Race (Normal & Hard):** Replicate progressively longer randomized LED sequences across up to 5 rounds (starting at 3 LEDs, up to 10 LEDs) with turn-based scoring and 5-second input timeouts.
2. **Fastest Reaction Test:** Measures raw player reaction time in milliseconds (`ms`) after a randomized delay (1.5–4.0 s) to prevent anticipation, providing tiered performance feedback.
3. **Coordination Test:** Illuminates two distinct LEDs simultaneously; players must press both matching color-coded buttons within a 5-second window to score.

---

## Hardware & Pinout

### Bill of Materials (BOM)
| Component | Qty | Purpose |
| :--- | :---: | :--- |
| Arduino Uno (ATmega328P) | 1 | Main microcontroller & state-machine logic |
| Tactile Push Buttons (Color-Coded) | 8 | 4 buttons per player (Yellow, Green, Red, Blue) |
| LEDs (Y, G, R, B) | 4 | Visual sequence & reaction stimuli |
| Resistors (220 Ω) | 4 | Current limiting for LEDs |
| 16×2 LCD with I2C Module (`0x27`) | 1 | Menu navigation, prompts, and live scores |
| Piezo Buzzer | 1 | Audio feedback for inputs, wins, and errors |
| Toggle Power Switch & Enclosure | 1 | Custom-machined two-player HMI housing |

### Pin Mapping
| Peripheral | Arduino Pin(s) | Notes |
| :--- | :--- | :--- |
| **LEDs (Y, G, R, B)** | `D4, D5, D6, D7` | Output via 220 Ω resistors |
| **Player 1 Buttons** | `D8, D9, D10, D11` | Configured as `INPUT_PULLUP` |
| **Player 2 Buttons** | `D12, D13, A0, A1` | Configured as `INPUT_PULLUP` |
| **Piezo Buzzer** | `D3` | Driven via `tone()` |
| **16×2 I2C LCD** | `A4 (SDA), A5 (SCL)` | I2C address `0x27` |
| **RNG Seed** | `A2` | Floating analog pin for `randomSeed()` |

---

## Software Architecture & Engineering Highlights

* **Finite State Machine (FSM):** Structured around explicit game states (`START_MENU`, `DIFFICULTY_SELECT`, `SHOW_SEQUENCE`, `PLAYER_TURN`, `ROUND_RESULT`, `GAME_OVER`, `FAST_REACT`, `COORD_TEST`) for clean mode switching.
* **Non-Blocking Timing:** Uses `millis()` for reaction-time measurement, 5-second input timeouts, and LCD backlight blinking without freezing button polling.
* **Software Debouncing:** Implements a 50 ms timestamp-based debounce filter across all 8 player buttons to prevent false multi-triggers during rapid presses.
* **True Randomization:** Seeds the pseudo-random number generator using floating noise from `analogRead(A2)` so LED patterns do not repeat across power cycles.

---

## Physical Fabrication & Validation

| Finished Enclosure | Panel Machining & Fit-Check |
| :---: | :---: |
| ![Final Build](images/console_final.jpg) | ![Panel Cutout](images/panel_machining.jpg) |

* **Circuit Verification:** Simulated and verified in Tinkercad prior to physical wiring.
* **Hardware Testing:** Validated over **10+ full cycles per mode** on the physical prototype.
  * **Fastest Reaction Time:** `210 ms` (Mean: `340 ms`)
  * **Memory Mode Accuracy:** `85%` for sequences ≤ 4 steps; `~60%` for 6+ steps.

---

## Getting Started

### Prerequisites
* [Arduino IDE](https://www.arduino.cc/en/software)
* **LiquidCrystal_I2C** library (install via Arduino Library Manager)

### Upload Instructions
1. Clone this repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/reflexx-uh-arduino-game.git
