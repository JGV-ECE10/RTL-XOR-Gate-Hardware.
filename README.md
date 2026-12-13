# 2-Input XOR Gate Using Resistor-Transistor Logic (RTL)

A discrete hardware implementation of a **2-input Exclusive-OR (XOR) logic gate** built using NPN Bipolar Junction Transistors (BJTs) and resistors in a **Resistor-Transistor Logic (RTL)** configuration, complete with stage-by-stage LED indicators.
## Breadboard Implementation
![XOR gate built with 2N2222 transistors on a breadboard](xor-gate-breadboard.jpg)
## 🎥 Video Demonstration
Watch the live hardware demonstration and LED state transitions on YouTube:
👉 **[RTL XOR Gate Working Video](https://youtu.be/1rlEDeCTHp0?si=za5K3JUYV-8E2RD_)**

---

## 🛠️ Circuit Architecture & Working
1. **AND Stage (Blue LED):** Two series-connected NPN transistors form a NAND gate, followed by a single-transistor NOT inverter. The **Blue LED** turns ON only when `A = 1` and `B = 1`.
2. **NOR Stage (Yellow LED):** Two parallel-connected NPN transistors share a 1 kΩ pull-up resistor. The **Yellow LED** turns ON only when `A = 0` and `B = 0`.
3. **Final Output Stage (Green LED):** Combines the intermediate logic states using two series transistors to produce the final XOR output (`Y = A ⊕ B`).

---

## 📊 Truth Table

| Input A | Input B | Blue LED (AND) | Yellow LED (NOR) | Green LED (XOR Output) |
| :---: | :---: | :---: | :---: | :---: |
| 0 | 0 | OFF (0) | ON (1) | **OFF (0)** |
| 0 | 1 | OFF (0) | OFF (0) | **ON (1)** |
| 1 | 0 | OFF (0) | OFF (0) | **ON (1)** |
| 1 | 1 | ON (1) | OFF (0) | **OFF (0)** |

---

## 💡 Educational Note: From RTL to TTL and CMOS
* **Initial Learning Foundation:** RTL is no longer used in modern commercial chips due to high power consumption and slower switching speeds, making it purely an **initial educational tool** to understand transistor-level switching.
* **Evolution Path (RTL → TTL → CMOS):** Digital logic evolved from RTL to **TTL (Transistor-Transistor Logic)**—which uses a completely different multi-emitter current-steering structure—and finally to **CMOS (Complementary MOS)**.
* **Structural Similarity with CMOS:** Unlike TTL, **RTL and CMOS share the exact same fundamental switching topology**. The series (NAND) and parallel (NOR) transistor arrangements used in RTL directly mirror the NMOS pull-down networks in modern CMOS standard cells. Mastering RTL makes understanding CMOS cell design effortless.

---

## 📄 Full Documentation
Download or view the complete schematic and technical report in [RTL_XOR_Gate_Project_Documentation.pdf](./RTL_XOR_Gate_Project_Documentation.pdf).
