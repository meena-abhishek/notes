# HBM2 4-Level Memory DVFS and Low Power Mode (LPM) Implementation Report

This document presents the complete technical specification, theoretical derivation, simulator implementation, and verification of the **HBM2 4-Level Dynamic Voltage and Frequency Scaling (DVFS) and Low Power Mode (LPM)** strategy integrated into the sniper simulator's `coreMemDTM` thermal management infrastructure.

---

## 1. Executive Summary & Design Overview

### 1.1 Objective
The goal is to implement an autonomous, multi-tiered thermal throttling strategy for High Bandwidth Memory Generation 2 (HBM2) in 2.5D multi-core architectures. The strategy replaces the previous heuristic channel disabling memory DTM inside the coordinated `coreMemDTM` policy with a precise 4-level Memory DVFS scheme plus an emergency Low Power Mode (LPM).

### 1.2 Thermal Boundary Conditions
- **Processor Core Safe Temperature ($T_P$)**: **$80.0^\circ\text{C}$**
- **Processor Core DTM Warning Threshold ($T_C$)**: **$77.0^\circ\text{C}$** ($3.0^\circ\text{C}$ margin below $T_P$)
- **Memory Safe Temperature ($T_M$)**: **$75.0^\circ\text{C}$** *(updated from $80.0^\circ\text{C}$)*
- **Memory DTM Warning Threshold**: **$72.0^\circ\text{C}$** ($3.0^\circ\text{C}$ margin below $T_M$)
- **Coordinated Slack Arbitration**:
  $$\text{Slack}_{\text{core}} = T_P - T_{\text{core\_max}} = 80.0^\circ\text{C} - T_{\text{core\_max}}$$
  $$\text{Slack}_{\text{mem}} = T_M - T_{\text{mem\_max}} = 75.0^\circ\text{C} - T_{\text{mem\_max}}$$
  When memory slack is smaller than core slack ($\text{Slack}_{\text{mem}} < \text{Slack}_{\text{core}}$), the memory subsystem is in greater thermal danger, and **Memory DTM** is actuated.

### 1.3 Operating States Summary
The memory subsystem operates across 5 distinct states: 4 active DVFS operating points (Levels 0–3) and an emergency Low Power Mode (Level 4 / LPM) triggered whenever peak memory temperature reaches or exceeds the safe limit ($T_{\text{mem}} \ge 75.0^\circ\text{C}$).

| Level | State / Mode | Frequency ($f$) | Supply Voltage ($V_{\text{DD}}$) | Channel Bandwidth | Total Bandwidth (16 Ch) | Access Latency | Dynamic Power Scale | Leakage Power Scale | Trigger Condition ($T_{\text{mem}}$) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **0** | **Nominal (Level 0)** | **1600 MHz** | **1.20 V** | **25.6 GB/s** | **409.6 GB/s** | **18.75 ns** (30 cyc) | **1.0000** (100.0%) | **1.0000** (100.0%) | $T_{\text{mem}} < 72.0^\circ\text{C}$ |
| **1** | **DVFS Level 1** | **1400 MHz** | **1.00 V** | **22.4 GB/s** | **358.4 GB/s** | **21.43 ns** (30 cyc) | **0.6076** (60.76%) | **0.8333** (83.33%) | $72.0^\circ\text{C} \le T_{\text{mem}} < 73.0^\circ\text{C}$ |
| **2** | **DVFS Level 2** | **1200 MHz** | **0.80 V** | **19.2 GB/s** | **307.2 GB/s** | **25.00 ns** (30 cyc) | **0.3333** (33.33%) | **0.6667** (66.67%) | $73.0^\circ\text{C} \le T_{\text{mem}} < 74.0^\circ\text{C}$ |
| **3** | **DVFS Level 3** | **1000 MHz** | **0.60 V** | **16.0 GB/s** | **256.0 GB/s** | **30.00 ns** (30 cyc) | **0.1563** (15.63%) | **0.5000** (50.00%) | $74.0^\circ\text{C} \le T_{\text{mem}} < 75.0^\circ\text{C}$ |
| **4** | **LPM (Low Power)** | **1000 MHz** | **0.60 V** | **16.0 GB/s** | **256.0 GB/s** | **600.00 ns** (Wake) | **0.1000** (10.00%) | **0.0100** (1.00%) | **$T_{\text{mem}} \ge 75.0^\circ\text{C}$** |

---

## 2. Mathematical Formulations & Detailed Calculations

### 2.1 Bandwidth Calculations (Per-Channel and Total Stack)
The simulated memory stack models JEDEC HBM2 standard DRAM (`JESD235B`):
- **Stack Interface**: 16 independent channels (each channel provides an independent 128-bit data bus).
- **Total Data Bus Width**: $16 \times 128\text{ bits} = 2048\text{ bits} = 256\text{ Bytes}$.
- **Data Signaling Rate**: Double Data Rate (DDR, 2 transfers per clock cycle).

#### Per-Channel Bandwidth ($\text{BW}_{\text{ch}}$):
$$\text{BW}_{\text{ch}} = f_{\text{MHz}} \times 2 \times \frac{128\text{ bits}}{8\text{ bits/Byte}} \times 10^{-3} = f_{\text{MHz}} \times 32 \times 10^{-3}\text{ GB/s} = 0.032 \times f_{\text{MHz}}\text{ GB/s}$$
- **Level 0 (1600 MHz)**: $\text{BW}_{\text{ch}} = 0.032 \times 1600 = \mathbf{25.60\text{ GB/s}}$
- **Level 1 (1400 MHz)**: $\text{BW}_{\text{ch}} = 0.032 \times 1400 = \mathbf{22.40\text{ GB/s}}$
- **Level 2 (1200 MHz)**: $\text{BW}_{\text{ch}} = 0.032 \times 1200 = \mathbf{19.20\text{ GB/s}}$
- **Level 3 (1000 MHz)**: $\text{BW}_{\text{ch}} = 0.032 \times 1000 = \mathbf{16.00\text{ GB/s}}$
- **Level 4 / LPM (1000 MHz bus)**: $\text{BW}_{\text{ch}} = 0.032 \times 1000 = \mathbf{16.00\text{ GB/s}}$

#### Total Stack Bandwidth ($\text{BW}_{\text{total}}$):
$$\text{BW}_{\text{total}} = 16 \times \text{BW}_{\text{ch}} = 16 \times 0.032 \times f_{\text{MHz}} = 0.512 \times f_{\text{MHz}}\text{ GB/s}$$
- **Level 0 (1600 MHz)**: $\text{BW}_{\text{total}} = 0.512 \times 1600 = \mathbf{409.60\text{ GB/s}}$
- **Level 1 (1400 MHz)**: $\text{BW}_{\text{total}} = 0.512 \times 1400 = \mathbf{358.40\text{ GB/s}}$
- **Level 2 (1200 MHz)**: $\text{BW}_{\text{total}} = 0.512 \times 1200 = \mathbf{307.20\text{ GB/s}}$
- **Level 3 (1000 MHz)**: $\text{BW}_{\text{total}} = 0.512 \times 1000 = \mathbf{256.00\text{ GB/s}}$
- **Level 4 / LPM (1000 MHz bus)**: $\text{BW}_{\text{total}} = 0.512 \times 1000 = \mathbf{256.00\text{ GB/s}}$

---

### 2.2 Access Latency Derivations
The HBM2 timing parameter specifications enforce a constant cycle access latency:
- Fixed memory access latency in clock cycles: $N_{\text{cycles}} = 30\text{ memory cycles}$.
- Clock period at frequency $f_{\text{MHz}}$: $t_{\text{CK}} = \frac{1000}{f_{\text{MHz}}}\text{ ns}$.

The access latency in nanoseconds is:
$$t_{\text{access}}(f) = N_{\text{cycles}} \times t_{\text{CK}} = 30 \times \frac{1000}{f_{\text{MHz}}} = \frac{30000}{f_{\text{MHz}}}\text{ ns}$$

- **Level 0 (1600 MHz)**:
  $$t_{\text{access}} = \frac{30000}{1600} = \mathbf{18.75\text{ ns}}$$
- **Level 1 (1400 MHz)**:
  $$t_{\text{access}} = \frac{30000}{1400} = \frac{150}{7} \approx \mathbf{21.42857\text{ ns}} \approx \mathbf{21.43\text{ ns}}$$
- **Level 2 (1200 MHz)**:
  $$t_{\text{access}} = \frac{30000}{1200} = \mathbf{25.00\text{ ns}}$$
- **Level 3 (1000 MHz)**:
  $$t_{\text{access}} = \frac{30000}{1000} = \mathbf{30.00\text{ ns}}$$
- **Level 4 / LPM**:
  When banks are placed into Low Power Mode, memory arrays are frozen in self-refresh/power-down. Exiting LPM incurs a wake-up penalty:
  $$t_{\text{access\_LPM}} = \mathbf{600.00\text{ ns}}$$

---

### 2.3 Dynamic Power Scaling Derivations ($P_{\text{dyn}} \propto V^2 f$)
Dynamic power dissipated by switching activity in CMOS circuits is governed by:
$$P_{\text{dyn}} = \alpha \cdot C_{\text{eff}} \cdot V^2 \cdot f$$

The dynamic power scaling factor $S_{\text{dyn}}(i)$ relative to nominal Level 0 ($V_0 = 1.2\text{ V}, f_0 = 1600\text{ MHz}$) is:
$$S_{\text{dyn}}(i) = \left(\frac{V_i}{V_0}\right)^2 \times \left(\frac{f_i}{f_0}\right)$$

1. **Level 0 (1.20 V, 1600 MHz)**:
   $$S_{\text{dyn}}(0) = \left(\frac{1.20}{1.20}\right)^2 \times \left(\frac{1600}{1600}\right) = 1.0000 \times 1.0000 = \mathbf{1.0000}\quad (\mathbf{100.00\%})$$
2. **Level 1 (1.00 V, 1400 MHz)**:
   $$S_{\text{dyn}}(1) = \left(\frac{1.00}{1.20}\right)^2 \times \left(\frac{1400}{1600}\right) = \left(\frac{5}{6}\right)^2 \times \frac{7}{8} = \frac{25}{36} \times \frac{7}{8} = \frac{175}{288} \approx \mathbf{0.6076388...} \approx \mathbf{0.6076}\quad (\mathbf{-39.24\%})$$
3. **Level 2 (0.80 V, 1200 MHz)**:
   $$S_{\text{dyn}}(2) = \left(\frac{0.80}{1.20}\right)^2 \times \left(\frac{1200}{1600}\right) = \left(\frac{2}{3}\right)^2 \times \frac{3}{4} = \frac{4}{9} \times \frac{3}{4} = \frac{1}{3} \approx \mathbf{0.3333333...} \approx \mathbf{0.3333}\quad (\mathbf{-66.67\%})$$
4. **Level 3 (0.60 V, 1000 MHz)**:
   $$S_{\text{dyn}}(3) = \left(\frac{0.60}{1.20}\right)^2 \times \left(\frac{1000}{1600}\right) = \left(\frac{1}{2}\right)^2 \times \frac{5}{8} = \frac{1}{4} \times \frac{5}{8} = \frac{5}{32} = \mathbf{0.15625}\quad (\mathbf{-84.38\%})$$
5. **Level 4 / LPM**:
   In LPM, clock trees and internal logic are gated. Under the specified low-power parameters:
   $$S_{\text{dyn}}(4) = \mathbf{0.1000}\quad (\mathbf{-90.00\%})$$

---

### 2.4 Static (Leakage) Power Scaling Derivations ($P_{\text{leak}} \propto V$)
Subthreshold and gate leakage power scales linearly with the applied supply voltage:
$$S_{\text{leak}}(i) = \frac{V_i}{V_0} = \frac{V_i}{1.20\text{ V}}$$

1. **Level 0 (1.20 V)**:
   $$S_{\text{leak}}(0) = \frac{1.20}{1.20} = \mathbf{1.0000}\quad (\mathbf{100.00\%})$$
2. **Level 1 (1.00 V)**:
   $$S_{\text{leak}}(1) = \frac{1.00}{1.20} = \frac{5}{6} \approx \mathbf{0.833333...} \approx \mathbf{0.8333}\quad (\mathbf{-16.67\%})$$
3. **Level 2 (0.80 V)**:
   $$S_{\text{leak}}(2) = \frac{0.80}{1.20} = \frac{2}{3} \approx \mathbf{0.666666...} \approx \mathbf{0.6667}\quad (\mathbf{-33.33\%})$$
4. **Level 3 (0.60 V)**:
   $$S_{\text{leak}}(3) = \frac{0.60}{1.20} = \frac{1}{2} = \mathbf{0.5000}\quad (\mathbf{-50.00\%})$$
5. **Level 4 / LPM**:
   Under LPM, power gating and reverse body biasing reduce leakage power down to 1%:
   $$S_{\text{leak}}(4) = \mathbf{0.0100}\quad (\mathbf{-99.00\%})$$

---

### 2.5 Dynamic Energy Consumed per Access ($E_{\text{access}} \propto V^2$)
Dynamic energy consumed per memory transaction (read/write access) scales quadratically with supply voltage:
$$E_{\text{access}}(i) = E_{\text{nominal}} \times \left(\frac{V_i}{V_0}\right)^2$$

From the simulator's CACTI-3DD calibrated baseline:
- Nominal access energy: $E_{\text{nominal}} = 20.55\text{ nJ}$

Calculating for each operating point:
- **Level 0 (1.20 V)**:
  $$E_{\text{access}}(0) = 20.55 \times \left(\frac{1.20}{1.20}\right)^2 = \mathbf{20.5500\text{ nJ}}$$
- **Level 1 (1.00 V)**:
  $$E_{\text{access}}(1) = 20.55 \times \left(\frac{1.00}{1.20}\right)^2 = 20.55 \times \frac{25}{36} = \frac{513.75}{36} \approx \mathbf{14.2708\text{ nJ}}\quad (\mathbf{-30.56\%})$$
- **Level 2 (0.80 V)**:
  $$E_{\text{access}}(2) = 20.55 \times \left(\frac{0.80}{1.20}\right)^2 = 20.55 \times \frac{4}{9} = \frac{82.2}{9} \approx \mathbf{9.1333\text{ nJ}}\quad (\mathbf{-55.56\%})$$
- **Level 3 (0.60 V)**:
  $$E_{\text{access}}(3) = 20.55 \times \left(\frac{0.60}{1.20}\right)^2 = 20.55 \times \frac{1}{4} = \mathbf{5.1375\text{ nJ}}\quad (\mathbf{-75.00\%})$$
- **Level 4 / LPM**:
  $$E_{\text{access}}(4) = 20.55 \times 0.10 = \mathbf{2.0550\text{ nJ}}\quad (\mathbf{-90.00\%})$$

---

### 2.6 Total Power Dissipated in the HotSpot Thermal Co-Simulator
At every thermal sampling timestep ($\Delta t = 20.0\text{ }\mu\text{s}$), the total power per bank $P_{\text{bank}}$ is computed as:
$$P_{\text{bank}} = P_{\text{dyn}} + P_{\text{leak}} + P_{\text{refresh}}$$

Where:
1. **Dynamic Power ($P_{\text{dyn}}$)**:
   $$P_{\text{dyn}} = \frac{\sum_{l=0}^{4} \left(N_{\text{rd}}(l) \cdot E_{\text{rd}} + N_{\text{wr}}(l) \cdot E_{\text{wr}}\right) \times S_{\text{dyn}}(l)}{\Delta t \times 10^3}\quad [\text{Watts}]$$
   with $\Delta t$ in microseconds ($\mu\text{s}$).
2. **Leakage Power ($P_{\text{leak}}$)**:
   $$P_{\text{leak}} = P_{\text{base\_leak}}(T) \times S_{\text{leak}}(\text{mode})$$
3. **Refresh Power ($P_{\text{refresh}}$)**:
   Based on the JEDEC $t_{\text{REFI}} = 7.8\text{ }\mu\text{s}$ and 8K refresh rows per 64 ms refresh window ($t_{\text{REFW}}$):
   $$N_{\text{ref\_intervals}} = \frac{\Delta t}{t_{\text{REFI}}} = \frac{20.0}{7.8} \approx 2.564\text{ intervals}$$
   $$N_{\text{ref\_rows}} = 2.564 \times 8 = 20.513\text{ rows}$$
   $$E_{\text{ref}} = 20.513 \times 3.55\text{ nJ} \approx 72.82\text{ nJ}$$
   $$P_{\text{refresh}} = \frac{72.82\text{ nJ}}{20.0\text{ }\mu\text{s}} = \mathbf{3.641\text{ mW per bank}}$$

---

## 3. Simulator Execution & Operational Workflow

### 3.1 Architectural Flowchart
```mermaid
flowchart TD
    A["Simulation Epoch (1 ms / 20 us)"] --> B["Gather Peak Core Temp (T_core) & Memory Temp (T_mem)"]
    B --> C{"Check Warning Thresholds<br/>T_core > 77°C or T_mem > 72°C?"}
    C -- "No (Both Cool)" --> D["Decision = NONE<br/>Cores = Nominal (3.6 GHz)<br/>Memory = Level 0 (1600 MHz)"]
    C -- "Only Core Hot" --> E["Decision = CORE<br/>Apply Core DTM (DVFS + Stall Balancing)"]
    C -- "Only Memory Hot" --> F["Decision = MEMORY<br/>Apply Memory DVFS / LPM"]
    C -- "Both Hot" --> G["Compute Thermal Slacks<br/>Core Slack = 80 - T_core<br/>Mem Slack = 75 - T_mem"]
    G --> H{"Mem Slack < Core Slack?"}
    H -- "Yes" --> F
    H -- "No" --> E

    subgraph Memory_DTM_Actuation ["Memory DTM Actuation (DramCoreMem)"]
        F --> I{"Peak Mem Temp T_mem >= 75.0°C?"}
        I -- "Yes (Emergency)" --> J["Level 4 / LPM<br/>All 128 Banks into LPM<br/>Latency = 600 ns<br/>Dyn = 10%, Leak = 1%"]
        I -- "No (DVFS Tier)" --> K{"Evaluate T_mem against margins"}
        K -- "74.0°C <= T_mem < 75.0°C" --> L["Level 3<br/>1000 MHz, 0.60 V<br/>Latency = 30.00 ns<br/>BW = 16.0 GB/s/ch"]
        K -- "73.0°C <= T_mem < 74.0°C" --> M["Level 2<br/>1200 MHz, 0.80 V<br/>Latency = 25.00 ns<br/>BW = 19.2 GB/s/ch"]
        K -- "72.0°C <= T_mem < 73.0°C" --> N["Level 1<br/>1400 MHz, 1.00 V<br/>Latency = 21.43 ns<br/>BW = 22.4 GB/s/ch"]
    end

    J --> O["Update Sim()->m_bank_modes & ComponentBandwidth"]
    L --> O
    M --> O
    N --> O
    O --> P["DramPerfModelConstant: Queue Delay + Bus Latency + Access Latency"]
    P --> Q["memTherm_core.py: HotSpot Thermal Simulation"]
```

### 3.2 Step-by-Step Execution Sequence
1. **Per-Epoch Temperature Sampling**:
   Every scheduler epoch, `DtmStateManager::makeCoordinatedDecision()` compares peak temperatures against thresholds ($T_C = 77.0^\circ\text{C}$ and $T_M = 72.0^\circ\text{C}$).
2. **Slack Arbitration**:
   If both core and memory exceed thresholds, slacks are computed. If memory slack is strictly less than core slack, `lastAction` is assigned to `MEMORY`.
3. **Memory DTM Triggering**:
   In `DramCoreMem::getNewBankModes()`, if `lastAction == MEMORY` or $T_{\text{mem}} \ge 75.0^\circ\text{C}$, `get_mem_dvfs_level()` evaluates the target operating point.
4. **LPM Enforcement**:
   If $T_{\text{mem\_max}} \ge 75.0^\circ\text{C}$, the target level is set to `MEM_DVFS_LEVEL_4` (`MEM_MODE_LPM`), forcing all 128 banks into Low Power Mode with $600.0\text{ ns}$ wake-up latency.
5. **Cycle-Accurate Latency & Queueing**:
   In `DramPerfModelConstant::getAccessLatency()`, `bank_mode` indexes `m_dram_bandwidth_dvfs[bank_mode]` and `m_dram_access_cost_dvfs[bank_mode]`, ensuring cycle-accurate packet processing, queue delays, and bus transfer times.
6. **Thermal Co-Simulation**:
   `scripts/memTherm_core.py` retrieves the discrete access counters for all 5 levels (`stat_rd_dvfs_0` to `4` and `stat_wr_dvfs_0` to `4`), applies $S_{\text{dyn}}$ and $S_{\text{leak}}$, and feeds the power dissipation map into HotSpot.

---

## 4. Summary of Code, Files, and Parameters Changed

### 4.1 C++ Header & Implementation Files

#### 1. [`common/scheduler/policies/drampolicy.h`](file:///home/isagi/tools/common/scheduler/policies/drampolicy.h)
- Defined 5 distinct levels (0..3 DVFS, 4 LPM):
```cpp
#define MEM_DVFS_LEVEL_0 0  // Nominal / Normal (1600 MHz, 1.20 V, 409.6 GB/s total, 25.6 GB/s/ch)
#define MEM_DVFS_LEVEL_1 1  // DVFS Level 1 (1400 MHz, 1.00 V, 358.4 GB/s total, 22.4 GB/s/ch)
#define MEM_DVFS_LEVEL_2 2  // DVFS Level 2 (1200 MHz, 0.80 V, 307.2 GB/s total, 19.2 GB/s/ch)
#define MEM_DVFS_LEVEL_3 3  // DVFS Level 3 (1000 MHz, 0.60 V, 256.0 GB/s total, 16.0 GB/s/ch)
#define MEM_DVFS_LEVEL_4 4  // Low Power Mode (LPM) (Bus 1000 MHz, 600.0 ns wake-up latency, 10% dynamic, 1% leakage)
#define MEM_MODE_LPM     4  // LPM mode index
```

#### 2. [`common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.h`](file:///home/isagi/tools/common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.h)
- Increased number of DVFS/LPM levels from 4 to 5:
```cpp
#define NUM_MEM_DVFS_LEVELS (5)
```

#### 3. [`common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_cntlr.cc`](file:///home/isagi/tools/common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_cntlr.cc)
- Registered stats metrics for Level 4 (LPM) read and write access counters:
```cpp
registerStatsMetric("dram", i, "bank_read_access_counter_dvfs_l4", &read_access_count_export_dvfs[4][i]);
registerStatsMetric("dram", i, "bank_write_access_counter_dvfs_l4", &write_access_count_export_dvfs[4][i]);
```

#### 4. [`common/performance_model/dram_perf_model_constant.h`](file:///home/isagi/tools/common/performance_model/dram_perf_model_constant.h)
- Updated array dimensions for discrete operating points from 4 to 5:
```cpp
SubsecondTime m_dram_access_cost_dvfs[5];
ComponentBandwidth* m_dram_bandwidth_dvfs[5];
```

#### 5. [`common/performance_model/dram_perf_model_constant.cc`](file:///home/isagi/tools/common/performance_model/dram_perf_model_constant.cc)
- Initialized arrays for 5 levels with HBM2 parameters:
  - Frequencies: `{1600.0f, 1400.0f, 1200.0f, 1000.0f, 1000.0f}`
  - Latencies: `{18.75f, 21.43f, 25.00f, 30.00f, 600.00f}`
  - Base per-controller bandwidth: $25.6\text{ GB/s}$ ($409.6\text{ GB/s} / 16$)
- Updated `getAccessLatency()` bounds check:
```cpp
int bank_mode = Sim()->m_bank_modes[bank_nr];
if (bank_mode < 0 || bank_mode >= 5)
   bank_mode = 0;
```

#### 6. [`common/scheduler/policies/coreMemDTM.cc`](file:///home/isagi/tools/common/scheduler/policies/coreMemDTM.cc)
- Updated default temperature margins to `{3.0f, 2.0f, 1.0f, 0.0f, -1.0f}`.
- Implemented `get_mem_dvfs_level()` to evaluate levels 0–3 and level 4 (LPM when $T_{\text{mem}} \ge T_M = 75.0^\circ\text{C}$).
- In `DramCoreMem::getNewBankModes()`, set all banks to the evaluated level whenever memory DTM is active or $T_{\text{mem}} \ge 75.0^\circ\text{C}$.

---

### 4.2 Python Simulation Scripts

#### 1. [`scripts/memTherm_core.py`](file:///home/isagi/tools/scripts/memTherm_core.py)
- Updated stats tracking across all 5 levels (`range(5)`).
- Leakage power scaling map:
```python
leak_scales = {0: 1.0000, 1: 0.8333, 2: 0.6667, 3: 0.5000, 4: 0.0100}
```
- Dynamic power scaling factors:
```python
dyn_scales = [1.0000, 0.6076, 0.3333, 0.15625, 0.1000]
```
- Dynamic energy accumulation loop evaluated across `range(5)`.

#### 2. [`scripts/test_memdvfs_validation.py`](file:///home/isagi/tools/scripts/test_memdvfs_validation.py)
- Unit test suite validating:
  - Coordinated slack arbitration ($T_P = 80^\circ\text{C}, T_M = 75^\circ\text{C}$).
  - Temperature-to-level mapping across all thresholds ($72^\circ\text{C}, 73^\circ\text{C}, 74^\circ\text{C}, 75^\circ\text{C}$).
  - Cycle-accurate access latency ($18.75\text{ ns}, 21.43\text{ ns}, 25.00\text{ ns}, 30.00\text{ ns}, 600.00\text{ ns}$).
  - Channel and total bandwidths ($25.6, 22.4, 19.2, 16.0\text{ GB/s/ch}$; $409.6, 358.4, 307.2, 256.0\text{ GB/s}$ total).
  - Dynamic power, leakage power, and energy per access scaling factors.

---

### 4.3 Simulator Configuration Files

#### 1. [`config/base.cfg`](file:///home/isagi/tools/config/base.cfg)
- Configured:
  - `latency = 18.75`
  - `per_controller_bandwidth = 25.6`
  - `mem_temp_limit = 75.0`
  - `mem_dtm_threshold = 72.0`
  - `core_temp_limit = 80.0`
  - `core_dtm_threshold = 77.0`
- Under `[perf_model/dram/dvfs]` and `[scheduler/coreMemDTM]`:
  - `mem_dvfs_temp_margins = 3.0, 2.0, 1.0, 0.0, -1`
  - `mem_dvfs_frequencies_mhz = 1600, 1400, 1200, 1000, 1000, -1`
  - `mem_dvfs_voltages_v = 1.2, 1.0, 0.8, 0.6, 0.6, -1`
  - `mem_dvfs_latencies_ns = 18.75, 21.43, 25.00, 30.00, 600.0, -1`

#### 2. [`config/gainestown_2_5D_16core_hbm3.cfg`](file:///home/isagi/tools/config/gainestown_2_5D_16core_hbm3.cfg)
- Configured:
  - `latency = 18.75`
  - `per_controller_bandwidth = 25.6`
  - Updated `[perf_model/dram/dvfs]` block to match the 5-level parameters.

---

## 5. Verification & Test Outcomes

1. **Python Validation Suite**:
   ```bash
   python3 scripts/test_memdvfs_validation.py
   ```
   **Output**:
   ```
   Testing Coordinated Slack Arbitration (Core Safe=80C, Mem Safe=75C)...
     -> Passed all slack arbitration test cases.
   Testing HBM2 Memory DVFS + LPM Level Mapping (T_M = 75.0 C)...
     -> Passed all HBM2 Memory DVFS + LPM level mapping test cases.
   Testing HBM2 Bandwidth and Latency Scaling from dvfs_table.png...
     -> Passed all HBM2 bandwidth and latency scaling test cases.
   Testing HBM2 Dynamic and Leakage Power Scaling Factors from dvfs_table.png...
     -> Passed all HBM2 dynamic and leakage power scaling test cases.
   Testing Dynamic Energy per Access scaling across all levels...
     -> Passed all dynamic energy per access scaling test cases.

   ALL HBM2 MEMORY DVFS + LPM VALIDATION TESTS PASSED SUCCESSFULLY!
   ```

2. **C++ Compilation**:
   ```bash
   make -j$(nproc)
   ```
   **Result**: Clean compilation and linking of `lib/libcarbon_sim.a` and `lib/sniper` binary with zero errors.
