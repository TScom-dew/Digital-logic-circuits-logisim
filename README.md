# Digital Logic Design Circuits (Logisim-evolution)

A comprehensive collection of combinational logic circuits, arithmetic units, code converters, and decoder-based designs built and simulated in **Logisim-evolution (v5.1.0)**.

---

## How to Run & Simulate Live
1. Download and install **[Logisim-evolution](https://sourceforge.net/projects/logisimevolution)** (v3.8+ or v5.x).
2. Click the green **`<> Code`** button at the top of this repository and select **Download ZIP**.
3. Extract the downloaded ZIP folder on your computer.
4. Open **Logisim-evolution**, go to **File → Open...**, and select any `.circ` file.
5. Make sure simulation is enabled (**Simulate → Simulation Enabled** or press `Ctrl + E`).
6. Select the **Poke Tool** (hand icon in the top-left toolbar) and click the input pins to toggle `0`s and `1`s in real time.

> **Note:** Several `.circ` files contain multiple subcircuits (different gate-level or block-level implementations of the same circuit). Double-click any subcircuit in the left Explorer panel inside Logisim-evolution to view and test it.

---

## Repository Index

| # | Circuit Name | Logisim File |
|---|---|---|
| 01 | Basic Logic Gates | [`01_Basic_gates.circ`](01_Basic_gates.circ) |
| 02 | Universal & Other Logic Gates | [`02_Other_gates.circ`](02_Other_gates.circ) |
| 03 | Half Adder (Multiple Implementations) | [`03-Half Adder.circ`](03-Half%20Adder.circ) |
| 04 | Full Adder | [`04 - Full Adder.circ`](04%20-%20Full%20Adder.circ) |
| 05 | Half Subtractor | [`05-Half Subtractor.circ`](05-Half%20Subtractor.circ) |
| 06 | Full Subtractor | [`06- Full Subtractor .circ`](06-%20Full%20Subtractor%20.circ) |
| 07 | BCD Adder (Version 01) | [`07_BCD_adder_version_01.circ`](07_BCD_adder_version_01.circ) |
| 08 | BCD Adder (Version 02) | [`08_BCD_adder_version_02.circ`](08_BCD_adder_version_02.circ) |
| 09 | Binary (BCD) to Excess-3 Code Converter | [`09_Binary to Excess-3 code conversionl.circ`](09_Binary%20to%20Excess-3%20code%20conversionl.circ) |
| 10 | Binary to Gray Code Converter | [`10_Binary to Gray Code conversionc.circ`](10_Binary%20to%20Gray%20Code%20conversionc.circ) |
| 11 | Decoder Implementation | [`11-Decoder Implementation.circ`](11-Decoder%20Implementation.circ) |
| 12 | Full Adder using Decoder | [`12-Full Adder using Decoder circuit.circ`](12-Full%20Adder%20using%20Decoder%20circuit.circ) |
| 13 | BCD to 7-Segment Display Project | [`BCD to 7 segment display project.circ`](BCD%20to%207%20segment%20display%20project.circ) |

---

## Circuit Previews

### 01. Basic Logic Gates
* **File:** `01_Basic_gates.circ`
* **Description:** Implementation and truth-table verification of AND, OR, and NOT gates.
![Basic Logic Gates](screenshots/01_Basic_gates.png)

---

### 02. Universal & Other Logic Gates
* **File:** `02_Other_gates.circ`
* **Description:** Implementation of NAND, NOR, XOR, and XNOR gates.
![Other Logic Gates](screenshots/02_Other_gates.png)

---

### 03. Half Adder
* **File:** `03-Half Adder.circ`
* **Description:** 1-bit Half Adder implemented using both the built-in Arithmetic block and basic logic gates across subcircuits.
![Half Adder - main](screenshots/03_Half_adder__main.png)
![Half Adder - Implementation 1](screenshots/03_Half_adder_im01.png)
![Half Adder - Implementation 2](screenshots/03_Half_Adder_im02.png)

---

### 04. Full Adder
* **File:** `04 - Full Adder.circ`
* **Description:** 1-bit Full Adder computing `Sum` and `Carry-Out` from three 1-bit inputs (`A`, `B`, `Cin`).
![Full Adder - main](screenshots/04_Full_Adder__main.png)
![Full Adder - Implementation 1](screenshots/04_FULL_adder_im01.png)
![Full Adder - Implementation 2](screenshots/04_Full_Adder_im02.png)

---

### 05. Half Subtractor
* **File:** `05-Half Subtractor.circ`
* **Description:** 1-bit Half Subtractor computing `Difference` and `Borrow`.
![Half Subtractor - main](screenshots/05_Half_Subtractor__main.png)
![Half Subtractor - Implementation 1](screenshots/05_Half_subtractor_im01.png)
![Half Subtractor - Implementation 2](screenshots/05_Half_subtractor_im02.png)

---

### 06. Full Subtractor
* **File:** `06- Full Subtractor .circ`
* **Description:** 1-bit Full Subtractor handling `A - B - Bin` to produce `Difference` and `Borrow-Out`.
![Full Subtractor - main](screenshots/06_Full_Sub__main.png)
![Full Subtractor - Implementation 1](screenshots/06_Full_sutractor_im01.png)
![Full Subtractor - Implementation 2](screenshots/06_Full_subtractor_im02.png)


---

### 07. BCD Adder (Version 01)
* **File:** `07_BCD_adder_version_01.circ`
* **Description:** 4-bit BCD Adder with correction logic (`+6` / `0110`) when the binary sum exceeds `9` (`1001`).
![BCD Adder v1](screenshots/07_BCD_Adder_version_01.png)

---

### 08. BCD Adder (Version 02)
* **File:** `08_BCD_adder_version_02.circ`
* **Description:** Alternative structural implementation of the 4-bit BCD Adder.
![BCD Adder v2](screenshots/08_BCD_adder_veresin_02.png)

---

### 09. Binary (BCD) to Excess-3 Code Converter
* **File:** `09_Binary to Excess-3 code conversionl.circ`
* **Description:** Converts a 4-bit BCD input into its self-complementing Excess-3 equivalent using both simplified K-map gate logic and a 4-bit Adder.
![Binary to Excess-3-main](screenshots/09_Binary_to_Excess-3_code.png)
![Binary to Excess-3 implementation](screenshots/09_Binary_to_excess-3_main_impl..png)

---

### 10. Binary to Gray Code Converter
* **File:** `10_Binary to Gray Code conversionc.circ`
* **Description:** 4-bit Binary to Gray code converter built using cascaded XOR gates.
![Binary to Gray Code - main](screenshots/10_Binary_to_gray_code.png)
![Binary to Gray Code - implementation](screenshots/10_Binary_to_gray_code_main_impl.png)

---

### 11. Decoder Implementation
* **File:** `11-Decoder Implementation.circ`
* **Description:** Combinational decoder circuit mapping $n$-bit binary inputs to $2^n$ active output lines.
![Decoder Implementation](screenshots/11_Decoder_impl.png)

---

### 12. Full Adder using Decoder
* **File:** `12-Full Adder using Decoder circuit.circ`
* **Description:** Realization of a 1-bit Full Adder using a 3-to-8 line decoder and OR gates for minterm summation (`Sum = Σm(1,2,4,7)`, `Cout = Σm(3,5,6,7)`).
![Full Adder using Decoder](screenshots/12_Full_adder_impl_using_Decoder.png)

---

### 13. BCD to 7-Segment Display Project
* **File:** `BCD to 7 segment display project.circ`
* **Description:** Drives a 7-segment LED display (`a`–`g`) to render decimal digits `0`–`9` from 4-bit BCD inputs.
![BCD to 7-Segment Display](screenshots/13_BCD_to_seven_segment.png)


---

---

## Tools & Environment
* **Simulation Software:** [Logisim-evolution](https://sourceforge.net/projects/logisimevolution) (`v5.1.0`)
* **Topics Covered:** Combinational Logic, Arithmetic Circuits, Code Converters, Decoders & Display Drivers

---

## Feedback & Contributions
If you spot any improvements, alternative gate optimizations, or issues while simulating these circuits, feel free to open an **Issue** or submit a **Pull Request**.

---

## Author
* **GitHub:** [TScom-dew](https://github.com/TScom-dew)
* **LinkedIn:** [Ashlok Kumar](https://www.linkedin.com/in/ashlokkumar-dev)

*If you found these circuits helpful for your Digital Logic Design coursework, consider giving this repository a ⭐!*

