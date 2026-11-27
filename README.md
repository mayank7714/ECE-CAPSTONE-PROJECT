# ECE-CAPSTONE-PROJECT
# 🔐 Digital Combination Lock (FSM-Based Security System)

![Category](https://img.shields.io/badge/Domain-Digital%20Electronics-blue)
![Simulator](https://img.shields.io/badge/Simulator-Logisim%20%7C%20Tinkercad-green)
![Logic Family](https://img.shields.io/badge/IC%20Family-74LS%20TTL-orange)
![Architecture](https://img.shields.io/badge/Architecture-Mealy%2FMoore%20FSM-purple)
![Difficulty](https://img.shields.io/badge/Difficulty-Medium-yellow)

A hardware-level **Digital Combination Lock** built using combinational comparators and sequential D flip-flops. Users enter a sequential **3–4 symbol binary password** using switches and an `ENTER` clock button. Entering the exact sequence illuminates the **Green LED (Unlocked)**, while any wrong symbol, wrong order, or partial entry immediately illuminates the **Red LED (Error)** and resets the Finite State Machine (FSM) back to the initial locked state.

---

## 📋 Table of Contents
- [Features](#-features)
- [System Architecture & FSM](#-system-architecture--fsm)
- [Boolean Logic Equations](#-boolean-logic-equations)
- [Bill of Materials (Logisim & Hardware)](#-bill-of-materials-logisim--hardware)
- [Repository Structure](#-repository-structure)
- [How to Run in Logisim](#-how-to-run-in-logisim)
- [Verification Test Matrix](#-verification-test-matrix)
- [Hardware Assembly Notes](#-hardware-assembly-notes)
- [Future Enhancements](#-future-enhancements)
- [Contributors](#-contributors)

---

## ✨ Features
- **Sequential Code Verification:** Enforces strict symbol order (`01 → 10 → 11` default preset, expandable to 4 symbols).
- **Reset-on-Error Security:** Any incorrect symbol at any stage clears stored progress (`S0`) and latches the Red Error LED.
- **Synchronous Edge-Triggered Design:** Uses clocked D flip-flops (`74LS74`) so toggling switches before pressing `ENTER` never triggers false errors.
- **Dual Implementation Support:** Can be built using a 4-bit magnitude comparator (`74LS85`) or pure logic gates (`XNOR` + `AND` + `OR` + `NOT`).

---

## 🧠 System Architecture & FSM

### State Diagram
```mermaid
stateDiagram-v2
    [*] --> S0 : RESET / Power On
    S0 --> S1 : Input = 01 (Match)
    S0 --> S0 : Wrong Input [Red LED ON]
    S1 --> S2 : Input = 10 (Match)
    S1 --> S0 : Wrong Input [Red LED ON]
    S2 --> S3 : Input = 11 (Match) [Green LED ON]
    S2 --> S0 : Wrong Input [Red LED ON]
    S3 --> S0 : Press RESET
```

### State Transition Table (Preset Code: `01 → 10 → 11`)

| Current State (`Q1 Q0`) | Status | Expected Symbol (`E1 E0`) | Input = Expected (`Match = 1`) | Input ≠ Expected (`Match = 0`) | Output LED |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **`S0` (`00`)** | Locked / Idle | `01` | `S1` (`01`) | `S0` (`00`) + Error Latch | Both OFF |
| **`S1` (`01`)** | 1st Symbol Matched | `10` | `S2` (`10`) | `S0` (`00`) + Error Latch | Both OFF |
| **`S2` (`10`)** | 2nd Symbol Matched | `11` | `S3` (`11`) | `S0` (`00`) + Error Latch | Both OFF |
| **`S3` (`11`)** | **Unlocked** | — | Remains `S3` until `RESET` | Remains `S3` until `RESET` | **Green LED ON** |

---

## 📐 Boolean Logic Equations

Let `Q1, Q0` be the current state flip-flop outputs, `A, B` be the 2-bit switch inputs, and `E1, E0` be the expected symbol bits:

- **Expected Symbol Decoder:**
  - $E_1 = Q_1 + Q_0$
  - $E_0 = \overline{Q_0}$
- **Equality Comparator:**
  - $\text{Match} = (A \odot E_1) \cdot (B \odot E_0)$
- **Next-State & Error Latch Inputs (Sampled on `ENTER` rising edge):**
  - $D_1 = \text{Match} \cdot E_1$
  - $D_0 = \text{Match} \cdot (Q_1 + E_0)$
  - $D_{\text{err}} = \overline{\text{Match}} \cdot \overline{(Q_1 \cdot Q_0)}$
- **LED Outputs:**
  - $\text{Green LED (Unlocked)} = Q_1 \cdot Q_0$
  - $\text{Red LED (Error)} = Q_{\text{err}}$

---

## 🛠️ Bill of Materials (Logisim & Hardware)

| Component | Hardware IC | Logisim Part | Qty | Function |
| :--- | :--- | :--- | :---: | :--- |
| Dual D Flip-Flop | `74LS74` | `D Flip-Flop` | 2 (3 FFs) | Stores state bits (`Q1`, `Q0`) and error latch (`Q_err`) |
| 4-Bit Comparator *(Opt. A)* | `74LS85` | `Comparator` | 1 | Compares switch input `(A, B)` with expected `(E1, E0)` |
| Quad XOR / XNOR *(Opt. B)* | `74LS86` + `74LS04` | `XNOR Gate` | 2 gates | Bitwise equality check when building gate-only comparator |
| Quad 2-Input AND Gate | `74LS08` | `AND Gate` | 4–5 gates | Computes `Match`, `D1`, `D0`, `Unlock`, and `D_err` |
| Quad 2-Input OR Gate | `74LS32` | `OR Gate` | 2 gates | Computes `E1 = Q1 + Q0` and `(Q1 + E0)` |
| Hex Inverter | `74LS04` | `NOT Gate` | 3 gates | Generates `~Q0`, `~Match`, and `~Unlock` |
| Switches & Push Buttons | 2-bit DIP + 2 Tactile | `Pin` + `Button` | 1 set | Binary code entry (`A`, `B`), `ENTER` clock, and `RESET` |
| Indicators & Passives | Red/Green LEDs + `330Ω` / `10kΩ` | `LED` | 2 LEDs | Visual status indicators and pull-down resistors |

---

## 📂 Repository Structure

```text
digital-combination-lock/
├── circuit/
│   └── digital_combination_lock.circ   # Verified Logisim circuit file
├── docs/
│   ├── Digital_Combination_Lock_Light.pptx
│   └── schematic_diagram.png
└── README.md
```

---

## 🚀 How to Run in Logisim

1. Open **Logisim** (or **Logisim-evolution**).
2. Go to **File → Open** and load `circuit/digital_combination_lock.circ`.
3. Enable simulation via **Simulate → Simulation Enabled** (`Ctrl + E`).
4. Select the **Poke Tool** (hand icon) and click **`RESET`** once to initialize all flip-flops to `0`.
5. Set switches **`A`** and **`B`** to `0` and `1` (`01`), then click **`ENTER`**.
6. Set switches **`A`** and **`B`** to `1` and `0` (`10`), then click **`ENTER`**.
7. Set switches **`A`** and **`B`** to `1` and `1` (`11`), then click **`ENTER`** — the **Green LED** turns ON.

---

## 🧪 Verification Test Matrix

| Test ID | Scenario | Input Sequence | Expected Output |
| :---: | :--- | :---: | :--- |
| **T1** | Valid Password | `01 → 10 → 11` | **Green LED ON** (Unlocked in `S3`) |
| **T2** | Wrong 1st Symbol | `00` | **Red LED ON** (Resets to `S0`) |
| **T3** | Partial Entry Error | `01 → 00` | **Red LED ON** (Resets to `S0`) |
| **T4** | Wrong Final Symbol | `01 → 10 → 00` | **Red LED ON** (Resets to `S0`) |
| **T5** | Wrong Symbol Order | `10 → 01 → 11` | **Red LED ON** (Resets to `S0`) |
| **T6** | Manual Reset | Press `RESET` | All flip-flops clear to `0` (`S0`) |

---

## 🔧 Hardware Assembly Notes
- **Power Supply:** Use a regulated **+5V DC** supply for the `74LS` TTL IC family.
- **Decoupling Capacitors:** Place `100 nF` ceramic capacitors across `Vcc` and `GND` near each IC.
- **Pull-Down Resistors:** Use `10 kΩ` resistors on DIP switches and push buttons so inputs never float.
- **Button Debouncing:** Add an RC debounce network or Schmitt trigger on the `ENTER` button to prevent multiple clock triggers on a single press.

---

## 🔮 Future Enhancements
- Replace 2-bit DIP switches with a **4×4 numeric keypad** and priority encoder (`74LS147`).
- Add a **555-timer buzzer** and attempt counter for lockout after 3 failed tries.
- Drive a **5V relay and solenoid lock** from the Green LED output for physical door control.

---

## 👥 Contributors

| Name | Role |
| :--- | :--- |
| **Harsh Tanwar** | FSM Logic Design, Logisim Simulation & Documentation |
| **Mayank** | Circuit Architecture, Hardware Specs & Testing Verification |

