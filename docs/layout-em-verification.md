# Full-Custom Layout & ADS Momentum EM Post-Simulation Analysis

[← Back to Main README](../README.md) | [繁體中文主頁](../README_zh.md)

At **2.4 GHz**, interconnect metal resistance, parasitic capacitance to substrate, and mutual inductive coupling can severely degrade RF-DC rectifier efficiency and detune input impedance matching (`S11`). This document details the **Cadence Virtuoso** physical layout strategy, **DRC/LVS** signoff, and the **Keysight ADS Momentum per-trace EM sensitivity debugging** methodology used to close the gap between schematic pre-simulation and full-chip post-simulation.

---

## 1. RF Physical Layout Principles (Cadence Virtuoso)

The rectifier was implemented as a full-custom layout in **TSMC 0.18 μm 1P6M CMOS** with a total die footprint of **245.65 μm × 249.874 μm (`0.0614 mm²`)** including RF/DC probe pads and foundry density fill.

Key RF layout guidelines applied:
- **Compact, Symmetric Floorplanning:** Differential NMOS/PMOS pairs and shielded MIM coupling capacitors are placed symmetrically around the central axis to balance parasitic capacitances across `RF+` and `RF-` paths and minimize wire length.
- **45° Chamfered Routing (No 90° Bends):** Where directional changes are unavoidable on high-frequency nets, 45° obtuse-angle bends replace sharp 90° corners to reduce local electric-field crowding and high-frequency impedance discontinuities.
- **High-Frequency Signal Isolation:** Adequate spacing is maintained between adjacent RF paths (`RF+`, `RF-`, internal coupling nodes) to suppress crosstalk and unwanted parasitic coupling.
- **Device Isolation & Shielding:** Triple-well NMOS and twin-well PMOS guard rings plus shielded MIM capacitor structures are utilized to mitigate substrate noise and loss at 2.4 GHz.
- **Foundry Density Compliance:** Automated/structured dummy metal fill surrounds the active core and pad ring to satisfy metal density DRC rules without disturbing sensitive RF routing zones.
- **Physical Signoff:** Both **DRC (Design Rule Check)** and **LVS (Layout Versus Schematic)** passed cleanly prior to EM extraction.

<table>
  <tr>
    <td align="center" width="46%">
      <img src="../assets/layout_core.png" alt="Core Rectifier Layout" height="320" /><br/>
      <b>Rectifier Core Layout</b>
    </td>
    <td align="center" width="54%">
      <img src="../assets/layout_full_chip.jpg" alt="Full-Chip Layout" height="320" /><br/>
      <b>Full-Chip Layout with Pads &amp; Dummy Metal</b>
    </td>
  </tr>
</table>

---

## 2. Per-Trace EM Sensitivity Debugging Methodology

### The Problem
When the initial full layout (all routing metals combined) was extracted via **ADS Momentum** and co-simulated with the active devices, the PCE at the breakdown-safe operating point (`Pin = +1 dBm`) dropped sharply by **-4.693 percentage points** (`50.095% → 45.402%`), and peak PCE fell from `55.978%` down to `51.624%`.

### Divide-and-Conquer Diagnostic Approach
Instead of guessing which wire caused the loss, I adopted a **single-trace EM isolation methodology**:
1. Extract an individual Momentum EM model for each metal interconnect in the layout.
2. Insert **only one trace's EM model at a time** into the ideal schematic testbench.
3. Measure the exact degradation (`ΔPCE` at `Pin = +1 dBm` against the `50.095%` baseline), peak PCE shift, and `S11` detuning at `2.4 GHz`.
4. Rank all interconnects by parasitic impact and iteratively redesign the top bottlenecks.

![ADS Momentum Per-Trace EM Sensitivity](../assets/em_trace_sensitivity.svg)

---

## 3. Complete Per-Trace EM Simulation Results

All single-trace metrics below were evaluated at **2.4 GHz** against the ideal pre-simulation baseline (`S11 = -10.111 dB`, `PCE @ +1 dBm = 50.095%`, `Peak PCE = 55.978% @ +9 dBm`):

| Rank | Trace Identifier | Functional Role | `PCE @ +1 dBm` (%) | `ΔPCE @ +1 dBm` (%) | `Peak PCE` (%) | `S11 @ 2.4 GHz` (dB) | Engineering Takeaway |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| — | *Ideal Baseline* | *Pre-Sim Schematic* | *50.095* | *0.000* | *55.978* | *-10.111* | *Reference benchmark* |
| **1** | **`O` (Initial)** | **Output bus routing** | **48.392** | **-1.704** | **54.461** | -10.119 | **Primary bottleneck (> 36% of total initial loss)** |
| — | `O` (Rev. 1) | Output routing redesign #1 | 48.766 | -1.329 | 54.800 | -10.111 | +0.375% recovered |
| — | **`O` (Rev. 2 Final)** | **Output routing redesign #2** | **49.374** | **-0.721** | **55.335** | -10.114 | **+0.983% recovered (57.7% loss cut on this trace!)** |
| **2** | **`M7_S_C2`** | **Cap-to-MOS RF coupling** | 49.393 | **-0.703** | 55.222 | **-9.607** | **Strongest `S11` detuning (+0.50 dB shift)** |
| **3** | **`M7_B_D`** | **Diode-connected interconnect** | 49.449 | **-0.647** | 54.932 | -10.105 | Significant peak PCE drop (-1.05%) |
| **4** | **`M0_S_C0_net8`** | **Primary RF switching node** | 49.492 | **-0.604** | 55.359 | **-9.886** | **Noticeable `S11` detuning (+0.23 dB shift)** |
| 5 | `M1_G_B` | Internal gate-bulk route | 49.886 | -0.210 | 55.692 | -10.116 | Moderate parasitic impact |
| 6 | `M3_D_B` | Internal drain-bulk route | 49.908 | -0.188 | 55.710 | -10.112 | Minor impact |
| 7 | `M9_B_G` / `M8_B_G` / `M3_G_B` | Auxiliary gate-bulk ties | 49.969 | -0.127 | 55.967 | -10.112 | Well-controlled local interconnects |
| 8 | `M8_B_D` | Auxiliary drain-bulk tie | 49.987 | -0.109 | 55.983 | -10.113 | Minimal impact |
| 9 | `M9_B_D` | Auxiliary drain-bulk tie | 49.998 | -0.098 | 55.994 | -10.112 | Minimal impact |
| 10 | `M2_B_G` | Lower NMOS gate-bulk tie | 50.018 | -0.078 | 55.912 | -10.120 | Minimal impact |
| 11 | `RF+` | Input positive feed | 50.024 | -0.072 | 55.982 | -10.126 | Short top-metal feed minimizes loss |
| 12 | `C0_C2_GND` | Capacitor ground return | 50.037 | -0.059 | 55.962 | -10.148 | Negligible loss |
| 13 | `GND` | Main ground bus | 50.061 | -0.035 | 55.958 | -10.130 | Solid low-impedance ground plane |
| 14 | `M2_C3_GND` | Local ground return | 50.081 | -0.015 | 55.967 | -10.112 | Negligible loss |
| 15 | `M0_B_D` / `M0_D_C0_GND` / `M2_B_D` / `C3_C4_GND` | Short local ties | 50.092–50.095 | -0.001 to -0.003 | 55.977–55.978 | -10.111 | Virtually lossless |
| — | `C3_C4_RF-` / `RF-` | Negative RF feed | 50.120–50.121 | +0.024 to +0.025 | 56.032–56.070 | -10.064 | Slight beneficial inductive matching shift |

---

## 4. Key RFIC Engineering Insights

1. **Pareto Principle in RF Routing Parasitics:** Out of 20+ interconnects, **just 4 traces (`O`, `M7_S_C2`, `M7_B_D`, `M0_S_C0_net8`) accounted for the overwhelming majority of post-layout degradation**. Profiling traces individually prevented wasted layout effort on negligible nets (`< 0.1%` impact).
2. **Distinguishing Loss Bottlenecks vs. Impedance-Detuning Nodes:**
   - The output trace `O` caused the largest efficiency drop (`-1.704%`) while leaving `S11` nearly untouched (`-10.119 dB`), confirming it was primarily a **series resistive / output loading loss**—fixed effectively by widening and reshaping the output metal (`-1.704% → -0.721%`).
   - Conversely, `M7_S_C2` and `M0_S_C0_net8` directly shifted `S11` above `-10 dB` (`-9.607 dB` and `-9.886 dB`), identifying them as **impedance-sensitive RF nodes** whose parasitic capacitance/inductance directly interacts with the 2.4 GHz input matching network.
3. **Final Post-Sim Signoff Summary:**

| Verification Stage | `S11 @ 2.4 GHz` | `PCE @ -10 dBm` | `PCE @ +1 dBm` (Safe) | `Peak PCE` | `Vout @ +1 dBm` |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Pre-Simulation (Ideal)** | -10.111 dB | 29.568% | 50.095% | 55.978% (@ +9 dBm) | 4.240 V |
| **Initial Full-Layout EM (Unoptimized)** | -10.009 dB | 26.554% | 45.402% (-4.69%) | 51.624% (@ +10 dBm) | — |
| **Final Optimized Full-Chip Post-Sim** | **-10.156 dB** | **27.453%** | **46.807% (-3.29%)** | **52.975% (@ +9 dBm)** | **4.099 V** |
