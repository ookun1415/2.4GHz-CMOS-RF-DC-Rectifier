# Circuit Design Evolution & Engineering Trade-Off Analysis

[← Back to Main README](../README.md) | [繁體中文主頁](../README_zh.md)

This document provides the detailed circuit physics, breakdown reliability analysis, and architectural trade-off studies behind the proposed **2.4 GHz Modified Cross-Coupled Differential-Drive (CCDD) CMOS RF-DC Rectifier**.

---

## 1. Root Cause Analysis: Reverse Leakage in Conventional CCDD

In a conventional CCDD rectifier, differential RF inputs (`VRF+`, `VRF-`) actively cross-drive the gates of the NMOS and PMOS rectifying switches. During the positive half-cycle, when the instantaneous input voltage `VRF+` is greater than `VDD`, `MP1` conducts forward current to charge the output load.

However, within the same half-cycle—whenever `VRF+` momentarily drops below the established output DC voltage `VDD` while `VRF-` swings sufficiently negative—the PMOS device `MP1` still satisfies reverse conduction conditions:

$$V_{GD} = V_{G} - V_{D} = V_{RF-} - V_{DD} < V_{thp}$$

$$V_{GS} = V_{G} - V_{S} = V_{RF-} - V_{RF+} < V_{thp}$$

Because a MOSFET channel conducts bidirectionally once inverted, charge stored at `VDD` leaks backward through `MP1` toward the RF input. At moderate-to-high input power levels (where `VDD` grows large), this reverse leakage power loss dominates and causes PCE to collapse sharply—limiting the unified 0.18 μm baseline simulation to only **19.87% peak PCE**.

---

## 2. Three-Stage Architectural Refinement

![Circuit Topology Evolution](../assets/schematic_evolution.png)

### Stage 1 → Stage 2: Diode-Connected Main Rectifiers (`MP1`, `MP2`)
- **Modification:** Reconnect the gates of the main rectifying PMOS transistors (`MP1`, `MP2`) directly to their drains (`VDD` side).
- **Physical Effect:** Under reverse bias (`VRF+ < VDD`), `VGD = 0 V` is guaranteed to remain above the PMOS turn-on threshold (`Vthp < 0`), forcing the channel off and blocking reverse current.
- **Result & New Bottleneck:**
  - Unconstrained peak PCE increases drastically from **19.87% → 62.32%** (at `Pin = +13 dBm`).
  - **Trade-off discovered:** Eliminating cross-coupled gate overdrive increases the effective forward threshold drop (`|Vthp| + Veff`). Consequently, efficiency degrades rapidly at lower input powers (`Pin < 0 dBm`), and when constrained by realistic transistor breakdown limits, the maximum safe efficiency is only **44.56% @ 0 dBm**.

### Stage 2 → Stage 3: Parallel Auxiliary Conduction Paths (`MP3`, `MP4`)
- **Modification:** Introduce auxiliary diode-connected PMOS devices (`MP3`, `MP4`) coupled through dedicated RF input capacitors to form a parallel charging path alongside `MP1` and `MP2`.
- **Physical Effect:**
  - During the forward conduction phase, the auxiliary path acts effectively in parallel with the primary rectifying branch, lowering equivalent forward on-resistance (`Ron,eff`) and boosting output charging current.
  - Because `MP3` and `MP4` are also diode-connected, they inherit strong reverse-leakage suppression at high output voltages.
- **Measured Impact (Pre-Sim @ 2.4 GHz):**
  - **Breakdown-Safe Max PCE:** Improved from **44.56% (@ 0 dBm) → 50.10% (@ +1 dBm)** (**+5.54% gain** in practically usable efficiency).
  - **Low-Power Extension:** `PCE > 40%` dynamic range widened on the low-power edge from `-3 dBm` down to **`-6 dBm`** (total span **21 dB**: `-6 to +15 dBm`).
  - **Low-Power Operating Point (`-10 dBm`):** Achieves **29.57%** (Pre-sim) and **27.45%** (Post-sim).

---

## 3. Device Reliability & Breakdown Voltage Considerations

A common pitfall in academic RF-DC rectifier studies is optimizing solely for peak PCE at very high `Pin` (`+10 to +15 dBm`) where node voltages easily exceed gate-oxide breakdown limits of standard thin-oxide core transistors.

To keep this design tape-out-ready:
1. **3.3 V Thick-Oxide RF I/O Devices:** Standard 1.8 V core transistors experienced excessive over-voltage stress during high-power sweeps. The final rectifier utilizes **3.3 V triple-well RF NMOS** and **3.3 V twin-well RF PMOS** devices for significantly higher voltage tolerance and substrate isolation.
2. **Dual-Point Reporting:** Alongside the unconstrained peak (`+9 dBm`), all design decisions and EM optimization metrics were anchored at **`Pin = +1 dBm`** (`Vout = 4.24 V` Pre-sim / `4.10 V` Post-sim), ensuring every transistor node stays within reliable operating limits.

---

## 4. Engineering Trade-Offs Explored (Evaluated & Rejected)

Before finalizing the single-stage Modified CCDD chip, two major alternative directions were systematically simulated and rejected based on quantitative data:

### 4.1 On-Chip LC Voltage Boosting Stage
- **Concept:** Inserting an LC resonant boosting network ahead of the rectifier (inspired by Ref. [5]) to step up the RF voltage swing seen by the rectifying gates at low input powers.
- **Findings:** In the 0.18 μm CMOS environment at 2.4 GHz, on-chip spiral inductors suffer from limited quality factor (`Q`) and consume enormous silicon area relative to the compact `0.061 mm²` rectifier core. Simulation showed marginal PCE gain at an unacceptable area cost, so the LC boosting stage was removed.

### 4.2 Two-Stage Heterogeneous Cascading Study (10 Combinations)
To investigate whether cascading two rectifier stages (combining conventional Dickson, Modified Dickson, conventional CCDD, and Modified CCDD) could boost either low-power sensitivity or output voltage without sacrificing efficiency, **10 distinct two-stage permutations** were simulated under the same 2.4 GHz 0.18 μm CMOS testbench:

| Stage 1 + Stage 2 Combination | Optimal `Pin` (dBm) | Peak PCE (%) | PCE @ `Pin = 0 dBm` (%) | Engineering Observation |
| :--- | :---: | :---: | :---: | :--- |
| **Dickson + Modified CCDD** | +2.0 | **52.239** | **49.259** | Best 2-stage combo, yet still lower PCE than single-stage Modified CCDD (55.98% peak / ~50% @ 1 dBm) while doubling area and elevating `Vout` stress |
| **Dickson + Modified Dickson** | +3.83 | 40.596 | 40.586 | Flat mid-power curve, moderate peak efficiency |
| **Modified CCDD + Modified Dickson** | +3.0 | 40.240 | 34.528 | Inter-stage impedance mismatch degrades low-`Pin` efficiency |
| **Modified Dickson + Dickson** | +7.3 | 38.448 | 30.400 | Requires higher `Pin` to peak |
| **Modified CCDD + Dickson** | +5.0 | 29.186 | 25.922 | Second-stage Dickson diode drops dominate losses |
| **CCDD + Modified Dickson** | +3.0 | 24.054 | 22.982 | Front-stage reverse leakage caps overall efficiency |
| **Dickson + CCDD** | -11.0 | 17.782 | 6.990 | Narrow low-power peak; severe high-power collapse |
| **Modified Dickson + Modified CCDD** | 0.0 | 14.483 | 14.483 | Severe inter-stage loading & voltage ripple |
| **CCDD + Dickson** | 0.0 | 12.034 | 12.034 | Compounded leakage and threshold losses |
| **Modified Dickson + CCDD** | -2.0 | 5.311 | 5.188 | Worst impedance/loading mismatch |

**Conclusion:** While `Dickson + Modified CCDD` outperformed all other two-stage configurations, a **single-stage Modified CCDD** delivered higher overall efficiency, simpler impedance matching (`S11 < -10 dB`), safer device voltage headroom, and nearly **50% smaller silicon area**. Therefore, the single-stage Modified CCDD was selected for full-custom layout and EM post-simulation signoff.
