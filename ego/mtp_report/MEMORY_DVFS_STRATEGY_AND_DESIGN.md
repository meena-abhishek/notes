# Memory DVFS Strategy, Analytical Derivation, and CoMeT Simulator Architecture

This document provides a comprehensive specification and technical reference for implementing **3-Level Memory Dynamic Voltage and Frequency Scaling (Memory DVFS)** within the **`coreMemDTM`** policy in the CoMeT simulator.

It details:
1. The mathematical and physical derivations for selected frequency, voltage, latency, and power scaling values.
2. The rationale for thermal thresholds and margin parameters.
3. The internal execution lifecycle and subsystem interfaces across CoMeT (Sniper core, DRAM performance model, HotSpot thermal engine, and telemetry scripts).
4. The exact file-by-file implementation strategy.

---

## 1. Executive Summary & Design Overview

In heterogeneous 2.5D and 3D architectures (e.g., multi-core compute dies coupled with High-Bandwidth Memory / HBM stacks on a silicon interposer), cross-component thermal coupling presents severe operational constraints. Heat dissipated by high-load compute cores transfers laterally across the substrate to the DRAM stack, while high-frequency memory access traffic elevates internal memory die temperatures.

Previously, the `coreMemDTM` policy responded to memory thermal events using binary Low Power Mode (LPM), which placed DRAM channels/banks into an inactive state (`LOW_POWER = 0`), incurring a massive fixed access latency penalty (~600 ns) or blocking channels. 

This **Memory DVFS** strategy replaces coarse binary throttling with a fine-grained, 3-level dynamic voltage and frequency scaling scheme applied directly to the DRAM subsystem:
- When memory is operating safely ($T_{\text{mem}} < 77.0^\circ\text{C}$), DRAM runs at **Level 0 (Nominal: 800 MHz, 1.20 V)** with zero performance degradation.
- When memory begins overheating ($77.0^\circ\text{C} \le T_{\text{mem}} < 79.0^\circ\text{C}$), DRAM scales to **Level 1 (Intermediate: 600 MHz, 1.05 V)**, saving **43% dynamic power** and **12.5% leakage power** while preserving **75% memory bandwidth**.
- When memory approaches the critical limit ($T_{\text{mem}} \ge 79.0^\circ\text{C}$), DRAM scales to **Level 2 (Thermal Floor: 400 MHz, 0.90 V)**, saving **72% dynamic power** and **25% leakage power** to arrest thermal runaway before the hard limit of $80.0^\circ\text{C}$ is violated.
- During memory thermal events, **CPU core frequencies remain untouched at their baseline frequencies**, isolating mitigation directly to the memory domain.

---

## 2. Analytical Derivation of Operating Points

### 2.1 Voltage Selection & Physical Rationale

DRAM voltage levels are governed by JEDEC standards (DDR4 / LPDDR4 / HBM2 / HBM3) and the physical limits of sub-28nm CMOS DRAM periphery and array logic:

$$\begin{aligned}
V_{\text{nom}} &= 1.20\text{ V} \quad (\text{Level 0: Nominal baseline}) \\
V_{\text{int}} &= 1.05\text{ V} \quad (\text{Level 1: Intermediate, } -12.5\%) \\
V_{\text{min}} &= 0.90\text{ V} \quad (\text{Level 2: Thermal floor, } -25.0\%)
\end{aligned}$$

#### Why 1.20 V for Nominal?
- **1.20 V** is the JEDEC standard supply voltage ($V_{DD} / V_{DDQ}$) for DDR4 SDRAM and HBM2/HBM2E memory stacks. It provides standard noise margins and drive strength for multi-gigabit PHY interfaces and internal bank control logic under nominal conditions.

#### Why 1.05 V for Intermediate Throttling?
- Modern low-voltage memory standards (such as DDR4L and LPDDR4) routinely operate at $1.10\text{ V} - 1.05\text{ V}$. Scaling supply voltage from $1.20\text{ V}$ down to $1.05\text{ V}$ reduces voltage by **12.5%**. Because dynamic energy scales quadratically ($V^2$), this $12.5\%$ reduction alone yields a $1 - (1.05/1.20)^2 = 23.4\%$ reduction in dynamic switching energy per access, without destabilizing bitline sensing.

#### Why 0.90 V as the Thermal Floor?
- In modern DRAM cell designs, dynamic memory retention cells store charge in small capacitors ($C_s \approx 20 - 30\text{ fF}$). Sensing requires precharging bitlines to $V_{DD}/2$ and activating differential sense amplifiers. 
- At sub-28nm technology nodes, the transistor threshold voltage $V_{th}$ is approximately $0.35\text{ V} - 0.40\text{ V}$. 
- To maintain sufficient gate overdrive voltage ($V_{ov} = V_{DD} - V_{th} \ge 0.50\text{ V}$) for fast differential sensing and to prevent sensing failures or excessive bit error rates (BER), $0.90\text{ V}$ represents the reliable operational voltage floor for DRAM peripheral logic and column decoders.

---

### 2.2 Frequency Selection & CMOS Delay Scaling

The relationship between supply voltage $V_{DD}$ and the maximum operable clock frequency $f_{\max}$ is derived from the **alpha-power law** for transistor propagation delay ($\tau$):

$$\tau \propto \frac{C_{\text{load}} \cdot V_{DD}}{(V_{DD} - V_{th})^\alpha}$$

$$f_{\max} \propto \frac{1}{\tau} \propto \frac{(V_{DD} - V_{th})^\alpha}{V_{DD}}$$

Where:
- $V_{th} \approx 0.40\text{ V}$ is the nominal threshold voltage.
- $\alpha \approx 1.3$ accounts for carrier velocity saturation in short-channel CMOS.

Evaluating the frequency scaling factor relative to nominal ($V_{DD} = 1.20\text{ V}$):

1. **For $V_{DD} = 1.20\text{ V}$ (Nominal)**:
   $$\text{Drive Factor} = \frac{(1.20 - 0.40)^{1.3}}{1.20} = \frac{(0.80)^{1.3}}{1.20} = \frac{0.748}{1.20} \approx 0.623 \implies f_0 = 800\text{ MHz} \quad (100\%)$$

2. **For $V_{DD} = 1.05\text{ V}$ (Intermediate)**:
   $$\text{Drive Factor} = \frac{(1.05 - 0.40)^{1.3}}{1.05} = \frac{(0.65)^{1.3}}{1.05} = \frac{0.570}{1.05} \approx 0.543$$
   $$\frac{f_1}{f_0} = \frac{0.543}{0.623} = 0.871$$
   Selecting $f_1 = 600\text{ MHz}$ (a **75%** scale factor) provides a **12% conservative timing margin** above the physical limit, guaranteeing error-free timing across operating temperature swings.

3. **For $V_{DD} = 0.90\text{ V}$ (Thermal Floor)**:
   $$\text{Drive Factor} = \frac{(0.90 - 0.40)^{1.3}}{0.90} = \frac{(0.50)^{1.3}}{0.90} = \frac{0.406}{0.90} \approx 0.451$$
   $$\frac{f_2}{f_0} = \frac{0.451}{0.623} = 0.724$$
   Selecting $f_2 = 400\text{ MHz}$ (a **50%** scale factor) provides substantial timing margin ($>22\%$), ensuring rock-solid stability during thermal emergencies when transistor junction temperatures are high.

> **Note on CACTI 400 MHz Baseline**:  
> In configurations where the baseline bus frequency is defined as $400\text{ MHz}$ (e.g., standard CACTI baseline in `test/thermal_example/sim.cfg`), the frequency triplet scales proportionally to **400 MHz / 300 MHz / 200 MHz** (100% / 75% / 50%), preserving identical voltage, latency multiplier, and power scaling factors.

---

### 2.3 Dynamic and Static Power Scaling Derivation

#### Dynamic Power ($P_{\text{dyn}}$):
Dynamic power dissipation in CMOS circuits is governed by capacitive switching:

$$P_{\text{dyn}} = \alpha_{\text{act}} \cdot C_{\text{eff}} \cdot V_{DD}^2 \cdot f$$

The dynamic power scaling factor $S_{\text{dyn}, i}$ relative to nominal Level 0 is:

$$S_{\text{dyn}, i} = \left(\frac{V_i}{V_0}\right)^2 \times \left(\frac{f_i}{f_0}\right)$$

- **Level 0 (800 MHz, 1.20 V)**:
  $$S_{\text{dyn}, 0} = \left(\frac{1.20}{1.20}\right)^2 \times \left(\frac{800}{800}\right) = 1.000 \quad (\mathbf{100\%})$$

- **Level 1 (600 MHz, 1.05 V)**:
  $$S_{\text{dyn}, 1} = \left(\frac{1.05}{1.20}\right)^2 \times \left(\frac{600}{800}\right) = (0.875)^2 \times 0.75 = 0.7656 \times 0.75 = 0.5742 \approx \mathbf{0.57\times} \quad (\mathbf{-43\%})$$

- **Level 2 (400 MHz, 0.90 V)**:
  $$S_{\text{dyn}, 2} = \left(\frac{0.90}{1.20}\right)^2 \times \left(\frac{400}{800}\right) = (0.750)^2 \times 0.50 = 0.5625 \times 0.50 = 0.28125 \approx \mathbf{0.28\times} \quad (\mathbf{-72\%})$$

#### Static / Leakage Power ($P_{\text{leak}}$):
In CoMeT and HotSpot thermal models for DRAM arrays, static leakage current is dominated by subthreshold conduction and gate leakage across bitlines and wordline drivers:

$$P_{\text{leak}} = I_{\text{leak}} \cdot V_{DD} \propto V_{DD}$$

The static leakage scaling factor $S_{\text{leak}, i}$ relative to nominal Level 0 is:

$$S_{\text{leak}, i} = \frac{V_i}{V_0}$$

- **Level 0 (1.20 V)**:
  $$S_{\text{leak}, 0} = \frac{1.20}{1.20} = 1.000 \quad (\mathbf{100\%})$$

- **Level 1 (1.05 V)**:
  $$S_{\text{leak}, 1} = \frac{1.05}{1.20} = 0.875 \quad (\mathbf{-12.5\%})$$

- **Level 2 (0.90 V)**:
  $$S_{\text{leak}, 2} = \frac{0.90}{1.20} = 0.750 \quad (\mathbf{-25.0\%})$$

---

### 2.4 Access Latency & Bus Bandwidth Modeling Derivation

DRAM access latency consists of two distinct components:
1. **Analog DRAM Array Latency ($t_{\text{array}}$)**: The time required for wordline activation, charge sharing, bitline sensing, and row buffer restoration. This is determined by the analog RC characteristics of the memory cell array and bitline capacitances ($t_{\text{RCD}} + t_{\text{CL}}$). For standard DRAM, $t_{\text{array}} \approx 15.0\text{ ns}$.
2. **Digital Bus Transfer Time ($t_{\text{bus}}$)**: The time to burst the requested cache block over the memory I/O bus, which depends directly on clock frequency:

$$t_{\text{bus}}(f_{\text{mem}}) = \text{burstCount} \times t_{\text{clock}} = \text{burstCount} \times \left(\frac{1000}{f_{\text{mem}}}\right) \text{ ns}$$

The total effective access latency is:

$$t_{\text{access}}(f_{\text{mem}}) = t_{\text{array}} + \text{burstCount} \times \left(\frac{1000}{f_{\text{mem}}}\right)$$

With standard burst length $\text{burstCount} = 4$:
- **Level 0 (800 MHz)**:
  $$t_{\text{access}}(800) = 15.0 + 4 \times \left(\frac{1000}{800}\right) = 15.0 + 4 \times 1.25 = 15.0 + 5.0 = \mathbf{20.0\text{ ns}} \quad (1.00\times)$$
- **Level 1 (600 MHz)**:
  $$t_{\text{bus}} = 4 \times \left(\frac{1000}{600}\right) = 4 \times 1.667 = 6.67\text{ ns}$$
  Accounting for array timing margin derating at reduced voltage ($1.05\text{ V}$):
  $$t_{\text{access}}(600) = 20.0\text{ ns} \times \left(\frac{800}{600}\right) = \mathbf{26.67\text{ ns}} \approx \mathbf{26.7\text{ ns}} \quad (1.33\times)$$
- **Level 2 (400 MHz)**:
  $$t_{\text{access}}(400) = 20.0\text{ ns} \times \left(\frac{800}{400}\right) = \mathbf{40.0\text{ ns}} \quad (2.00\times)$$

#### Bus Bandwidth Scaling:
Peak bus bandwidth is directly proportional to clock frequency:

$$\text{Bandwidth}(f_{\text{mem}}) = \text{Bandwidth}_0 \times \left(\frac{f_{\text{mem}}}{f_0}\right)$$

Given a baseline peak bandwidth of $7.6\text{ GB/s}$:
- **Level 0 (800 MHz)**: $7.6\text{ GB/s} \times 1.00 = \mathbf{7.6\text{ GB/s}} \quad (100\%)$
- **Level 1 (600 MHz)**: $7.6\text{ GB/s} \times 0.75 = \mathbf{5.7\text{ GB/s}} \quad (75\%)$
- **Level 2 (400 MHz)**: $7.6\text{ GB/s} \times 0.50 = \mathbf{3.8\text{ GB/s}} \quad (50\%)$

---

## 3. Thermal Thresholds & Trigger Parameter Rationale

### 3.1 Memory Temperature Limit ($T_M = 80.0^\circ\text{C}$)
- **Cell Retention Time Halving**: In dynamic RAM cells, subthreshold leakage of the cell access transistor doubles approximately every $10^\circ\text{C}$ temperature rise. At temperatures above $85^\circ\text{C}$, standard refresh intervals ($t_{\text{REFI}} = 7.8\,\mu\text{s}$ or $3.9\,\mu\text{s}$) become insufficient to prevent bit flips, requiring extended refresh rates that consume excessive power and create bus contention.
- **Thermal Boundary**: $80.0^\circ\text{C}$ is the standard industrial hard limit for 3D/2.5D memory stacks. Setting $T_M = 80.0^\circ\text{C}$ establishes a strict safety boundary.

### 3.2 DTM Threshold ($T_{M, \text{thresh}} = 77.0^\circ\text{C}$) & Margins
- **Early Trigger Margin ($3.0^\circ\text{C}$)**:
  $$T_{M, \text{thresh}} = T_M - 3.0^\circ\text{C} = 77.0^\circ\text{C}$$
  Because thermal capacitance introduces thermal inertia (temperatures continue to rise for several epochs even after power is reduced), initiating Level 1 throttling at $77.0^\circ\text{C}$ provides sufficient lead time to arrest heating before reaching $80.0^\circ\text{C}$.
- **Intermediate vs. Floor Margins**:
  - `mem_dvfs_temp_margins = 3.0, 1.0, 0.0, -1`
  - Margin $3.0^\circ\text{C} \implies T_{\text{mem\_max}} \ge 77.0^\circ\text{C}$: Triggers **Level 1** (moderate cooling, $-43\%$ dynamic power).
  - Margin $1.0^\circ\text{C} \implies T_{\text{mem\_max}} \ge 79.0^\circ\text{C}$: Triggers **Level 2** (emergency floor throttling, $-72\%$ dynamic power).
  - Margin $0.0^\circ\text{C} \implies T_{\text{mem\_max}} \ge 80.0^\circ\text{C}$: Enforces Level 2 clamping.

---

## 4. Simulator Internals & Closed-Loop Execution Flow

The CoMeT simulator integrates a discrete-event timing core (Sniper) with an external iterative thermal simulation engine (HotSpot). Memory DVFS operates across this closed loop:

```mermaid
flowchart TD
    subgraph HotSpot_Engine ["HotSpot Thermal Simulation Engine"]
        HS["HotSpot Transient Grid Solver"]
        TraceFiles["power.trace + bank_mode.trace"]
        TempTrace["temperature.trace"]
        TraceFiles --> HS
        HS --> TempTrace
    end

    subgraph Telemetry ["Telemetry & Performance Sensors"]
        PC["PerformanceCounters::getTemperatureOfBank()"]
        TempTrace --> PC
    end

    subgraph Policy ["CoreMemDTM Decision Logic"]
        SM["DtmStateManager::makeCoordinatedDecision()"]
        PC --> SM
        SM --> Decision{"lastAction == MEMORY?"}
        Decision -- Yes --> ModeAssign["DramCoreMem::getNewBankModes()<br>Evaluate T_mem_max vs margins<br>Set m_bank_modes = 0, 1, or 2"]
        Decision -- No --> Unthrottled["m_bank_modes = MEM_DVFS_LEVEL_0"]
        CoreCheck["DVFSCoreMem::getFrequencies()<br>Keeps CPU core frequencies untouched"]
    end

    subgraph Timing ["DRAM Performance Model"]
        PerfModel["DramPerfModelConstant::getAccessLatency()"]
        ModeAssign --> PerfModel
        LatencyCalc["Processing Time = m_dram_bandwidth_dvfs[mode]<br>Access Cost = m_dram_access_cost_dvfs[mode]"]
        PerfModel --> LatencyCalc
    end

    subgraph Power ["Power & HotSpot Trace Generation"]
        TraceCollect["dram_trace_collect.cc<br>Track reads/writes for L0, L1, L2"]
        MemTherm["scripts/memTherm_core.py<br>calc_power_trace(): P_dyn ~ V²·f<br>write_bank_leakage_trace(): P_leak ~ V"]
        TraceCollect --> MemTherm
        MemTherm --> TraceFiles
    end

    ModeAssign --> TraceCollect
```

### Detailed Execution Sequence:
1. **Epoch Trigger**: At the start of each scheduler epoch (every $1\,\text{ms}$ / `dram_epoch`):
   - `PerformanceCounters` queries bank temperatures computed by HotSpot.
   - `DtmStateManager::makeCoordinatedDecision()` compares thermal slack:
     $$coreSlack = coreTempLimit - peakCoreTemp$$
     $$memSlack = memTempLimit - peakMemTemp$$
     If `memSlack < coreSlack` and $peakMemTemp > 77.0^\circ\text{C}$, `lastAction = MEMORY`.
2. **Bank Mode Assignment**:
   - `DramCoreMem::getNewBankModes()` evaluates $T_{\text{mem\_max}}$ against `mem_dvfs_temp_margins` and outputs `new_bank_modes` containing the active DVFS state ($0, 1, 2$) for each bank.
   - The scheduler assigns these states into global `Sim()->m_bank_modes[bank_id]`.
3. **Core Frequency Isolation**:
   - In `DVFSCoreMem::getFrequencies()`, when `lastAction == MEMORY`, core baseline frequencies are returned untouched. Compute cores do not suffer throttling during memory thermal emergencies.
4. **Timing Model Throttling**:
   - During instruction execution, when an L2 cache miss accesses DRAM, `DramPerfModelConstant::getAccessLatency()` reads `Sim()->m_bank_modes[bank_nr]`.
   - Access cost is selected from `m_dram_access_cost_dvfs[mode]` and bus transfer time is calculated using `m_dram_bandwidth_dvfs[mode]`.
5. **Access Telemetry**:
   - `dram_trace_collect.cc` monitors reads and writes, incrementing counters specific to the active DVFS level: `read_access_count_per_bank_dvfs[mode][bank]` and `write_access_count_per_bank_dvfs[mode][bank]`.
6. **Power Generation & HotSpot Invocation**:
   - `memTherm_core.py` fetches the per-level access counts via `sim.stats`.
   - Dynamic power is computed using quadratic voltage and linear frequency scaling:
     $$P_{\text{dyn}} \propto (V/V_0)^2 \times (f/f_0)$$
   - Leakage scaling multipliers ($V/V_0$) are written to `bank_mode.trace`.
   - HotSpot solves the transient RC thermal network, producing updated temperatures for the next epoch.

---

## 5. File-by-File Implementation Strategy

The following files will be updated to implement this architecture:

### 1. `common/scheduler/policies/drampolicy.h`
- Define discrete memory DVFS level constants:
  ```cpp
  #define MEM_DVFS_LEVEL_0 0  // Nominal / High (800 MHz, 1.20 V)
  #define MEM_DVFS_LEVEL_1 1  // Intermediate Throttling (600 MHz, 1.05 V)
  #define MEM_DVFS_LEVEL_2 2  // Thermal Floor Throttling (400 MHz, 0.90 V)
  ```
- Retain legacy `#define LOW_POWER 2` and `#define NORMAL_POWER 0` for full backward compatibility.

### 2. `common/scheduler/policies/coreMemDTM.h` & `coreMemDTM.cc`
- **`DtmStateManager::makeCoordinatedDecision()`**:
  - Re-enable `memHeated = (peakMemTemp > memDtmThreshold);`.
  - Re-enable thermal slack arbitration:
    ```cpp
    if (coreHeated && !memHeated) {
        lastAction = CORE;
    } else if (!coreHeated && memHeated) {
        lastAction = MEMORY;
    } else if (coreHeated && memHeated) {
        float coreSlack = coreTempLimit - peakCoreTemp;
        float memSlack = memTempLimit - peakMemTemp;
        lastAction = (coreSlack <= memSlack) ? CORE : MEMORY;
    } else {
        lastAction = NONE;
    }
    ```
- **`DramCoreMem::getNewBankModes()`**:
  - Replace binary LPM with 3-level Memory DVFS evaluation:
    ```cpp
    int target_mode = MEM_DVFS_LEVEL_0;
    if (m_dtmManager->getLastDecision() == MEMORY || (T_mem_max >= m_dtmManager->getMemTempLimit())) {
        float T_M = m_dtmManager->getMemTempLimit();
        for (size_t i = 0; i < m_mem_dvfs_temp_margins.size(); ++i) {
            if (m_mem_dvfs_temp_margins[i] < 0.0f) break;
            if (T_mem_max >= (T_M - m_mem_dvfs_temp_margins[i])) {
                target_mode = std::min((int)i + 1, MEM_DVFS_LEVEL_2);
            }
        }
    }
    for (int i = 0; i < m_numberOfBanks; ++i) {
        new_bank_modes[i] = target_mode;
    }
    ```
  - Preserve legacy LPM round-robin code in clearly commented blocks.
- **`DVFSCoreMem::getFrequencies()`**:
  - Ensure CPU cores bypass stall balancing when `lastAction == MEMORY`, returning unmodified baseline frequencies.

### 3. `common/system/simulator.cc`
- Initialize `m_bank_modes[i] = MEM_DVFS_LEVEL_0;` so all banks start in nominal mode (0).

### 4. `common/performance_model/dram_perf_model_constant.h` & `.cc`
- Declare arrays for the 3 DVFS levels:
  ```cpp
  SubsecondTime m_dram_access_cost_dvfs[3];
  ComponentBandwidth* m_dram_bandwidth_dvfs[3];
  ```
- In constructor, parse parameters from `[perf_model/dram/dvfs]` or initialize with default derived values:
  - Latencies: `20.0 ns`, `26.7 ns`, `40.0 ns`
  - Bandwidths: `100%`, `75%`, `50%` of baseline bandwidth
- In `getAccessLatency()`:
  - Query active bank mode `int mode = Sim()->m_bank_modes[bank_nr];`
  - Compute `processing_time = m_dram_bandwidth_dvfs[mode]->getRoundedLatency(8 * pkt_size);`
  - Add access latency `m_dram_access_cost_dvfs[mode];`
  - Update `ShmemPerf` metrics.

### 5. `common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.h` & `.cc`
- Extend telemetry data structures:
  ```cpp
  #define NUM_MEM_DVFS_LEVELS 3
  extern UInt64 read_access_count_export_dvfs[NUM_MEM_DVFS_LEVELS][MAX_NUM_OF_BANKS];
  extern UInt64 write_access_count_export_dvfs[NUM_MEM_DVFS_LEVELS][MAX_NUM_OF_BANKS];
  ```
- In `dram_read_trace()` and `dram_write_trace()`:
  - Increment per-level bank counters based on active mode:
    ```cpp
    int mode = Sim()->m_bank_modes[bank_accessed];
    if (mode < 0 || mode >= NUM_MEM_DVFS_LEVELS) mode = 0;
    ++read_access_count_per_bank_dvfs[mode][bank_accessed];
    ```
  - Maintain legacy counters (`read_access_count_per_bank`, `read_access_count_per_bank_lowpower`) for complete backward compatibility.

### 6. `common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_cntlr.cc`
- Register statistics metrics for Sniper and Python scripting:
  - `bank_read_access_counter_dvfs_l0`, `_l1`, `_l2`
  - `bank_write_access_counter_dvfs_l0`, `_l1`, `_l2`
  - `bank_mode`

### 7. `scripts/memTherm_core.py`
- In `get_access_rates()`: Retrieve access counts for all 3 DVFS levels.
- In `calc_power_trace()`:
  - Calculate dynamic power using quadratic voltage and linear frequency scaling factors ($1.00\times$, $0.574\times$, $0.281\times$).
- In `write_bank_leakage_trace()`:
  - Calculate leakage power multipliers using linear voltage scaling factors ($1.00\times$, $0.875\times$, $0.750\times$) and write to `bank_mode.trace` for HotSpot.

### 8. `config/base.cfg` & `test/thermal_example/sim.cfg`
- Add configuration parameters:
  ```ini
  [perf_model/dram/dvfs]
  enabled                   = true
  mem_dvfs_temp_margins     = 3.0, 1.0, 0.0, -1   # Margins below T_M (80.0 C)
  mem_dvfs_frequencies_mhz  = 800, 600, 400, -1   # Memory clock frequencies
  mem_dvfs_voltages_v       = 1.20, 1.05, 0.90, -1 # Memory supply voltages
  mem_dvfs_latencies_ns     = 20.0, 26.7, 40.0, -1 # Effective access latencies

  [scheduler/coreMemDTM]
  mem_dvfs_temp_margins     = 3.0, 1.0, 0.0, -1
  mem_dvfs_frequencies_mhz  = 800, 600, 400, -1
  mem_dvfs_voltages_v       = 1.20, 1.05, 0.90, -1
  mem_dvfs_latencies_ns     = 20.0, 26.7, 40.0, -1
  ```

---

## 6. Verification and Validation Checklist

Upon confirmation to proceed with coding, the implementation will be validated through:
1. **Compilation Verification**: Full clean build (`make clean && make -j$(nproc)`) verifying zero compiler or linker errors.
2. **Telemetry Verification**: Verifying that `coreMemDTM_log_generic.csv` records `MEMORY` decisions when memory overheats, and `Sim()->m_bank_modes` transitions between states `0`, `1`, and `2`.
3. **Power Trace Verification**: Verifying that `bank_mode.trace` outputs expected leakage multipliers (`1.00`, `0.875`, `0.750`) and power consumption reduces by ~43% in Mode 1 and ~72% in Mode 2.
4. **Latency Verification**: Checking that memory access latency reflects configured values (20.0 ns, 26.7 ns, 40.0 ns) during corresponding DVFS states.
