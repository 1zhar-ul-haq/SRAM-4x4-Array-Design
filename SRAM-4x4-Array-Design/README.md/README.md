# Design and Simulation of a 4×4 SRAM Array using 6T SRAM Cells

A transistor-level design and simulation of a **4×4 Static Random-Access Memory (SRAM) macro-array**, built using conventional 6-transistor (6T) SRAM cells and integrated with a **precharge circuit**, **cross-coupled differential sense amplifier**, and a **2-to-4 row decoder**. The complete design was simulated in **LTspice** to validate read/write functionality, timing behavior, and power performance.

> 📄 Final Year Project — Digital Electronics | Department of Electrical Engineering, Air University, Islamabad

---

## 📌 Overview

SRAM is a core building block of modern high-speed cache memory systems due to its low latency and refresh-free operation. This project implements a complete **16-bit (4×4) SRAM memory subsystem** at the transistor level, covering:

- 🔹 **6T SRAM Cell** — cross-coupled CMOS inverter latch with NMOS access transistors
- 🔹 **Precharge & Equalization Circuit** — biases bit lines to VDD/2 before read operations
- 🔹 **Differential Sense Amplifier** — cross-coupled latch with "X"-crossover layout for fast bit-line resolution
- 🔹 **2-to-4 Row Decoder** — selects one of four memory rows based on a 2-bit address
- 🔹 **Full Transient Simulation** — validated write, precharge, read, and data-retention cycles in LTspice

---

## 🏗️ Architecture

The memory macro is organized as a 4×4 grid (16 bits total), where:
- Cells in the same **row** share a common **Word Line (WL)**
- Cells in the same **column** share a differential pair of **Bit Lines (BL / BL̄)**
- Peripheral circuits (decoder, precharge, sense amps) sit outside the core matrix and handle addressing, biasing, and signal amplification

```
                DATA INPUTS
                    │
   ADDRESS ──▶ 2-to-4  ──▶ WL0, WL1, WL2, WL3
   INPUTS       DECODER
                    │
        ┌───────────┼───────────┬───────────┐
       BC1         BC2         BC3         BC4      (Row 0)
       BC5         BC6         BC7         BC8      (Row 1)
       BC9         BC10        BC11        BC12     (Row 2)
       BC13        BC14        BC15        BC16     (Row 3)
        │           │           │           │
   PRECHARGE + SENSE AMPLIFIER (per column)
        │           │           │           │
                DATA OUTPUTS
```

---

## ⚙️ Design Details

### 6T SRAM Cell
- Two cross-coupled CMOS inverters form a bistable latch (nodes **Q** / **Q̄**)
- Two NMOS access transistors gate the cell to BL / BL̄ under WL control
- Sizing governed by two competing constraints:
  - **Cell Ratio (CR)** > 1.2 → ensures read stability
  - **Pull-up Ratio (PR)** < 0.8 → ensures writeability

### Precharge Circuit
- NMOS-based precharge + equalization network
- Biases BL and BL̄ to mid-supply (~**2.42 V** on a 5 V rail) before each read
- Reduces required voltage swing and speeds up sensing

### Sense Amplifier
- Clocked, cross-coupled CMOS differential latch
- "X"-shaped gate crossover to prevent short-circuit failures
- Activated only after a ~100 mV differential develops on the bit lines, minimizing static power draw

### Row Decoder
- Static combinational 2-to-4 decoder using NAND/inverter logic
- Drives one Word Line high (5 V) per address while holding the other three at 0 V

---

## 🧪 Simulation

**Tool:** LTspice
**Supply Voltage:** 5.0 V
**Transient Window:** 600 ns (write phase: 0–300 ns)
**Test Pattern:** 4-bit word `1101`

| Parameter | Value |
|---|---|
| Precharge Bias Voltage | 2.42 V |
| Read Access Delay | 2.35 ns |
| Write Propagation Delay | 1.12 ns |
| Average Dynamic Power | 1.84 mW |
| Static Leakage Power | 42.6 µW |

**Key Results:**
- ✅ Bit lines correctly equalize to mid-supply during precharge
- ✅ Sense amplifier resolves a ~100 mV differential to full-rail logic levels
- ✅ Internal storage nodes (Q / Q̄) remain latched at 5 V / 0 V even after external write drivers are removed — confirming stable data retention

---

## 📁 Repository Structure

```
SRAM-4x4-Array-Design/
├── README.md
├── schematics/              # 6T cell, precharge, sense amp, decoder circuit diagrams
├── simulation-results/      # LTspice waveform screenshots (precharge, read, write, timing)
├── docs/                    # Full project report (PDF)
└── netlist/                 # LTspice .asc / netlist files
```

---

## 🚀 Future Work

- Migrate to sub-micron / FinFET / GAA CMOS technology nodes
- Apply low-power techniques (MTCMOS sleep transistors, body-biasing)
- Add hierarchical bit lines + column decoder for larger arrays (e.g., 256×256)
- Physical layout with DRC/LVS checks and post-layout parasitic extraction (PEX)
- Integrate ECC (Hamming / SEC-DED) for soft-error protection

---

## 👥 Team

- **Izhar Ul Haq** — 231532
- **Alishba Kanwal** — 231532

**Supervised by:** Engr. Anum Zehra
**Department of Electrical Engineering, Air University, Islamabad**
**Session 2024–2025**

---

## 🛠️ Tools Used

`LTspice` `CMOS/VLSI Design` `SPICE Simulation`

---

## 📄 License

This project was developed as part of an academic course requirement. Feel free to reference or build upon it for educational purposes.
