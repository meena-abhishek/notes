# Detailed Analysis of CoreMemDTM Policy (`common/scheduler/policies/coreMemDTM.cc`)

## Table of Contents
1. [Overview & Problem Statement](#1-overview--problem-statement)
2. [High-Level Architecture & Design Pattern](#2-high-level-architecture--design-pattern)
3. [Component-by-Component Code Walkthrough](#3-component-by-component-code-walkthrough)
   - [3.1 Singleton State Coordinator (`DtmStateManager`)](#31-singleton-state-coordinator-dtmstatemanager)
   - [3.2 Coordinated Core DVFS Policy (`DVFSCoreMem`)](#32-coordinated-core-dvfs-policy-dvfscoremem)
   - [3.3 Coordinated DRAM Bank Throttling (`DramCoreMem`)](#33-coordinated-dram-bank-throttling-dramcoremem)
4. [Control Flow & Execution Dynamics](#4-control-flow--execution-dynamics)
5. [Mathematical & Algorithmic Formulations](#5-mathematical--algorithmic-formulations)
6. [Configuration & Parameter Mapping](#6-configuration--parameter-mapping)
7. [Telemetry & Logging](#7-telemetry--logging)
8. [Edge Cases, Corner Cases, and Implementation Nuances](#8-edge-cases-corner-cases-and-implementation-nuances)

---

## 1. Overview & Problem Statement

Modern high-performance computer architectures increasingly leverage **2.5D/3D heterogeneous stacking** (e.g., multi-core CPU/GPU dies tightly coupled with High Bandwidth Memory / 3D-stacked DRAM). While this spatial proximity offers high bandwidth and low latency, it severely exacerbates **thermal coupling**:
- **Cross-component thermal dissipation**: High computation load on CPU cores heats up adjacent memory channels, while dense memory access traffic increases DRAM temperatures that radiate back into the compute dies.
- **Suboptimal uncoordinated Dynamic Thermal Management (DTM)**: If core-side DTM (DVFS or core stalling) and memory-side DTM (DRAM channel/bank throttling into Low Power Mode) act independently without coordination, they can over-throttle workloads, misdiagnose the root cause of thermal emergencies, or fail to prioritize the component closest to its critical thermal limit.

**`coreMemDTM`** provides a **coordinated, slack-aware, multi-timescale Dynamic Thermal Management framework** within the Sniper/CoMeT simulator. It observes both core and memory thermal states simultaneously, dynamically determines which subsystem has less thermal slack, and applies tiered thermal mitigation:
1. **Coarse-Grained DVFS**: Long-window ($K$-epoch) frequency binning based on thermal margins.
2. **Fine-Grained Stall Balancing (SB)**: Per-epoch rotational core frequency downgrades adjusted for spatial thermal hotspots.
3. **Tiered DRAM Low-Power Throttling**: Selectively forcing the hottest DRAM banks/channels into Low Power Mode (LPM).
4. **Emergency Peak Overrides**: Immediate global fail-safe throttling when absolute thermal limits are breached.

---

## 2. High-Level Architecture & Design Pattern

The architecture follows a coordinated **Mediator / Singleton Pattern** coupled with **Strategy Pattern** subclasses adhering to Sniper's scheduling interfaces:

```mermaid
classDiagram
    direction TB
    class DVFSPolicy {
        <<interface>>
        +getFrequencies(oldFrequencies, activeCores)* vector~int~
    }
    class DramPolicy {
        <<interface>>
        +getNewBankModes(old_bank_modes)* map~int, int~
    }
    class DtmStateManager {
        <<singleton>>
        -static DtmStateManager* instance
        -float coreTempLimit
        -float memTempLimit
        -float coreDtmThreshold
        -float memDtmThreshold
        -LastDecision lastAction
        -int m_dvfsIntervalK
        -vector~float~ m_k_epoch_max_temps
        -vector~float~ m_current_epoch_max_temps
        -vector~int~ m_baseline_frequencies
        -int lastStallBalancedCoreIndex
        -ofstream m_logFile
        +getInstance() DtmStateManager*
        +makeCoordinatedDecision(peakCoreTemp, peakMemTemp) void
        +isKthEpoch() bool
        +incrementEpoch() void
        +logCurrentState(currentTime, peakCoreTemp, peakMemTemp) void
    }
    class DVFSCoreMem {
        -PerformanceCounters* m_performanceCounters
        -DtmStateManager* m_dtmManager
        -vector~float~ m_dvfs_temp_margins
        -vector~int~ m_dvfs_frequencies
        -vector~float~ m_sb_temp_thresholds_C
        -vector~int~ m_sb_stall_counts_S
        -float m_alpha
        -float m_beta
        +getFrequencies(oldFrequencies, activeCores) vector~int~
        -get_baseline_frequency(T_dvfs, T_P) int
        -get_SB_count(T_max, T_avg, T_P) int
    }
    class DramCoreMem {
        -PerformanceCounters* m_performanceCounters
        -DtmStateManager* m_dtmManager
        -int m_numberOfBanks
        -vector~float~ m_tempThresholds_M
        -vector~int~ m_channelCounts_L
        +getNewBankModes(old_bank_modes) map~int, int~
    }

    DVFSPolicy <|-- DVFSCoreMem
    DramPolicy <|-- DramCoreMem
    DVFSCoreMem --> DtmStateManager : queries & updates state
    DramCoreMem --> DtmStateManager : queries state & triggers epoch log
```

### Key Collaborators:
1. **`DtmStateManager`**: Centralized singleton state coordinator. Maintains configuration limits, epoch tracking, thermal history buffers, and the shared decision matrix.
2. **`DVFSCoreMem`**: Implements `DVFSPolicy`. Manages core frequencies via coarse-grained baseline DVFS and fine-grained Stall Balancing (SB).
3. **`DramCoreMem`**: Implements `DramPolicy`. Manages DRAM bank power modes (`1` = Normal, `0` = Low Power Mode / LPM).
4. **`PerformanceCounters`**: Simulation sensor interface providing real-time temperatures for compute cores (`getTemperatureOfCore(i)`) and DRAM banks (`getTemperatureOfBank(i)`).
5. **`SchedulerOpenSimple` / `SchedulerCFSLiteRuntime`**: The host scheduler executing periodic thermal checks and invoking `getFrequencies` and `getNewBankModes`.

---

## 3. Component-by-Component Code Walkthrough

The implementation is located in [`common/scheduler/policies/coreMemDTM.cc`](file:///home/reze/tools/CoMeT/common/scheduler/policies/coreMemDTM.cc) and header [`coreMemDTM.h`](file:///home/reze/tools/CoMeT/common/scheduler/policies/coreMemDTM.h).

---

### 3.1 Singleton State Coordinator (`DtmStateManager`)

#### 3.1.1 Constructor & Initialization (Lines 16–44)
```cpp
DtmStateManager::DtmStateManager()
    : coreHeated(false)
    , memHeated(false)
    , lastStallBalancedCoreIndex(0)
    , lastAction(NONE)
    , lastActionTime(SubsecondTime::Zero())
{
    coreTempLimit = Sim()->getCfg()->getFloat("scheduler/coreMemDTM/core_temp_limit");
    memTempLimit = Sim()->getCfg()->getFloat("scheduler/coreMemDTM/mem_temp_limit");
    coreDtmThreshold = Sim()->getCfg()->getFloat("scheduler/coreMemDTM/core_dtm_threshold");
    memDtmThreshold = Sim()->getCfg()->getFloat("scheduler/coreMemDTM/mem_dtm_threshold");

    m_dvfsIntervalK = Sim()->getCfg()->getInt("scheduler/coreMemDTM/k_interval");
    int numCores = Sim()->getConfig()->getApplicationCores();
    m_k_epoch_max_temps.resize(numCores, 0.0f);
    m_current_epoch_max_temps.resize(numCores, 0.0f);
    m_baseline_frequencies.resize(numCores, (int)(Sim()->getCfg()->getFloat("perf_model/core/max_frequency") * 1000 + 0.5));

    std::string logFileName(Sim()->getCfg()->getString("scheduler/coreMemDTM/log_file_name").c_str());
    m_logFile.open(logFileName.c_str());
    if (m_logFile.is_open()) {
        m_logFile << "Timestamp,PeakCoreTemp,PeakMemTemp,Decision,LastStallBalancedCore\n";
    }
}
```
- **Configuration Ingestion**: Reads safety limits ($T_P$, $T_M$) and trigger thresholds ($T_C$, $T_{M,\text{thresh}}$).
- **Multi-epoch Buffers**: Allocates vector tracking for each core over $K$ epochs (`m_k_epoch_max_temps`) and current epoch (`m_current_epoch_max_temps`).
- **Initial Baseline**: Sets default baseline frequencies of all cores to the maximum core frequency defined in `perf_model/core/max_frequency` (converted from GHz to MHz).
- **CSV Logging**: Opens the specified CSV file and writes the column headers.

#### 3.1.2 Singleton Accessor (Lines 58–65)
Implements standard lazy initialization:
```cpp
DtmStateManager* DtmStateManager::getInstance()
{
    if (instance == nullptr) {
        instance = new DtmStateManager();
    }
    return instance;
}
```

#### 3.1.3 Coordinated Decision Logic (`makeCoordinatedDecision`, Lines 71–111)
This function implements the core mediation logic determining whether the compute core or the memory subsystem should be throttled during an epoch:

```cpp
void DtmStateManager::makeCoordinatedDecision(float peakCoreTemp, float peakMemTemp)
{
    lastAction = NONE;

    // Step 1: Thermal threshold comparison
    coreHeated = (peakCoreTemp > coreDtmThreshold);
    memHeated = (peakMemTemp > memDtmThreshold);

    // Step 2: Coordinated decision based on thermal slack
    if (coreHeated && !memHeated) {
        lastAction = CORE;
    }
    else if (!coreHeated && memHeated) {
        lastAction = MEMORY;
    }
    else if (coreHeated && memHeated) {
        float coreSlack = coreTempLimit - peakCoreTemp;
        float memSlack = memTempLimit - peakMemTemp;

        if (coreSlack <= memSlack) {
            lastAction = CORE;    // Core has less slack (closer to limit)
        } else {
            lastAction = MEMORY;  // Memory has less slack
        }
    }
    else {
        lastAction = NONE;
    }

    if (lastAction != NONE) {
        lastActionTime = Sim()->getClockSkewMinimizationServer()->getGlobalTime();
    }
}
```
- **Slack Evaluation**: When both core and memory exceed their respective DTM trigger thresholds, the policy calculates:
  $$\text{Slack}_{\text{core}} = T_{\text{core\_limit}} - T_{\text{core\_peak}}$$
  $$\text{Slack}_{\text{mem}} = T_{\text{mem\_limit}} - T_{\text{mem\_peak}}$$
  The subsystem with the **smaller slack** is closest to thermal failure and is chosen for mitigation. If slacks are equal (`coreSlack <= memSlack`), the core is prioritized.

#### 3.1.4 Multi-Epoch Temperature Tracking (Lines 118–189)
- `incrementEpoch()`: Advances `m_currentDvfsEpoch`.
- `isKthEpoch()`: Returns true when `(m_currentDvfsEpoch % m_dvfsIntervalK == 0)`.
- `updateKEpochMaxTemps()`: Records the peak temperature per core across the $K$-epoch sliding observation window.
- `resetKEpochMaxTemps()`: Clears the $K$-epoch maximum buffer after coarse-grained DVFS evaluation.
- `updateCurrentEpochMaxTemps()` / `getCurrentEpochPeakTemp()`: Tracks per-epoch thermal metrics for logging and telemetry.

---

### 3.2 Coordinated Core DVFS Policy (`DVFSCoreMem`)

The `DVFSCoreMem` policy runs every DVFS epoch (called by `SchedulerOpenSimple::executeDVFSPolicy`).

#### 3.2.1 Frequency Scaling Method (`getFrequencies`, Lines 249–340)

```mermaid
flowchart TD
    Start([getFrequencies Called]) --> Gather[1. Read Core Temperatures & Compute T_max, T_avg, T_P]
    Gather --> UpdateState[Update K-epoch & Current Epoch Max Temps; incrementEpoch]
    UpdateState --> CheckK{Is K-th Epoch OR Uninitialized?}

    CheckK -- Yes --> ReadMem[Read All DRAM Bank Temps; find T_mem_max]
    ReadMem --> CoarseDVFS[Calculate New Baselines for Each Core via get_baseline_frequency]
    CoarseDVFS --> CoordDec[makeCoordinatedDecision T_max, T_mem_max]
    CoordDec --> ResetK[Reset K-epoch Max Temps; m_dvfs_initialized = true]
    ResetK --> BaseFreq[Load Baseline Frequencies]

    CheckK -- No --> BaseFreq

    BaseFreq --> EmergCheck{T_max >= CoreTempLimit?}
    EmergCheck -- Yes --> SetMin[EMERGENCY OVERRIDE: Set all cores to m_minFrequency]
    SetMin --> ReturnFreq([Return final_frequencies])

    EmergCheck -- No --> CheckDecision{lastDecision == CORE?}
    CheckDecision -- No --> ReturnFreq

    CheckDecision -- Yes --> CalcSB[Calculate S = get_SB_count T_max, T_avg, T_P]
    CalcSB --> SCheck{S > 0?}
    SCheck -- No --> ReturnFreq
    SCheck -- Yes --> StallLoop[Select S Cores Round-Robin from lastStallBalancedCoreIndex]
    StallLoop --> Downgrade[Downgrade Core Frequency by m_frequencyStepSize]
    Downgrade --> SaveState[Update lastStallBalancedCoreIndex & Baseline in Manager]
    SaveState --> ReturnFreq
```

##### Step 1: Telemetry Collection (Lines 253–270)
- Reads current temperatures from `m_performanceCounters->getTemperatureOfCore(i)`.
- Calculates:
  - $T_{\max} = \max_{i} (T_i)$
  - $T_{\text{avg}} = \frac{1}{N} \sum_{i=0}^{N-1} T_i$
  - $T_P = \text{coreTempLimit}$
- Updates $K$-epoch and current epoch tracking structures in `DtmStateManager`.

##### Step 2: Coarse-Grained DVFS Update (Lines 272–296)
Evaluated every $K$ epochs (`isKthEpoch()`):
- Evaluates each core's peak temperature across the past $K$ epochs against thermal margins using `get_baseline_frequency()`.
- Updates `m_dtmManager->setBaselineFrequencies()`.
- Reads DRAM bank temperatures to find $T_{\text{mem\_max}}$.
- Invokes `m_dtmManager->makeCoordinatedDecision(T_max, T_mem_max)` to determine `lastAction` (`CORE`, `MEMORY`, or `NONE`).

##### Step 3: Emergency Core Throttle Override (Lines 302–308)
```cpp
if (T_max >= (m_dtmManager->getCoreTempLimit())) {
    std::cout << "[DVFSCoreMem] Peak core temp " << T_max 
              << "C exceeds absolute limit , applying Low Power Mode" << std::endl;
    for (int i = 0; i < m_numberOfCores; i++) {
        final_frequencies[i] = m_minFrequency;
    }
    return final_frequencies;
}
```
If the peak core temperature breaches the hard threshold $T_P$, all cores are immediately forced to `m_minFrequency` to prevent hardware failure.

##### Step 4: Fine-Grained Stall Balancing (Lines 310–337)
- If `lastDecision != CORE`, the core subsystem is not prioritized this epoch; baseline frequencies are returned untouched.
- If `lastDecision == CORE`:
  1. Computes the stall count $S = \text{get\_SB\_count}(T_{\max}, T_{\text{avg}}, T_P)$.
  2. If $S > 0$, applies round-robin frequency reduction:
     ```cpp
     int last_index = m_dtmManager->getLastStallBalancedCore();
     int new_last_index = last_index;

     for (int i = 1; i <= S; ++i) {
         int core_to_stall = (last_index + i) % m_numberOfCores;
         int new_freq = final_frequencies[core_to_stall] - m_frequencyStepSize;
         if (new_freq < m_minFrequency) {
             new_freq = m_minFrequency;
         }
         final_frequencies[core_to_stall] = new_freq;
         new_last_index = core_to_stall;
     }
     m_dtmManager->setLastStallBalancedCore(new_last_index);
     m_dtmManager->setBaselineFrequencies(final_frequencies);
     ```
  - **Round-Robin Rotation**: Rather than always stalling core 0 or the currently hottest core, the policy rotates across cores starting at `(last_index + 1) % N`. This spreads thermal reduction evenly across multi-threaded applications while avoiding thread starvation.

#### 3.2.2 Baseline Frequency Selection (`get_baseline_frequency`, Lines 342–368)
```cpp
int DVFSCoreMem::get_baseline_frequency(float T_dvfs, float T_P)
{
    size_t n_margins = m_dvfs_temp_margins.size();
    size_t n_freqs = m_dvfs_frequencies.size();

    if (n_freqs == 0) return 0;
    if (n_margins + 1 > n_freqs) return m_dvfs_frequencies.back();

    for (size_t i = 0; i < n_margins; ++i) {
        float margin = m_dvfs_temp_margins[i];
        if (margin < 0.0f) break; // Sentinel -1 indicates end of array
        float threshold = T_P - margin;
        if (T_dvfs <= threshold) {
            return m_dvfs_frequencies[i];
        }
    }

    return m_dvfs_frequencies[n_margins < n_freqs ? n_margins : (n_freqs - 1)];
}
```
- **Binning Logic**: Checks temperature against descending safety thresholds:
  $$\tau_i = T_P - \text{margin}_i$$
- If temperature $T \le \tau_i$, it selects frequency $f_i$.
- If temperature exceeds all defined thresholds, it selects the lowest frequency (the fallback tail).

#### 3.2.3 Stall Balancing Core Count (`get_SB_count`, Lines 370–392)
```cpp
int DVFSCoreMem::get_SB_count(float T_max, float T_avg, float T_P)
{
    float thermal_slack = T_P - T_max;
    int S = 0;

    for (size_t i = 0; i < m_sb_temp_thresholds_C.size(); ++i) {
        if (thermal_slack < m_sb_temp_thresholds_C[i]) {
            S = m_sb_stall_counts_S[i];
        } else {
            break;
        }
    }

    // Localized hotspot compensation
    if (S > 0 && (T_max - T_avg) > m_alpha) {
        S = std::max(0, S - (int)m_beta);
    }

    return S;
}
```
- **Slack Calculation**: $\text{thermal\_slack} = T_P - T_{\max}$.
- Compares slack against thresholds in `sb_temp_thresholds_c` to select candidate stall count $S$ from `sb_stall_counts_s`.
- **Localized Hotspot Mitigation**:
  - If $(T_{\max} - T_{\text{avg}}) > \alpha$, heat is concentrated on an isolated hotspot rather than uniform across the die.
  - In response, the policy reduces stall count by $\beta$:
    $$S \leftarrow \max(0, S - \beta)$$
  - This prevents penalizing all cores when heat dissipation is locally confined.

---

### 3.3 Coordinated DRAM Bank Throttling (`DramCoreMem`)

The `DramCoreMem` policy runs every DRAM epoch (called by `SchedulerOpenSimple::executeDramPolicy`), right after DVFS policy execution.

#### 3.3.1 Bank Mode Selection (`getNewBankModes`, Lines 412–487)

```mermaid
flowchart TD
    Start([getNewBankModes Called]) --> Init[Initialize all banks to Normal Mode: 1]
    Init --> ReadBank[Read All Bank Temps; find T_mem_max]
    ReadBank --> EmergCheck{T_mem_max >= coreTempLimit?}

    EmergCheck -- Yes --> SetAllLPM[EMERGENCY: Set ALL banks to LPM: 0]
    SetAllLPM --> LogEmerg[Log state & reset current epoch max temps]
    LogEmerg --> ReturnModes([Return new_bank_modes])

    EmergCheck -- No --> CheckDecision{lastDecision == MEMORY OR T_mem_max >= memTempLimit?}
    CheckDecision -- No --> LogState[Log state via m_dtmManager->logCurrentState]

    CheckDecision -- Yes --> CalcDisable[Evaluate T_mem_max > T_M - margin_i; find channels_to_disable L]
    CalcDisable --> LCheck{channels_to_disable > 0?}
    LCheck -- No --> LogState
    LCheck -- Yes --> SortBanks[Sort banks descending by temperature: bank_temps.rbegin]
    SortBanks --> DisableTopL[Set top L hottest banks to LPM: 0]
    DisableTopL --> LogState

    LogState --> ResetEpoch[m_dtmManager->resetCurrentEpochMaxTemps]
    ResetEpoch --> ReturnModes
```

##### Step 1: Telemetry Collection (Lines 414–432)
- Initializes default bank modes to `1` (`NORMAL_POWER`).
- Iterates over all $M$ banks (`m_numberOfBanks`), queries `m_performanceCounters->getTemperatureOfBank(i)`, and identifies $T_{\text{mem\_max}}$.

##### Step 2: Emergency Memory Override (Lines 434–450)
```cpp
if (T_mem_max >= (m_dtmManager->getCoreTempLimit())) {
    for (int i = 0; i < m_numberOfBanks; ++i) {
        new_bank_modes[i] = 0; // Low Power Mode
    }
    SubsecondTime currentTime = Sim()->getClockSkewMinimizationServer()->getGlobalTime();
    m_dtmManager->logCurrentState(currentTime, m_dtmManager->getCurrentEpochPeakTemp(), T_mem_max);
    m_dtmManager->resetCurrentEpochMaxTemps();
    return new_bank_modes;
}
```
If memory temperatures hit the critical limit, all banks are forced into Low Power Mode (`0`), throttling bandwidth globally to arrest thermal runaway.

##### Step 3: Tiered Memory Throttling (Lines 453–476)
Triggered if:
`m_dtmManager->getLastDecision() == MEMORY || (T_mem_max >= m_dtmManager->getMemTempLimit())`

1. **Calculate Number of Channels/Banks to Disable ($L$)**:
   Iterates through configured threshold margins:
   ```cpp
   int channels_to_disable = 0;
   for (size_t i = 0; i < m_tempThresholds_M.size(); ++i) {
       if (T_mem_max > (T_M - m_tempThresholds_M[i])) {
           channels_to_disable = m_channelCounts_L[i];
       }
   }
   ```
2. **Sort and Throttle Hottest Banks**:
   ```cpp
   if (channels_to_disable > 0) {
       std::sort(bank_temps.rbegin(), bank_temps.rend());
       for (int i = 0; i < channels_to_disable; ++i) {
           int bank_id_to_disable = bank_temps[i].second;
           new_bank_modes[bank_id_to_disable] = 0; // LPM
       }
   }
   ```
   Banks are sorted in descending order of temperature. The $L$ hottest banks are throttled into LPM (`mode 0`), reducing switching power and dynamic dissipation in the hottest regions of the DRAM stack.

##### Step 4: Coordinated Telemetry Logging & Epoch Reset (Lines 478–486)
- Fetches simulation time via `Sim()->getClockSkewMinimizationServer()->getGlobalTime()`.
- Reads `m_dtmManager->getCurrentEpochPeakTemp()`.
- Logs the snapshot via `m_dtmManager->logCurrentState(...)`.
- Clears the per-epoch temperature accumulator via `resetCurrentEpochMaxTemps()`.

---

## 4. Control Flow & Execution Dynamics

In the CoMeT simulator, `SchedulerOpenSimple::periodic` orchestrates execution at regular time intervals:

```mermaid
sequenceDiagram
    autonumber
    participant Sched as SchedulerOpenSimple::periodic
    participant CorePolicy as DVFSCoreMem
    participant MemPolicy as DramCoreMem
    participant Mgr as DtmStateManager
    participant Sensors as PerformanceCounters

    Note over Sched: Simulation Time Tick (time.getNS() % epoch == 0)
    Sched->>CorePolicy: executeDVFSPolicy() -> getFrequencies()
    CorePolicy->>Sensors: getTemperatureOfCore(i) for all cores
    CorePolicy->>Mgr: updateKEpochMaxTemps() & incrementEpoch()
    
    alt isKthEpoch() or !initialized
        CorePolicy->>Sensors: getTemperatureOfBank(j) for all banks
        CorePolicy->>Mgr: makeCoordinatedDecision(T_max, T_mem_max)
        Note over Mgr: Evaluates CoreSlack vs MemSlack -> sets lastAction
        CorePolicy->>Mgr: setBaselineFrequencies(new_baselines)
        CorePolicy->>Mgr: resetKEpochMaxTemps()
    end

    alt T_max >= CoreTempLimit
        Note over CorePolicy: Emergency: clamp all to minFrequency
    else lastDecision == CORE
        CorePolicy->>CorePolicy: get_SB_count(T_max, T_avg, T_P)
        CorePolicy->>Mgr: getLastStallBalancedCore()
        Note over CorePolicy: Decrement frequency of S cores round-robin
        CorePolicy->>Mgr: setLastStallBalancedCore(new_idx)
    end
    CorePolicy-->>Sched: return final_frequencies
    Sched->>Sched: Apply core frequencies & notify counters

    Sched->>MemPolicy: executeDramPolicy() -> getNewBankModes()
    MemPolicy->>Sensors: getTemperatureOfBank(j) for all banks
    
    alt T_mem_max >= Emergency Limit
        Note over MemPolicy: Emergency: Throttle ALL banks to mode 0
    else lastDecision == MEMORY or T_mem_max >= MemTempLimit
        Note over MemPolicy: Find channels_to_disable L
        Note over MemPolicy: Sort banks descending by temp
        Note over MemPolicy: Set L hottest banks to mode 0 (LPM)
    end

    MemPolicy->>Mgr: logCurrentState(currentTime, peakCoreTemp, T_mem_max)
    MemPolicy->>Mgr: resetCurrentEpochMaxTemps()
    MemPolicy-->>Sched: return new_bank_modes
    Sched->>Sched: Apply bank modes (Sim()->m_bank_modes[bank] = mode)
```

---

## 5. Mathematical & Algorithmic Formulations

### 5.1 Slack-Based Coordinated Decision Matrix
Let:
- $T_{\text{core\_max}} = \max_i(T_{\text{core}, i})$
- $T_{\text{mem\_max}} = \max_j(T_{\text{bank}, j})$
- $T_C = \text{coreDtmThreshold}$, $T_P = \text{coreTempLimit}$
- $T_{M,\text{thresh}} = \text{memDtmThreshold}$, $T_M = \text{memTempLimit}$

$$\text{Slack}_{\text{core}} = T_P - T_{\text{core\_max}}$$
$$\text{Slack}_{\text{mem}} = T_M - T_{\text{mem\_max}}$$

| Condition | Core State | Memory State | Decision (`lastAction`) | Action Taken |
| :--- | :--- | :--- | :--- | :--- |
| $T_{\text{core\_max}} \le T_C \land T_{\text{mem\_max}} \le T_{M,\text{thresh}}$ | Normal | Normal | `NONE` | No action |
| $T_{\text{core\_max}} > T_C \land T_{\text{mem\_max}} \le T_{M,\text{thresh}}$ | Heated | Normal | `CORE` | Stall Balancing on cores |
| $T_{\text{core\_max}} \le T_C \land T_{\text{mem\_max}} > T_{M,\text{thresh}}$ | Normal | Heated | `MEMORY` | LPM on $L$ hottest DRAM banks |
| $T_{\text{core\_max}} > T_C \land T_{\text{mem\_max}} > T_{M,\text{thresh}}$ | Heated | Heated | $\begin{cases} \text{CORE} & \text{if } \text{Slack}_{\text{core}} \le \text{Slack}_{\text{mem}} \\ \text{MEMORY} & \text{otherwise} \end{cases}$ | Prioritize subsystem with least thermal margin |

---

### 5.2 Coarse-Grained DVFS Binning
Given margin thresholds $M = [\Delta T_0, \Delta T_1, \dots, \Delta T_{n-1}]$ and frequency steps $F = [f_0, f_1, \dots, f_n]$:
$$f(T) = \begin{cases} 
f_0 & \text{if } T \le T_P - \Delta T_0 \\
f_1 & \text{if } T_P - \Delta T_0 < T \le T_P - \Delta T_1 \\
\vdots & \vdots \\
f_n & \text{if } T > T_P - \Delta T_{n-1}
\end{cases}$$

---

### 5.3 Fine-Grained Stall Balancing & Hotspot Mitigation
Given slack $\theta_C = T_P - T_{\text{core\_max}}$, thresholds $C = [\theta_{C,0}, \theta_{C,1}, \dots]$, stall counts $S_{\text{raw}} = [s_0, s_1, \dots]$, hotspot gradient threshold $\alpha$, and reduction count $\beta$:
$$S = \begin{cases}
\max(0, S_{\text{raw}} - \lfloor \beta \rfloor) & \text{if } (T_{\text{core\_max}} - T_{\text{core\_avg}}) > \alpha \\
S_{\text{raw}} & \text{otherwise}
\end{cases}$$

For each selected core $c_k = (\text{last\_index} + k) \pmod N$ for $k \in \{1, \dots, S\}$:
$$f_{\text{new}}(c_k) = \max(f_{\min}, f(c_k) - \Delta f_{\text{step}})$$

---

### 5.4 Tiered DRAM Channel Throttling
Given memory threshold margins $\Theta_M = [\Delta M_0, \Delta M_1, \dots]$ and channel counts $L = [l_0, l_1, \dots]$:
$$L_{\text{disable}} = \max_{\{i \mid T_{\text{mem\_max}} > T_M - \Delta M_i\}} (l_i)$$

Banks are sorted such that $T_{\text{bank}, \pi(0)} \ge T_{\text{bank}, \pi(1)} \ge \dots \ge T_{\text{bank}, \pi(B-1)}$. The power mode assignment is:
$$\text{Mode}(\pi(j)) = \begin{cases}
0 \text{ (Low Power Mode)} & \text{for } 0 \le j < L_{\text{disable}} \\
1 \text{ (Normal Mode)} & \text{for } j \ge L_{\text{disable}}
\end{cases}$$

---

## 6. Configuration & Parameter Mapping

Configured under the `[scheduler/coreMemDTM]` section in `config/base.cfg`:

| Parameter | Type | Example / Default | Description |
| :--- | :--- | :--- | :--- |
| `dvfs_temp_margins` | Array of float | `4.0, 1.5, 1.0, -1` | Temperature margins $(\Delta T)$ below $T_P$ for coarse DVFS bins. `-1` is sentinel. |
| `dvfs_frequencies_ghz` | Array of float | `3.6, 3.0, 2.4, 1.8, -1` | Target frequencies in GHz for corresponding DVFS bins. Converted to MHz internally. |
| `sb_temp_thresholds_c` | Array of float | `2.0, 1.0, -1` | Thermal slack thresholds $(\theta_C)$ for triggering Stall Balancing. |
| `sb_stall_counts_s` | Array of int | `1, 2, 3, -1` | Number of cores $(S)$ to stall/downgrade for each slack threshold. |
| `alpha` | float | `1.0` | Spatial variance threshold $(T_{\max} - T_{\text{avg}})$ indicating a localized hotspot. |
| `beta` | float | `1.0` | Reduction in stall count $S$ when a localized hotspot is detected. |
| `k_interval` | int | `10` | Frequency (in epochs) at which coarse-grained DVFS evaluates baselines. |
| `temp_thresholds_m` | Array of float | `2.0, 1.0, 0.5, 0.0, -1`| Thermal margins below $T_M$ for DRAM throttling levels. |
| `channel_counts_l` | Array of int | `1, 2, 5, 16, -1` | Number of DRAM banks/channels $(L)$ placed into Low Power Mode for each level. |
| `core_temp_limit` | float | `80.0` | Critical maximum core temperature limit ($T_P$, in °C). |
| `core_dtm_threshold` | float | `77.0` | Core temperature threshold ($T_C$, in °C) to activate Core DTM. |
| `mem_temp_limit` | float | `80.0` | Critical maximum memory temperature limit ($T_M$, in °C). |
| `mem_dtm_threshold` | float | `77.0` | Memory temperature threshold (in °C) to activate Memory DTM. |
| `log_file_name` | string | `coreMemDTM_log_generic.csv`| CSV destination file for state and telemetry logging. |

---

## 7. Telemetry & Logging

`DtmStateManager::logCurrentState` exports a per-epoch row to the CSV file defined by `log_file_name`:

```text
Timestamp,PeakCoreTemp,PeakMemTemp,Decision,LastStallBalancedCore
100000000,74.2,68.5,NONE,0
200000000,77.8,71.2,CORE,2
300000000,78.1,77.5,CORE,3
400000000,76.9,78.2,MEMORY,3
```

- **`Timestamp`**: Global simulation time in nanoseconds (`SubsecondTime::getNS()`).
- **`PeakCoreTemp`**: Highest temperature observed across all cores during the epoch.
- **`PeakMemTemp`**: Highest temperature observed across all DRAM banks during the epoch.
- **`Decision`**: The coordinated action selected (`NONE`, `CORE`, or `MEMORY`).
- **`LastStallBalancedCore`**: The index of the most recently throttled core, indicating round-robin progression.

---

## 8. Edge Cases, Corner Cases, and Implementation Nuances

1. **Sentinel Arrays (`-1`)**:
   Configuration arrays (`dvfs_temp_margins`, `dvfs_frequencies_ghz`, `sb_temp_thresholds_c`, `sb_stall_counts_s`, `temp_thresholds_m`, `channel_counts_l`) terminate with `-1`. Both parsing logic and evaluation loops explicitly check for negative values to break early.
2. **Defensive Vector Bounds**:
   In `get_baseline_frequency`, if `n_margins + 1 > n_freqs`, the function guards against out-of-bounds indexing by immediately returning `m_dvfs_frequencies.back()`.
3. **Emergency Override Symmetry**:
   - In `DVFSCoreMem::getFrequencies`: If $T_{\text{core\_max}} \ge T_P$, all cores are immediately forced to `m_minFrequency`.
   - In `DramCoreMem::getNewBankModes`: If $T_{\text{mem\_max}} \ge T_P$, all banks are immediately forced to LPM (`mode 0`).
4. **Decoupled Epoch Frequencies**:
   DVFS and DRAM epochs can theoretically be configured with different periodic rates (`m_dvfs_epoch` vs `m_dram_epoch`). However, `coreMemDTM` operates with maximum synergy when both epochs are synchronized, ensuring decisions made during the DVFS step are immediately acted upon by the DRAM step within the same simulation cycle.
5. **State Reset Timing**:
   The $K$-epoch peak temperatures (`m_k_epoch_max_temps`) reset **only** on the $K$-th epoch after coarse DVFS evaluation, whereas current epoch temperatures (`m_current_epoch_max_temps`) reset **every epoch** at the end of `DramCoreMem::getNewBankModes` after CSV logging is complete.
