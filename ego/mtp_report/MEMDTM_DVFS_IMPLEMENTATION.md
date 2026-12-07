# Implementation of DVFS for MemDTM in CoreMemDTM Policy

This document provides a comprehensive report of the dynamic voltage and frequency scaling (DVFS) mechanism implemented for the **Memory Dynamic Thermal Management (MemDTM)** component within the **`coreMemDTM`** policy in the CoMeT simulator.

---

## 1. Executive Summary & Design Overview

In 2.5D/3D heterogeneous architectures with high-bandwidth memory (HBM) integrated on an interposer alongside multi-core compute dies, cross-component thermal coupling creates severe thermal challenges. When memory heats up, high computational load and cache line request traffic from compute cores exacerbate memory temperatures.

Previously, the `coreMemDTM` policy responded to memory thermal emergencies (`lastDecision == MEMORY`) exclusively by transitioning DRAM banks/channels into Low Power Mode (LPM), while CPU core frequencies remained unadjusted.

This implementation extends `coreMemDTM` to dynamically apply **multi-level core DVFS during MemDTM activation**:
1. **Multi-Level DVFS Mitigation**: When peak memory temperature ($T_{\text{mem\_max}}$) breaches configured threshold margins, compute cores are dynamically scaled across 3 discrete Voltage/Frequency (V/F) operating levels.
2. **Backward-Compatible & Non-Destructive**: All previous code has been preserved (with disabled blocks kept as clearly marked comments).
3. **Coordinated Multi-Scheduler Support**: Implemented seamlessly across both `SchedulerOpenSimple` and `SchedulerCFSLiteRuntime`.
4. **Configurable Parameters**: Configured via `[scheduler/coreMemDTM]` with defensive built-in fallbacks.

---

## 2. Voltage, Frequency, and Temperature Trigger Levels

### 2.1 Voltage-Frequency Formulation
In CoMeT (derived from `scripts/energystats.py` and `scripts/memTherm_core.py` for technology nodes $\le 22\text{ nm}$), operating voltage $V$ scales with frequency $f$ according to:

$$V(f) = 0.6 + \left(\frac{f}{f_{\max}}\right) \times 0.8 \text{ V}$$

Where:
- $f_{\max} = 4000\text{ MHz}$ (4.0 GHz)
- $f_{\min} = 1000\text{ MHz}$ (1.0 GHz)
- $T_M = \text{mem\_temp\_limit} = 80.0^\circ\text{C}$
- $T_{M, \text{thresh}} = \text{mem\_dtm\_threshold} = 77.0^\circ\text{C}$
- $\text{Threshold}_i = T_M - \text{margin}_i$

---

### 2.2 DVFS Levels Table

| Operating State | Level | Memory Trigger Temp ($T_{\text{mem\_max}}$) | Thermal Margin below $T_M$ | Target Core Freq ($f$) | Target Core Voltage ($V$) | Action Description |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Normal / Baseline** | — | $T_{\text{mem}} < 78.0^\circ\text{C}$ | $> 2.0^\circ\text{C}$ | **4.0 GHz** (4000 MHz) | **1.40 V** | Unthrottled operation at baseline frequency. |
| **MemDTM DVFS Level 1** | **1** | **$T_{\text{mem}} \ge 78.0^\circ\text{C}$** | $\le 2.0^\circ\text{C}$ | **3.0 GHz** (3000 MHz) | **1.20 V** | Moderate throttling: $-1.0\text{ GHz}, -0.20\text{ V}$. Reduces core heat dissipation and memory traffic. |
| **MemDTM DVFS Level 2** | **2** | **$T_{\text{mem}} \ge 79.0^\circ\text{C}$** | $\le 1.0^\circ\text{C}$ | **2.0 GHz** (2000 MHz) | **1.00 V** | Aggressive throttling: $-2.0\text{ GHz}, -0.40\text{ V}$. Halves clock rate to arrest memory temperature rise. |
| **MemDTM DVFS Level 3** | **3** | **$T_{\text{mem}} \ge 80.0^\circ\text{C}$** | $\le 0.0^\circ\text{C}$ | **1.0 GHz** (1000 MHz) | **0.80 V** | Emergency floor throttling: Clamps all cores to $f_{\min}$ ($1.0\text{ GHz}, 0.80\text{ V}$) to prevent thermal violation. |

> **Note on Activation Condition**: MemDTM DVFS is triggered when `m_dtmManager->getLastDecision() == MEMORY` (coordinated arbitration selected memory as having less thermal slack than core) or when $T_{\text{mem\_max}} \ge T_M$ (emergency memory limit breached).

---

## 3. Configuration & Parameter Changes

Parameters added under `[scheduler/coreMemDTM]` in [`config/base.cfg`](file:///home/reze/tools/CoMeT/config/base.cfg) and [`test/thermal_example/sim.cfg`](file:///home/reze/tools/CoMeT/test/thermal_example/sim.cfg):

| Parameter | Type | Value | Unit | Description |
| :--- | :--- | :--- | :--- | :--- |
| `mem_dvfs_temp_margins` | Array of float | `2.0, 1.0, 0.0, -1` | °C | Thermal margins below $T_M$ triggering DVFS levels 1, 2, and 3. `-1` is sentinel. |
| `mem_dvfs_frequencies_ghz` | Array of float | `3.0, 2.0, 1.0, -1` | GHz | Target frequencies in GHz for corresponding DVFS levels (3000, 2000, 1000 MHz). |

### Base Configuration Snippet (`config/base.cfg`):
```ini
[scheduler/coreMemDTM]
# Coarse-Grained DVFS: Defines frequency based on temp margin from T_P
dvfs_temp_margins = 4.0, 1.5, 1.0, -1
dvfs_frequencies_ghz = 3.6, 3.0, 2.4, 1.8, -1
# Fine-Grained Stall Balancing: Defines how many cores (S) to stall
sb_temp_thresholds_c = 2.0, 1.0, -1
sb_stall_counts_s = 1, 2, 3, -1
alpha = 1
beta = 1
k_interval = 10
# Memory DTM: Defines how many channels (L) to put in LPM
temp_thresholds_m = 2.0, 1.0, 0.5, 0.0, -1
channel_counts_l = 1, 2, 5, 16, -1
# Memory DTM DVFS: Defines core frequency scaling levels when applying memDTM
# based on peak memory temperature margin from mem_temp_limit (T_M = 80.0 C)
# Level 1: T_mem >= 78.0 C (margin 2.0 C below T_M) -> 3.0 GHz, 1.20 V
# Level 2: T_mem >= 79.0 C (margin 1.0 C below T_M) -> 2.0 GHz, 1.00 V
# Level 3: T_mem >= 80.0 C (margin 0.0 C below T_M) -> 1.0 GHz, 0.80 V
mem_dvfs_temp_margins = 2.0, 1.0, 0.0, -1
mem_dvfs_frequencies_ghz = 3.0, 2.0, 1.0, -1
core_temp_limit = 80.0
core_dtm_threshold = 77.0
mem_temp_limit = 80.0
mem_dtm_threshold = 77.0
log_file_name = coreMemDTM_log_generic.csv
```

---

## 4. Architectural Control Flow

```mermaid
flowchart TD
    Start([DVFSCoreMem::getFrequencies]) --> Step1[1. Gather Core & Memory Temps: T_core_max, T_mem_max]
    Step1 --> CheckK{isKthEpoch OR !initialized?}
    CheckK -- Yes --> Baseline[Update Core Baselines via get_baseline_frequency]
    Baseline --> Coord[makeCoordinatedDecision T_core_max, T_mem_max]
    Coord --> Step3[Load Baseline Frequencies into final_frequencies]
    CheckK -- No --> Step3

    Step3 --> EmergCore{T_core_max >= coreTempLimit?}
    EmergCore -- Yes --> SetMin[EMERGENCY: Force all cores to minFrequency]
    SetMin --> ReturnFreq([Return final_frequencies])

    EmergCore -- No --> CheckMemDTM{lastDecision == MEMORY OR T_mem_max >= memTempLimit?}
    CheckMemDTM -- Yes --> EvalLevel[Evaluate get_mem_dvfs_frequency T_mem_max, T_M]
    EvalLevel --> Level1{T_mem >= 80.0 C?}
    Level1 -- Yes --> Freq3[Level 3: Scale to 1.0 GHz @ 0.80 V]
    Level1 -- No --> Level2{T_mem >= 79.0 C?}
    Level2 -- Yes --> Freq2[Level 2: Scale to 2.0 GHz @ 1.00 V]
    Level2 -- No --> Level3{T_mem >= 78.0 C?}
    Level3 -- Yes --> Freq1[Level 1: Scale to 3.0 GHz @ 1.20 V]
    Level3 -- No --> FreqBase[Unthrottled baseline]

    Freq3 --> ApplyFreq[final_frequencies = min final_frequencies, target_freq]
    Freq2 --> ApplyFreq
    Freq1 --> ApplyFreq
    FreqBase --> ApplyFreq
    ApplyFreq --> ReturnFreq

    CheckMemDTM -- No --> CheckCoreDTM{lastDecision == CORE?}
    CheckCoreDTM -- Yes --> StallBal[Apply Stall Balancing to S cores]
    CheckCoreDTM -- No --> ReturnFreq
    StallBal --> ReturnFreq
```

---

## 5. Detailed Code Changes Across All Modified Files

### 5.1 [`common/scheduler/policies/coreMemDTM.h`](file:///home/reze/tools/CoMeT/common/scheduler/policies/coreMemDTM.h)
- Preserved previous 12-argument constructor prototype for 100% backward compatibility.
- Added 14-argument constructor prototype with `mem_dvfs_temp_margins` and `mem_dvfs_frequencies`.
- Added member variables `m_mem_dvfs_temp_margins` and `m_mem_dvfs_frequencies`.
- Added method declaration `int get_mem_dvfs_frequency(float T_mem_max, float T_M);`.

```cpp
    // [PREVIOUS CONSTRUCTOR PRESERVED FOR FULL BACKWARD COMPATIBILITY]
    DVFSCoreMem(
        const PerformanceCounters *performanceCounters,
        int numberOfCores,
        int minFrequency,
        int maxFrequency,
        int frequencyStepSize,
        DtmStateManager *dtmManager,
        const std::vector<float>& dvfs_temp_margins,
        const std::vector<int>& dvfs_frequencies,
        const std::vector<float>& sb_temp_thresholds_C,
        const std::vector<int>& sb_stall_counts_S,
        float alpha,
        float beta
    );

    // [MemDTM DVFS] Constructor supporting Memory DTM DVFS margins & frequency levels
    DVFSCoreMem(
        const PerformanceCounters *performanceCounters,
        int numberOfCores,
        int minFrequency,
        int maxFrequency,
        int frequencyStepSize,
        DtmStateManager *dtmManager,
        const std::vector<float>& dvfs_temp_margins,
        const std::vector<int>& dvfs_frequencies,
        const std::vector<float>& sb_temp_thresholds_C,
        const std::vector<int>& sb_stall_counts_S,
        float alpha,
        float beta,
        const std::vector<float>& mem_dvfs_temp_margins,
        const std::vector<int>& mem_dvfs_frequencies
    );
...
    // --- Parameters for MemDTM DVFS (get_mem_dvfs_frequency) ---
    std::vector<float> m_mem_dvfs_temp_margins;
    std::vector<int> m_mem_dvfs_frequencies;

    // [MemDTM DVFS] Determine core frequency level when MemDTM is active
    int get_mem_dvfs_frequency(float T_mem_max, float T_M);
```

---

### 5.2 [`common/scheduler/policies/coreMemDTM.cc`](file:///home/reze/tools/CoMeT/common/scheduler/policies/coreMemDTM.cc)
1. **Coordinated Decision Arbitration (`makeCoordinatedDecision`)**:
   Preserved previous single-sided code as comments, and active coordinated decision logic evaluating both `coreHeated` and `memHeated` based on slack comparison.
2. **Dual Constructors**:
   The 12-argument constructor delegates to the 14-argument constructor with defaults.
3. **MemDTM DVFS Scaling in `getFrequencies`**:
   Before performing Stall Balancing on cores, the policy checks `if (m_dtmManager->getLastDecision() == MEMORY || (T_mem_max >= m_dtmManager->getMemTempLimit()))`. If triggered, it calls `get_mem_dvfs_frequency(T_mem_max, T_M)` and caps all cores with `std::min(final_frequencies[i], mem_dvfs_freq)`.
4. **Implementation of `get_mem_dvfs_frequency`**:
   Iterates through margins and returns the corresponding frequency level.
5. **Restoration of Round-Robin LPM in `DramCoreMem::getNewBankModes`**:
   Kept previous disabled code in comments; active Round-Robin LPM channel selection.

```cpp
// [MemDTM DVFS] MemDTM Core Frequency Level Selection
int DVFSCoreMem::get_mem_dvfs_frequency(float T_mem_max, float T_M)
{
    int target_freq = m_maxFrequency;
    size_t n_margins = m_mem_dvfs_temp_margins.size();
    size_t n_freqs = m_mem_dvfs_frequencies.size();

    for (size_t i = 0; i < n_margins && i < n_freqs; ++i) {
        if (m_mem_dvfs_temp_margins[i] < 0.0f) break; // Sentinel -1
        float threshold = T_M - m_mem_dvfs_temp_margins[i];
        if (T_mem_max >= threshold) {
            target_freq = m_mem_dvfs_frequencies[i];
        }
    }

    return target_freq;
}
```

---

### 5.3 [`common/scheduler/scheduler_open_simple.cc`](file:///home/reze/tools/CoMeT/common/scheduler/scheduler_open_simple.cc)
- Preserved previous `m_dvfs_policy = new DVFSCoreMem(...)` as comments.
- Added parsing of `mem_dvfs_temp_margins` and `mem_dvfs_frequencies_ghz` from `scheduler/coreMemDTM/`.
- Instantiates `DVFSCoreMem` with both sets of parameters.

---

### 5.4 [`common/scheduler/scheduler_cfs_lite_runtime.cc`](file:///home/reze/tools/CoMeT/common/scheduler/scheduler_cfs_lite_runtime.cc)
- Preserved previous `m_dvfs_policy = new DVFSCoreMem(...)` as comments.
- Added parsing of `mem_dvfs_temp_margins` and `mem_dvfs_frequencies_ghz` from `scheduler/coreMemDTM/`.
- Instantiates `DVFSCoreMem` with both sets of parameters.

---

### 5.5 [`config/base.cfg`](file:///home/reze/tools/CoMeT/config/base.cfg) & [`test/thermal_example/sim.cfg`](file:///home/reze/tools/CoMeT/test/thermal_example/sim.cfg)
- Added `mem_dvfs_temp_margins` and `mem_dvfs_frequencies_ghz` under `[scheduler/coreMemDTM]`.
- All previous parameters preserved intact.

---

## 6. Verification and Compilation Results

- **Compilation**: Clean compilation with `make -j4` without any errors.
- **Linker Output**: `lib/libcarbon_sim.a` and `lib/sniper` linked successfully with exit code 0.
- **Diff Verification**: Confirmed that all previous code was preserved in comments and no pre-existing logic was deleted.
