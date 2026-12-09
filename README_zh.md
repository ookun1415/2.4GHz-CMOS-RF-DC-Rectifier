<div align="center">

# 2.4 GHz 寬動態範圍 CMOS RF-DC 轉換晶片電路設計

**基於 TSMC 0.18 μm 1P6M CMOS 製程之改良交叉耦合整流器（Modified CCDD）**

[![製程](https://img.shields.io/badge/Process-TSMC%200.18%CE%BCm%201P6M%20CMOS-0ea5e9?style=flat-square)](#關鍵效能規格)
[![操作頻率](https://img.shields.io/badge/Frequency-2.4%20GHz%20ISM-10b981?style=flat-square)](#關鍵效能規格)
[![EDA 工具](https://img.shields.io/badge/EDA-Keysight%20ADS%20%7C%20Cadence%20Virtuoso-6366f1?style=flat-square)](#設計流程與工具鏈)
[![驗證流程](https://img.shields.io/badge/Signoff-DRC%20%7C%20LVS%20%7C%20Momentum%20EM%20Post--Sim-f97316?style=flat-square)](#晶片佈局與-em-後模擬驗證)
[![晶片面積](https://img.shields.io/badge/Die%20Area-0.061%20mm%C2%B2%20(含%20PAD)-475569?style=flat-square)](#晶片佈局與-em-後模擬驗證)

[English](README.md) | **繁體中文 (Traditional Chinese)**

</div>

---

## 專案簡介

本專案記錄一顆應用於 **2.4 GHz 無線電力傳輸（WPT）與物聯網射頻能量收集（RF Energy Harvesting）** 之 CMOS RF-DC 轉換晶片之完整設計歷程，涵蓋文獻基準建立、電路架構改良、元件耐壓可靠度評估、全客製化晶片佈局（Full-Custom Layout）及電磁場後模擬（EM Post-Simulation）除錯。

傳統交叉耦合差分驅動（Cross-Coupled Differential-Drive, CCDD）整流器在中高輸入功率下容易產生嚴重的**逆向漏電流（Reverse Leakage Current）**，導致功率轉換效率（PCE）驟降且操作動態範圍偏窄。為在真實元件耐壓限制下同時兼顧高效率與寬操作範圍，本設計提出 **Modified CCDD 改良架構**：
1. **主整流 PMOS（`MP1`、`MP2`）改採二極體接法（Diode-Connected）**：強制消除逆向導通通道，大幅抑制高功率漏電流。
2. **新增並聯輔助導通路徑（`MP3`、`MP4`）**：降低等效正向導通電阻，顯著拉升低至中輸入功率區間的轉換效率與輸出電壓。
3. **3.3 V 厚氧化層 I/O RF 電晶體選用與耐壓分析**：區分無限制理論峰值與安全耐壓操作點，確保設計貼近實際下線可靠度。
4. **ADS Momentum 逐線 EM 寄生靈敏度除錯**：對佈局中逾 20 條關鍵金屬繞線進行單線 EM 損耗量化排序，將最大瓶頸走線損耗削減 **57.7%**，最終於 **0.061 mm²**（含 PAD 與 Dummy Metal）面積內實現高收斂度的 Post-sim 效能。

> **專案分工說明（Ownership）：** 本研究源於逢甲大學通訊工程學系雙人大學專題（指導教授：陳家豪 教授），團隊共設計 Cockcroft-Walton 補償架構與改良 CCDD 兩顆電路。**本 GitHub 專案完整記錄由本人獨立負責之 Modified CCDD 晶片端到端開發流程**，包含架構發想與迭代、ADS 電路模擬、Cadence Virtuoso 全客製佈局、DRC/LVS 驗證以及 ADS Momentum EM Post-sim 最佳化。

---

## 關鍵效能規格

所有數據皆於 **TSMC 0.18 μm 1P6M CMOS** 製程（TSRI 環境）、操作頻率 **2.4 GHz** 下模擬取得。為展現工程嚴謹度，下表同時列出無限制峰值效率與**考量元件耐壓後之安全操作點（`Pin = +1 dBm`）**結果：

| 效能指標 | Pre-Simulation（電路前模擬） | Post-Simulation（佈局 + EM 後模擬） | 落差 / 備註 |
| :--- | :---: | :---: | :--- |
| **使用製程** | TSMC 0.18 μm 1P6M CMOS | TSMC 0.18 μm 1P6M CMOS | 採用 3.3 V RF I/O 元件提升耐壓 |
| **操作頻率** | 2.4 GHz | 2.4 GHz | ISM 免執照頻段 |
| **輸入反射係數 (`S11`)** | -10.111 dB | **-10.156 dB** | 符合輸入匹配條件 (< -10 dB) |
| **最高轉換效率（Peak PCE）** | 55.978% @ +9 dBm | **52.975% @ +9 dBm** | 僅下降 3.00 個百分點 |
| **耐壓安全點效率（`Pin = +1 dBm`）** | 50.095% | **46.807%** | 僅下降 3.29 個百分點 |
| **低功率效率（`Pin = -10 dBm`）** | 29.568% | **27.453%** | 僅下降 2.12 個百分點 |
| **耐壓安全點輸出電壓（`Vout`）** | 4.240 V @ +1 dBm | **4.099 V @ +1 dBm** | 寄生損耗造成約 3.3% 壓降 |
| **輸入功率動態範圍（`PCE > 20%`）** | 29 dB (-13 ~ +16 dBm) | **28 dB (-12 ~ +16 dBm)** | 寬廣操作區間 |
| **高效率操作範圍（`PCE > 40%`）** | 21 dB (-6 ~ +15 dBm) | **約 18 dB** | 平坦寬頻效率高原 |
| **晶片總面積（含 PAD）** | — | **245.65 × 249.87 μm²** | **0.0614 mm²**，DRC & LVS 通過 |

---

## 設計流程與工具鏈

```mermaid
flowchart LR
    A["1. 文獻調研與<br/>同製程基準建立<br/>(ADS 2.4 GHz)"] --> B["2. 電路架構改良<br/>二極體接法 MP1/MP2<br/>+ 輔助路徑 MP3/MP4"]
    B --> C["3. 工程取捨驗證<br/>LC 升壓 / 二階串接<br/>與元件耐壓分析"]
    C --> D["4. 全客製晶片佈局<br/>Cadence Virtuoso<br/>(45° 鈍角走線 / Dummy)"]
    D --> E["5. 實體佈局簽核<br/>DRC &amp; LVS 通過"]
    E --> F["6. 逐線 EM 寄生除錯<br/>ADS Momentum 靈敏度<br/>排序與瓶頸走線重繪"]
    F -.->|"針對最大瓶頸迭代<br/>(-1.70% → -0.72%)"| D
    F --> G["7. 全晶片 Post-Sim<br/>52.98% Peak PCE<br/>S11 = -10.16 dB"]
```

- **電路設計與諧波平衡模擬（HB / Pre-sim）：** Keysight ADS（輸入匹配、`S11`、轉換效率掃描、暫態輸出電壓與耐壓評估）
- **全客製佈局與實體簽核：** Cadence Virtuoso、DRC、LVS
- **電磁場寄生萃取與協同模擬（EM Post-sim）：** Keysight ADS Momentum（單線寄生敏感度分析 + 全佈局 EM 後模擬）

---

## 電路架構與三階段演進

為了解決「抑制逆向漏電」與「維持低功率高導通效率」的根本權衡，架構歷經三個關鍵階段演進：

![電路架構三階段演進](assets/schematic_evolution.png)

1. **第一階段 — 傳統 CCDD（基準架構）：** 交叉耦合驅動雖能降低低振幅時的等效臨界電壓，但在正半週期內當瞬時輸入電壓 `VRF+ < VDD` 時，主整流管 `MP1`/`MP2` 仍會滿足逆向導通條件，使能量自輸出端倒流回輸入端（同基準模擬 Peak PCE 僅 `19.87%`）。
2. **第二階段 — `MP1`/`MP2` 改為二極體接法：** 將主整流電晶體之 Gate 改接至 Drain，使逆向偏壓下 `VGD = 0` 而強制關閉逆向通道。最高效率躍升至 `62.32%`（@ +13 dBm），但因導通門檻變嚴苛，低輸入功率效率下滑明顯，且考量電晶體耐壓後，實際可用安全效率僅 `44.56%`（@ 0 dBm）。
3. **第三階段 — 最終改良架構（加入 `MP3`、`MP4` 輔助路徑）：** 透過並聯額外二極體接法電晶體 `MP3`、`MP4` 提供第二條導通路徑，降低等效正向導通電阻並提升輸出充電電流。雖無限制理論峰值略降至 `55.98%`（@ +9 dBm），但**在元件耐壓安全區內之最高效率反而提升至 `50.10%`（@ +1 dBm）**，並將 `PCE > 40%` 區間往低功率端額外拓寬 **+3 dB**（`-6 ~ +15 dBm`，總寬度達 **21 dB**）。

> **深入工程取捨分析（未採用方案）：** 專題期間亦量化評估了**片上 LC 升壓電路**（實測效率增益不顯著且晶片面積過大而捨棄）以及 **10 種 Dickson 與 CCDD 異質二階串接組合**（分析各級負載效應與面積代價）。完整物理推導與數據表請見 [**`docs/design-evolution.md`**](docs/design-evolution.md)。

---

## 模擬結果與架構效能比較

### Pre-Simulation 與全晶片 EM Post-Simulation 對比

![Pre-Sim 與 Post-Sim 比較](assets/pre_vs_post_sim.svg)

### 同製程基準下之架構效能比較（2.4 GHz, 0.18 μm CMOS）

為確保公平比較，所有參考架構皆於相同 0.18 μm CMOS 製程與獨立整流核心條件下重新建置模擬：

![架構效能基準比較](assets/benchmark_comparison.svg)

| 電路架構（2.4 GHz Pre-Sim） | `S11` (dB) | 最高 PCE (%) | 耐壓安全範圍內最高 PCE (%) | `PCE > 40%` 輸入功率範圍 |
| :--- | :---: | :---: | :---: | :---: |
| 傳統交叉耦合 CCDD [1] | -10.109 | 19.873 | 19.873 | —（峰值 < 20%） |
| 雙面 RF-DC 轉換器 [3] | -10.386 | 42.449 | 41.270 | 0 ~ +6 dBm (**6 dB**) |
| 二極體接法 CCDD（第二階段） | -10.063 | **62.316** | 44.559 | -3 ~ +15 dBm (**18 dB**) |
| **本設計改良架構（+MP3, MP4）** | **-10.041** | 55.978 | **50.095** | **-6 ~ +15 dBm (21 dB)** |

> **基準比較說明：** 部分文獻呈現 60%–86% 之極高轉換效率，通常包含天線端/高 Q 值外部匹配網路與整機系統協同優化，或使用特殊低臨界電壓製程。於相同 0.18 μm CMOS 獨立整流核心基準下，本設計在**耐壓安全可用效率（較雙面架構 [3] 提升 +8.8%）**與**高效率動態範圍（21 dB）**皆展現最佳綜合表現。

---

## 晶片佈局與 EM 後模擬驗證

### Cadence Virtuoso 全客製佈局

佈局階段嚴格落實高頻 RFIC 設計準則：緊湊化元件擺放以縮短高頻走線、維持差分路徑對稱、**以 45° 鈍角取代 90° 直角轉折**降低高頻不連續性、確保高頻訊號線間距隔離以抑制耦合干擾，並完成符合製程規則的 Dummy Metal 密度填充。

<table>
  <tr>
    <td align="center" width="46%">
      <img src="assets/layout_core.png" alt="核心整流器佈局圖" height="330" /><br/>
      <b>核心整流器佈局（Core Layout）</b><br/>
      <sub>對稱電晶體排列與屏蔽式 MIM 電容</sub>
    </td>
    <td align="center" width="54%">
      <img src="assets/layout_full_chip.jpg" alt="完整晶片佈局圖" height="330" /><br/>
      <b>完整晶片佈局（含 RF/DC PAD 與 Dummy Metal）</b><br/>
      <sub>245.65 μm × 249.87 μm（0.061 mm²）| DRC &amp; LVS 通過</sub>
    </td>
  </tr>
</table>

### ADS Momentum 逐線 EM 寄生靈敏度分析與除錯

初版全佈局導入 ADS Momentum EM 模擬後，於耐壓安全操作點（`Pin = +1 dBm`）之轉換效率大幅衰退 **-4.693 個百分點**（`50.095% → 45.402%`）。為了系統性定位問題而非盲目試錯，我將佈局中 **20 餘條關鍵金屬走線逐一獨立萃取 EM 模型**並接回理想電路模擬，建立完整的走線損耗排序：

![ADS Momentum 逐線 EM 寄生分析](assets/em_trace_sensitivity.svg)

- **精準抓出最大瓶頸：** 單獨一條輸出端繞線 `O` 即造成 **-1.704%** 的效率衰減，是其他單一走線的兩倍以上；其次依序為電容至電晶體路徑 `M7_S_C2`（-0.703%）、二極體接法內部互連 `M7_B_D`（-0.647%）與主高頻節點 `M0_S_C0_net8`（-0.604%）。
- **針對性佈局重繪：** 針對輸出走線 `O` 進行兩輪幾何優化（加寬金屬線寬並縮短路徑以降低寄生電阻與電感），其單線損耗由 **-1.704% → -1.329% → -0.721%**，單一瓶頸損耗大幅降低 **57.7%**。
- **全晶片後模擬收斂：** 完成關鍵繞線調整與全晶片整合後，最終含 PAD 之 Post-sim Peak PCE 回升至 **52.975%**（@ +9 dBm）、耐壓操作點回升至 **46.807%**（@ +1 dBm，總落差從 -4.69% 收斂至 **-3.29%**），同時輸入匹配穩定維持 `S11 = -10.156 dB` @ 2.4 GHz。

完整逐線 EM 實驗數據表與佈局檢查清單請見 [**`docs/layout-em-verification.md`**](docs/layout-em-verification.md)。

---

## 未來展望與工程反思

若進一步推進至多專案晶片（MPW）下線與量產驗證，後續關鍵工作規劃如下：
- **PVT Corner 與 Monte Carlo 驗證：** 涵蓋 `FF/SS/FS/SF` 製程角、溫度（`-40°C` ~ `85°C`）與元件失配分析，確認匹配頻點與效率餘裕。
- **系統級協同設計與負載管理：** 評估有限 Q 值片上/板級匹配網路損耗，並整合後級最大功率點追蹤（MPPT）或穩壓儲能電路。
- **MPW 下線與晶圓探針量測：** 透過 TSRI 季度 0.18 μm MPW 下線製造，並以 GSG 射頻探針台、向量網路分析儀（VNA）量測 `S11`，結合射頻訊號源與電表完成實測 `PCE–Pin` 曲線驗證。

---

## 專案目錄結構

```text
2.4GHz-CMOS-RF-DC-Rectifier/
├── README.md                        # 英文核心展示主頁
├── README_zh.md                     # 繁體中文完整展示頁
├── docs/
│   ├── design-evolution.md          # 深度技術筆記：漏電物理、耐壓考量、LC 升壓與二階串接比較
│   └── layout-em-verification.md    # 深度技術筆記：RF 佈局準則、DRC/LVS 與逐線 Momentum EM 數據表
├── assets/
│   ├── schematic_evolution.png      # 三階段電路架構演進總圖
│   ├── schematic_proposed_ccdd.png  # 最終改良 CCDD 電路架構圖
│   ├── pre_vs_post_sim.svg          # Pre-sim 與 Post-sim 效能對比圖
│   ├── benchmark_comparison.svg     # 同製程基準架構比較圖
│   ├── em_trace_sensitivity.svg     # 逐線 EM 寄生損耗排序與優化成果圖
│   ├── layout_core.png              # 核心整流器佈局圖
│   └── layout_full_chip.jpg         # 含 PAD 與 Dummy Fill 之完整晶片佈局圖
├── .gitignore                       # 嚴格阻擋 GDS、PDK、Cadence 與 ADS 專有檔案誤傳
└── LICENSE                          # MIT 授權（僅涵蓋文件與自製圖表）
```

---

## 參考文獻

1. A. Sasaki, K. Kotani, and T. Ito, *"Differential-Drive CMOS Rectifier for UHF RFIDs with 66% PCE at -12 dBm Input,"* IEEE Asian Solid-State Circuits Conference (A-SSCC), Nov. 2008.
2. M. H. Ouda, W. Khalil, and K. N. Salama, *"Self-Biased Differential Rectifier With Enhanced Dynamic Range for Wireless Powering,"* IEEE Transactions on Circuits and Systems II: Express Briefs (TCAS-II), vol. 64, no. 5, pp. 515–519, May 2017.
3. L. Kadali, S. K. Manumanthu, and S. V. J. Chandra, *"A CMOS RF-to-DC Rectifier with 86% PCE at Input Power of -14 dBm @ 2.4GHz for RF Energy Harvester,"* 4th International Conference on Electrical, Computer and Communication Technologies (ICECCT), 2021.
4. A. S. Almansouri, M. H. Ouda, and K. N. Salama, *"A CMOS RF-to-DC Power Converter With 86% Efficiency and -19.2-dBm Sensitivity,"* IEEE Transactions on Microwave Theory and Techniques (TMTT), vol. 66, no. 5, pp. 2409–2415, May 2018.
5. A. Ghobashy, A. Ashraf, A. H. Hassan, H. Mostafa, and A. M. Soliman, *"Design Optimization Methodology for High-Efficiency RF-to-DC Converters,"* IEEE International Conference on Microelectronics (ICM).

---

## NDA 與晶圓代工合規聲明

本專案嚴格遵守 TSRI 及晶圓代工廠之保密協議（NDA）。本倉庫**僅**公開原創電路架構概念、模擬效能指標、工程分析筆記與去敏化佈局總覽圖，**絕不包含或散布任何 PDK 元件模型、SPICE/Spectre 網表、製程設計規則（Design Rules）、Cadence/ADS 專案資料庫或 GDSII 遮罩檔案**。
