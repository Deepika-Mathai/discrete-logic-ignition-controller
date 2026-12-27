# Hardware-Only Digital Ignition Controller

This hardware-based ignition controller uses standard 74-series logic chips and a 555 timer to verify a 4-bit binary password without relying on microcontrollers or software. Entering the correct sequence arms the system and initiates an automatic countdown to trigger an igniter at zero, while any incorrect input instantly aborts the launch and resets the timer to nine.

---

## Demo

> **[Watch the Hardware Demo Video](media/demo.mp4)**

![Breadboard Prototype](media/breadboard-topview.jpeg)

---

## System Operation

The circuit operates in two linked stages—a **combinational password lock** and a **sequential countdown timer**—using a hardwired 4-bit preset password (`1110`).

| State | Input Code | Armed LED | 7-Segment Display | Igniter LED | Behavior |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Locked / Mismatch** | Any code $\neq$ `1110` (e.g., `1111`) | OFF | Held at `9` | OFF | Countdown is locked and forced to reset. |
| **Armed & Counting** | `1110` | ON | Counts `9` $\rightarrow$ `0` | OFF | Reset lock releases; NE555 ~1 Hz clock drives the 74190 down-counter. |
| **Ignition** | `1110` (at `t = 0`) | ON | `0` | ON | Terminal count triggers the Igniter LED. |
| **Fail-Safe Abort** | Changed from `1110` at any time | OFF | Resets to `9` | OFF | Instant shutdown and hardware reset back to `9`. |

### Key Features
- **100% Discrete Hardware:** Zero microcontrollers, firmware, or software dependencies.
- **Active Fail-Safe:** Breaking or altering the input sequence at any point during countdown or ignition immediately cuts the `Armed` and `Igniter` signals and snaps the counter back to `9`.
- **Regulated Power Rail:** Powered via an `LM7805` voltage regulator to provide a stable `5V` supply across all TTL logic gates.

---

## Bill of Materials (BOM)

| Component | Part / Value | Qty | Role in Circuit | Cost (₹) |
| :--- | :--- | :---: | :--- | :---: |
| Quad 2-Input AND Gate IC | `7408` | 3 | 4-bit combinational password verification (`1110`) | 60 |
| Hex Inverter (NOT Gate IC) | `7404` | 2 | Logic inversion for password matching and control signals | 40 |
| Quad 2-Input OR Gate IC | `7432` | 1 | Combinational lock and reset gating | 20 |
| Presettable Decade Counter | `74190` | 1 | BCD down-counter configured for `9` $\rightarrow$ `0` | 40 |
| BCD-to-7-Segment Driver | `7447` | 1 | Active-low decoder driving the 7-segment display | 30 |
| Timer IC | `NE555` | 1 | Astable multivibrator generating the ~1 Hz clock | 13 |
| Voltage Regulator | `LM7805` | 1 | Regulates input power to a stable 5V rail | 15 |
| 7-Segment Display | Common Anode | 1 | Displays live countdown (`9` to `0`) | 10 |
| Indicator LEDs | Standard 5mm | 2 | Visual indicators for `Armed` and `Igniter` states | 2 |
| LED Current-Limiting Resistors | `1 kΩ` | 2 | Limits current for `Armed` and `Igniter` LEDs | 1 |
| Passive Components Pack | `8× 10 kΩ` (pull-downs), `1× 10 kΩ` (`R1`), `1× 68 kΩ` (`R2`), `1× 10 µF` (`C1`), `1× 10 nF` (`C2`), `7× 330 Ω` (display segments) | 19 | Input pull-downs, NE555 timing & Pin 5 bypass, and 7-segment current limiting | 20 |
| Breadboards | Full-size | 2 | Solderless circuit assembly | 160 |
| Connecting / Jumper Wires | Solid-core / M-M | 1 set | Interconnections and hardwired 5V/GND password inputs | 60 |
| **Total** | | | | **₹471** |

> Downloadable version: [`docs/bom.csv`](docs/bom.csv)

---

## Circuit Design & Calculations

### 1. NE555 Astable Clock (~1 Hz)
With $R_1 = 10\,\text{k}\Omega$, $R_2 = 68\,\text{k}\Omega$, and $C_1 = 10\,\mu\text{F}$ (plus a $10\,\text{nF}$ decoupling capacitor on Pin 5 to stabilize the internal reference voltage):

$$f = \frac{1.44}{(R_1 + 2R_2) \times C_1} = \frac{1.44}{(10\,\text{k}\Omega + 2 \times 68\,\text{k}\Omega) \times 10\,\mu\text{F}} \approx 0.99\,\text{Hz}$$

$$T = 0.693 \times (R_1 + 2R_2) \times C_1 = 0.693 \times 146\,\text{k}\Omega \times 10\,\mu\text{F} \approx 1.01\,\text{s}$$

- **Time HIGH ($T_H$):** $0.693 \times (R_1 + R_2) \times C_1 \approx 0.54\,\text{s}$
- **Time LOW ($T_L$):** $0.693 \times R_2 \times C_1 \approx 0.47\,\text{s}$
- **Duty Cycle:** $\frac{R_1 + R_2}{R_1 + 2R_2} = \frac{78}{146} \approx 53.4\%$

### 2. Resistor Selection Rationale
- **`1 kΩ` for Status LEDs:** With a `5V` supply and a `~2V` LED forward voltage drop, `1 kΩ` limits current to `~3 mA` ($I = \frac{5\text{V} - 2\text{V}}{1000\,\Omega}$), keeping the LED visible without overloading 74-series TTL gate outputs.
- **`330 Ω` per 7-Segment Pin:** Giving each segment its own resistor supplies `~9 mA` per LED die, ensuring uniform brightness whether displaying `1` (2 segments) or `8` (7 segments).
- **`10 kΩ` Pull-Down Resistors:** Prevents floating logic inputs by pulling open lines cleanly to `0V`. When an input jumper is connected to `5V`, the resistor only draws `0.5 mA` ($I = \frac{5\text{V}}{10\,\text{k}\Omega}$), preventing rail sag or wasted power.

---
## Simulation

Before breadboard assembly, the combinational password lock (`1110`) and sequential `74190` countdown logic were verified in **[Digital](https://github.com/hneemann/Digital)** (H. Neemann's digital logic simulator).

- **Simulation File:** [`simulation/ignition-controller.dig`](simulation/ignition-controller.dig)

### 1. Locked / Mismatch State
![Simulation - Locked State](simulation/reset.png)

### 2. Armed & Counting (`1110`)
![Simulation - Armed and Counting](simulation/armed.png)

### 3. Ignition Triggered (`t = 0`)
![Simulation - Ignition State](simulation/ignition.png)

> *Hardware vs. Simulation Note: The Digital simulation uses an ideal clock source to validate the combinational lock, BCD countdown, and instant fail-safe reset. On the physical breadboard, this clock is implemented with the `NE555` astable multivibrator (~1 Hz).*



## Schematics

### Circuit Schematic
![Circuit Schematic](schematics/LCD_schematic.png)

### Block Diagram
![System Block Diagram](schematics/blockdiagram.png)

---

## Hardware Debugging & Lessons Learned

- **Eliminating Mechanical Contact Glitches:** Standard DIP switches initially caused intermittent logic failures due to loose mechanical contact inside worn breadboard spring clips. Replacing the DIP switch with solid-core jumper wires—while keeping the `10 kΩ` pull-down resistors in place—eliminated bounce and floating-pin noise completely.
- **Signal Integrity Verification:** Probing each combinational stage sequentially with a multimeter (`5.0V` solid HIGH / `0.0V` solid LOW) isolated mechanical input faults from gate-level logic errors and verified stable `LM7805` rail regulation under load.

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.