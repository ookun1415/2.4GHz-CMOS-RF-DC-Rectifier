<div align="center">

# 2.4 GHz Wide-Dynamic-Range CMOS RF-DC Rectifier IC

**Modified Cross-Coupled Differential-Drive (CCDD) Architecture in TSMC 0.18 μm 1P6M CMOS**

[![Process](https://img.shields.io/badge/Process-TSMC%200.18%CE%BCm%201P6M%20CMOS-0ea5e9?style=flat-square)](#key-specifications)
[![Frequency](https://img.shields.io/badge/Frequency-2.4%20GHz%20ISM-10b981?style=flat-square)](#key-specifications)
[![EDA](https://img.shields.io/badge/EDA-Keysight%20ADS%20%7C%20Cadence%20Virtuoso-6366f1?style=flat-square)](#design-flow--methodology)
[![Verification](https://img.shields.io/badge/Signoff-DRC%20%7C%20LVS%20%7C%20Momentum%20EM%20Post--Sim-f97316?style=flat-square)](#layout--em-post-simulation)
[![Chip Area](https://img.shields.io/badge/Die%20Area-0.061%20mm%C2%B2%20(w%2F%20Pads)-475569?style=flat-square)](#layout--em-post-simulation)

**English** | [繁體中文 (Traditional Chinese)](README_zh.md)

</div>

---

## Project Overview

This repository documents the end-to-end RFIC design, full-custom physical layout, and electromagnetic (EM) post-layout verification of a **2.4 GHz CMOS RF-to-DC rectifier IC** for Wireless Power Transfer (WPT) and IoT RF energy harvesting applications.

Conventional Cross-Coupled Differential-Drive (CCDD) rectifiers suffer from severe **reverse leakage current** at moderate-to-high input power levels, sharply degrading their Power Conversion Efficiency (PCE) and narrowing their usable input power dynamic range. To overcome this trade-off while respecting real transistor breakdown limits, this design introduces a **Modified CCDD architecture** combining:
1. **Diode-connected main rectifying PMOS transistors (`MP1`, `MP2`)** to suppress reverse conduction loss.
2. **Parallel auxiliary conduction paths (`MP3`, `MP4`)** to reduce effective on-resistance and recover low-input-power efficiency.
3. **3.3 V thick-oxide I/O RF MOSFET selection** for safe voltage headroom under practical operating power levels.
4. **Systematic ADS Momentum per-trace EM sensitivity debugging** to localize and minimize 2.4 GHz routing parasitics, cutting the primary bottleneck trace loss by **57.7%** and achieving a compact **0.061 mm²** die footprint (including RF/DC pads and dummy metal fill).

> **Project Ownership:** This work originated as a two-member undergraduate capstone project at the Department of Communications Engineering, Feng Chia University (advised by Prof. Chia-Hao Chen), which explored two rectifier architectures (Compensated Cockcroft-Walton and Modified CCDD). **This repository focuses specifically on the Modified CCDD chip that I independently owned from architecture modification and ADS schematic design through Cadence Virtuoso full-custom layout, DRC/LVS signoff, and ADS Momentum EM post-simulation.**

---

## Key Specifications

All results were simulated in **TSMC 0.18 μm 1P6M CMOS** (via TSRI) at **2.4 GHz**. Both the unconstrained peak efficiency and the **breakdown-safe operating point** (evaluated at `Pin = +1 dBm` where output voltage remains within safe device stress limits) are reported transparently.

| Parameter | Pre-Simulation (Schematic) | Post-Simulation (Layout + EM) | Delta / Notes |
| :--- | :---: | :---: | :--- |
| **Process Technology** | TSMC 0.18 μm 1P6M CMOS | TSMC 0.18 μm 1P6M CMOS | 3.3 V RF I/O MOS for reliability |
| **Operating Frequency** | 2.4 GHz | 2.4 GHz | ISM Band |
| **Input Return Loss (`S11`)** | -10.111 dB | **-10.156 dB** | Matched (< -10 dB) |
| **Peak PCE (Unconstrained)** | 55.978% @ +9 dBm | **52.975% @ +9 dBm** | -3.00 percentage points |
| **Safe-Limit PCE (`Pin = +1 dBm`)** | 50.095% | **46.807%** | -3.29 percentage points |
| **Low-Power PCE (`Pin = -10 dBm`)** | 29.568% | **27.453%** | -2.12 percentage points |
| **Safe-Limit Output Voltage (`Vout`)** | 4.240 V @ +1 dBm | **4.099 V @ +1 dBm** | -3.3% drop due to parasitics |
| **Dynamic Range (`PCE > 20%`)** | 29 dB (-13 to +16 dBm) | **28 dB (-12 to +16 dBm)** | Wide operating window |
| **High-Eff. Range (`PCE > 40%`)** | 21 dB (-6 to +15 dBm) | **~18 dB** | Broad flat efficiency plateau |
| **Total Chip Area (incl. Pads)** | — | **245.65 × 249.87 μm²** | **0.0614 mm²**, DRC & LVS Clean |

---

## Design Flow & Methodology

```mermaid
flowchart LR
    A["1. Literature Survey<br/>&amp; Baseline Setup<br/>(ADS 2.4 GHz)"] --> B["2. Topology Innovation<br/>Diode-Conn. MP1/MP2<br/>+ Aux Paths MP3/MP4"]
    B --> C["3. Trade-Off Studies<br/>LC Boosting / Multi-Stage<br/>&amp; Breakdown Analysis"]
    C --> D["4. Full-Custom Layout<br/>Cadence Virtuoso<br/>(45° Routing &amp; Dummy Fill)"]
    D --> E["5. Physical Signoff<br/>DRC &amp; LVS Clean"]
    E --> F["6. Per-Trace EM Debug<br/>ADS Momentum Sensitivity<br/>Ranking &amp; Trace Redesign"]
    F -.->|"Optimize Top Bottleneck<br/>(-1.70% → -0.72%)"| D
    F --> G["7. Full-Chip Post-Sim<br/>52.98% Peak PCE<br/>S11 = -10.16 dB"]
```

- **Circuit & Harmonic Balance Simulation:** Keysight ADS (Pre-simulation, impedance matching, transient `Vout` & breakdown stress verification)
- **Full-Custom Physical Layout & Verification:** Cadence Virtuoso, DRC, LVS
- **Electromagnetic Extraction & Co-Simulation:** Keysight ADS Momentum (individual routing trace parasitic sensitivity ranking + full-layout EM post-simulation)

---

## Circuit Topology & Design Evolution

To balance reverse-leakage suppression against forward conduction loss across a wide input power range, the rectifier was refined across three architectural stages:

![Circuit Topology Evolution](assets/schematic_evolution.png)

1. **Stage 1 — Conventional CCDD (Baseline):** While cross-coupled gate driving lowers the effective threshold voltage at small amplitudes, during the portion of the RF cycle where instantaneous `VRF+ < VDD`, the main PMOS (`MP1`/`MP2`) still satisfies conduction conditions in the reverse direction, causing substantial reverse leakage current from output back to input (`Peak PCE = 19.87%` under the unified testbench).
2. **Stage 2 — Diode-Connected `MP1`/`MP2`:** Reconnecting the gates of `MP1` and `MP2` directly to their drains enforces `VGD = 0`, effectively eliminating reverse channel leakage. Peak efficiency jumps to `62.32%` (@ +13 dBm), but the stricter turn-on requirement degrades efficiency at lower input powers, and high-`Pin` peak points exceed practical transistor breakdown limits (safe operating PCE drops to `44.56%` @ 0 dBm).
3. **Stage 3 — Proposed Modified CCDD (`+MP3`, `MP4`):** Adding parallel auxiliary diode-connected paths (`MP3`, `MP4`) lowers the effective forward resistance and boosts charge transfer at low-to-moderate RF amplitudes. Although the unconstrained peak shifts slightly to `55.98%` (@ +9 dBm), **the practical breakdown-safe efficiency rises to `50.10%` (@ +1 dBm)** and the `PCE > 40%` dynamic range extends by **+3 dB** on the low-power side (`-6 to +15 dBm`).

> **Engineering Trade-Offs Explored (Not Adopted):** I also quantitatively evaluated an **on-chip LC voltage boosting stage** (rejected due to excessive silicon area penalty with marginal efficiency gain) and **10 heterogeneous two-stage cascaded combinations** of Dickson and CCDD topologies (rejected due to inter-stage loading and area/efficiency trade-offs). See the detailed technical deep dive in [**`docs/design-evolution.md`**](docs/design-evolution.md).

---

## Simulation Results & Benchmark

### Pre-Simulation vs. Full-Chip EM Post-Simulation

![Pre-Sim vs Post-Sim Comparison](assets/pre_vs_post_sim.svg)

### Same-Testbench Architecture Comparison (2.4 GHz, 0.18 μm CMOS)

All reference topologies were rebuilt and simulated in the exact same 0.18 μm CMOS PDK environment to ensure an apples-to-apples comparison of the standalone rectifier core:

![Architecture Benchmark](assets/benchmark_comparison.svg)

| Topology (Pre-Sim @ 2.4 GHz) | `S11` (dB) | Peak PCE (%) | Breakdown-Safe Max PCE (%) | `PCE > 40%` Input Span |
| :--- | :---: | :---: | :---: | :---: |
| Conventional CCDD [1] | -10.109 | 19.873 | 19.873 | — (Peak < 20%) |
| Dual-Sided RF-DC Converter [3] | -10.386 | 42.449 | 41.270 | 0 to +6 dBm (**6 dB**) |
| Diode-Connected CCDD (Stage 2) | -10.063 | **62.316** | 44.559 | -3 to +15 dBm (**18 dB**) |
| **Proposed Modified CCDD (+MP3, MP4)** | **-10.041** | 55.978 | **50.095** | **-6 to +15 dBm (21 dB)** |

> **Benchmark Note:** Published literature values reporting 60%–86% PCE typically include co-designed high-Q off-chip/antenna conjugate matching or specialized low-Vt/BCD processes. Re-simulating reference architectures under an identical standalone 0.18 μm CMOS testbench demonstrates that the proposed topology achieves the highest practical breakdown-safe PCE (**+8.8% over Dual-Sided [3]**) and the widest high-efficiency dynamic range (**21 dB**).

---

## Layout & EM Post-Simulation

### Full-Custom Physical Layout (Cadence Virtuoso)

The chip was laid out with strict RF layout discipline: compact floorplanning to minimize interconnect length, symmetric differential routing, **45° chamfered corners** (avoiding 90° bends) to reduce RF discontinuity, isolation spacing between high-frequency signal lines, and foundry-compliant dummy metal density fill.

<table>
  <tr>
    <td align="center" width="46%">
      <img src="assets/layout_core.png" alt="Core Rectifier Layout" height="330" /><br/>
      <b>Rectifier Core Layout</b><br/>
      <sub>Symmetric active transistors &amp; shielded MIM capacitors</sub>
    </td>
    <td align="center" width="54%">
      <img src="assets/layout_full_chip.jpg" alt="Full-Chip Layout with Pads" height="330" /><br/>
      <b>Full-Chip Layout (with RF/DC Pads &amp; Dummy Fill)</b><br/>
      <sub>245.65 μm × 249.87 μm (0.061 mm²) | DRC &amp; LVS Clean</sub>
    </td>
  </tr>
</table>

### ADS Momentum Per-Trace EM Sensitivity Debugging

When the initial full-chip layout routing was extracted with ADS Momentum EM simulation, efficiency at the safe operating point (`Pin = +1 dBm`) dropped by **-4.693 percentage points** (`50.095% → 45.402%`). Instead of blind trial-and-error, I **isolated over 20 individual metal traces** in Momentum and co-simulated each trace with the ideal schematic to rank parasitic sensitivity:

![Per-Trace EM Sensitivity Analysis](assets/em_trace_sensitivity.svg)

- **Root Cause Identified:** The output routing path (`O`) alone accounted for **-1.704%** degradation—more than double any other interconnect—followed by capacitor-to-MOS coupling (`M7_S_C2`, -0.703%), diode-connected internal routing (`M7_B_D`, -0.647%), and the primary RF node (`M0_S_C0_net8`, -0.604%).
- **Targeted Redesign:** Through two layout iterations widening and shortening output trace `O` (final geometry adjusted to minimize parasitic resistance/inductance), its isolated loss dropped from **-1.704% → -1.329% → -0.721%** (**57.7% loss reduction**).
- **Final Post-Sim Convergence:** Combined layout improvements recovered full-chip post-sim PCE to **52.975% Peak** (@ +9 dBm) and **46.807%** (@ +1 dBm), tightening total layout degradation from -4.69% down to **-3.29%** while maintaining `S11 = -10.156 dB` at 2.4 GHz.

For the complete trace-by-trace sensitivity table and RF layout checklist, see [**`docs/layout-em-verification.md`**](docs/layout-em-verification.md).

---

## Future Work & Engineering Reflections

To further bridge this design toward tape-out (MPW) and production readiness, the next engineering milestones would include:
- **PVT Corner & Monte Carlo Verification:** Evaluating sensitivity across `FF/SS/FS/SF` process corners, temperature (`-40°C` to `85°C`), and transistor mismatch to ensure robust `S11` and PCE margins.
- **Full-System Co-Design & On-Chip Matching:** Integrating an on-chip or co-designed PCB impedance matching network with realistic finite-Q inductor models and load-regulation circuitry (e.g., MPPT / storage management).
- **MPW Tape-Out & On-Wafer Measurement:** Submitting via TSRI quarterly 0.18 μm MPW shuttle and characterizing the fabricated die using GSG RF probes, a Vector Network Analyzer (VNA) for `S11`, and an RF signal generator + source meter for `PCE` vs. `Pin` sweeps.

---

## Repository Structure

```text
2.4GHz-CMOS-RF-DC-Rectifier/
├── README.md                        # Project overview & key results (English)
├── README_zh.md                     # Project overview & key results (Traditional Chinese)
├── docs/
│   ├── design-evolution.md          # Deep dive: leakage physics, breakdown limits, LC & 2-stage studies
│   └── layout-em-verification.md    # Deep dive: RF layout rules, DRC/LVS & Momentum EM trace table
├── assets/
│   ├── schematic_evolution.png      # 3-stage circuit topology evolution diagram
│   ├── schematic_proposed_ccdd.png  # Clean schematic of the proposed Modified CCDD rectifier
│   ├── pre_vs_post_sim.svg          # Pre-sim vs. Post-sim PCE & signoff highlights chart
│   ├── benchmark_comparison.svg     # Same-testbench architecture comparison chart
│   ├── em_trace_sensitivity.svg     # Per-trace Momentum EM loss ranking & optimization chart
│   ├── layout_core.png              # Rectifier core layout preview
│   └── layout_full_chip.jpg         # Full-chip layout with pads & dummy metal fill
├── .gitignore                       # Strict safeguard blocking GDS, PDK, Cadence & ADS binaries
└── LICENSE                          # MIT License (documentation & original graphics only)
```

---

## References

1. A. Sasaki, K. Kotani, and T. Ito, *"Differential-Drive CMOS Rectifier for UHF RFIDs with 66% PCE at -12 dBm Input,"* IEEE Asian Solid-State Circuits Conference (A-SSCC), Nov. 2008.
2. M. H. Ouda, W. Khalil, and K. N. Salama, *"Self-Biased Differential Rectifier With Enhanced Dynamic Range for Wireless Powering,"* IEEE Transactions on Circuits and Systems II: Express Briefs (TCAS-II), vol. 64, no. 5, pp. 515–519, May 2017.
3. L. Kadali, S. K. Manumanthu, and S. V. J. Chandra, *"A CMOS RF-to-DC Rectifier with 86% PCE at Input Power of -14 dBm @ 2.4GHz for RF Energy Harvester,"* 4th International Conference on Electrical, Computer and Communication Technologies (ICECCT), 2021.
4. A. S. Almansouri, M. H. Ouda, and K. N. Salama, *"A CMOS RF-to-DC Power Converter With 86% Efficiency and -19.2-dBm Sensitivity,"* IEEE Transactions on Microwave Theory and Techniques (TMTT), vol. 66, no. 5, pp. 2409–2415, May 2018.
5. A. Ghobashy, A. Ashraf, A. H. Hassan, H. Mostafa, and A. M. Soliman, *"Design Optimization Methodology for High-Efficiency RF-to-DC Converters,"* IEEE International Conference on Microelectronics (ICM).

---

## NDA & Foundry Compliance Disclaimer

In strict compliance with TSRI and foundry Non-Disclosure Agreements (NDA), this repository **only** publishes original architectural concepts, simulation metrics, engineering analysis, and sanitized layout overview graphics. **No proprietary PDK device models, SPICE/Spectre netlists, technology design rules, Cadence/ADS project databases, or GDSII mask files are included or distributed.**
