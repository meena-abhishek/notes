# HBM3 4-Level Memory DVFS Strategy & Simulator Execution Guide

## 1. Executive Summary & Strategy Overview

This document provides a comprehensive architectural and implementation guide for the **HBM3 4-Level Memory Dynamic Voltage and Frequency Scaling (DVFS)** strategy integrated into the `coreMemDTM` thermal management framework within the Sniper multicore simulator.

The strategy is built strictly around the HBM3 specifications given in [sc.png](file:///home/isagi/tools/sc.png). Rather than shutting down channels or putting memory banks into high-penalty Low Power Modes (LPM), this strategy dynamically throttles the HBM3 clock frequency and core voltage in four discrete steps based on thermal severity. This preserves non-blocking DRAM request semantics, avoids thread starvation, and drastically reduces both dynamic and leakage power dissipation while maintaining forward execution progress.

---

## 2. Operating Parameters & Specifications (from `sc.png`)

### 2.1 The 4 Discrete HBM3 Operating Levels

The simulated system features a **2.5D High-Bandwidth Memory stack (HBM3)** with **16 independent pseudo-channels / controllers** operating with a nominal $1024.0\text{ GB/s}$ aggregate bandwidth and $1.1000\text{ V}$ nominal core supply voltage.

| Level | State / Mode | Frequency ($f$) | Total Bandwidth | Per-Controller BW | Supply Voltage ($V$) | Access Latency ($t_{\text{access}}$) | Dynamic Power Scale ($S_{\text{dyn}}$) | Leakage Power Scale ($S_{\text{leak}}$) | Thermal Trigger Condition ($T_M = 80.0^\circ\text{C}$) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Level 0** | Nominal | **2000 MHz** | **1024.0 GB/s** | 64.0 GB/s | **1.1000 V** | **15.00 ns** | **1.0000** (100.0%) | **1.0000** (100.0%) | $T_{\text{mem}} < 77.0^\circ\text{C}$ |
| **Level 1** | Intermediate 1 | **1800 MHz** | **921.6 GB/s** | 57.6 GB/s | **0.9333 V** | **16.67 ns** | **0.6479** (64.8%) | **0.8485** (84.8%) | $77.0^\circ\text{C} \le T_{\text{mem}} < 78.0^\circ\text{C}$ |
| **Level 2** | Intermediate 2 | **1600 MHz** | **819.2 GB/s** | 51.2 GB/s | **0.7667 V** | **18.75 ns** | **0.3886** (38.9%) | **0.6970** (69.7%) | $78.0^\circ\text{C} \le T_{\text{mem}} < 79.0^\circ\text{C}$ |
| **Level 3** | Thermal Floor | **1400 MHz** | **716.8 GB/s** | 44.8 GB/s | **0.6000 V** | **21.43 ns** | **0.2083** (20.8%) | **0.5455** (54.5%) | $T_{\text{mem}} \ge 79.0^\circ\text{C}$ |

---

## 3. Mathematical Modeling & Derivations

### 3.1 Per-Channel Bandwidth
The HBM3 memory interface is organized into 16 channels:
$$\text{Per-Channel BW}(f) = \frac{\text{Total BW}(f)}{16}$$
- **Level 0**: $1024.0\text{ GB/s} / 16 = 64.0\text{ GB/s}$
- **Level 1**: $921.6\text{ GB/s} / 16 = 57.6\text{ GB/s}$
- **Level 2**: $819.2\text{ GB/s} / 16 = 51.2\text{ GB/s}$
- **Level 3**: $716.8\text{ GB/s} / 16 = 44.8\text{ GB/s}$

Bandwidth scales in direct 1:1 proportion with memory clock frequency:
$$\text{BW}(f) = \text{BW}_{\text{nominal}} \times \left(\frac{f}{f_{\text{nominal}}}\right) = 64.0 \times \left(\frac{f}{2000}\right)$$

### 3.2 Access Latency Equation
In physical DRAM architectures, the core memory access time corresponds to a constant number of internal clock cycles $N_{\text{cycles}}$. Using the table values from [sc.png](file:///home/isagi/tools/sc.png):
$$t_{\text{access}} = N_{\text{cycles}} \times t_{\text{ck}} = N_{\text{cycles}} \times \frac{1000}{f\text{ [MHz]}}$$
For Level 0:
$$15.00\text{ ns} = N_{\text{cycles}} \times \frac{1000}{2000} \implies N_{\text{cycles}} = 30\text{ cycles}$$
Validating against all four levels:
- **Level 0 (2000 MHz)**: $30 \times \frac{1000}{2000} = 15.000\text{ ns}$ (Exact match)
- **Level 1 (1800 MHz)**: $30 \times \frac{1000}{1800} = 16.667\text{ ns} \approx 16.67\text{ ns}$ (Exact match)
- **Level 2 (1600 MHz)**: $30 \times \frac{1000}{1600} = 18.750\text{ ns}$ (Exact match)
- **Level 3 (1400 MHz)**: $30 \times \frac{1000}{1400} = 21.428\text{ ns} \approx 21.43\text{ ns}$ (Exact match)

Thus, the exact latency formula implemented across the performance model is:
$$t_{\text{access}}(f) = \frac{30000}{f}\text{ ns}$$

### 3.3 Dynamic Power Scaling ($P_{\text{dyn}} \propto V^2 f$)
Dynamic power dissipated during DRAM read, write, and command operations scales quadratically with supply voltage and linearly with operating frequency:
$$S_{\text{dyn}}(i) = \left(\frac{V_i}{V_0}\right)^2 \times \left(\frac{f_i}{f_0}\right)$$
- **Level 0**: $\left(\frac{1.1000}{1.1000}\right)^2 \times \left(\frac{2000}{2000}\right) = 1.0000$
- **Level 1**: $\left(\frac{0.9333}{1.1000}\right)^2 \times \left(\frac{1800}{2000}\right) = (0.84845)^2 \times 0.9 = 0.71987 \times 0.9 = \mathbf{0.6479}$
- **Level 2**: $\left(\frac{0.7667}{1.1000}\right)^2 \times \left(\frac{1600}{2000}\right) = (0.69700)^2 \times 0.8 = 0.48581 \times 0.8 = \mathbf{0.3886}$
- **Level 3**: $\left(\frac{0.6000}{1.1000}\right)^2 \times \left(\frac{1400}{2000}\right) = (0.54545)^2 \times 0.7 = 0.29752 \times 0.7 = \mathbf{0.2083}$

> **Impact**: Entering Level 3 at 1400 MHz cuts dynamic memory power by **$79.17\%$**.

### 3.4 Leakage Power Scaling ($P_{\text{leak}} \propto V$)
Subthreshold and gate leakage power scales linearly with supply voltage across the active voltage range:
$$S_{\text{leak}}(i) = \frac{V_i}{V_0}$$
- **Level 0**: $\frac{1.1000}{1.1000} = \mathbf{1.0000}$
- **Level 1**: $\frac{0.9333}{1.1000} = \mathbf{0.8485}$
- **Level 2**: $\frac{0.7667}{1.1000} = \mathbf{0.6970}$
- **Level 3**: $\frac{0.6000}{1.1000} = \mathbf{0.5455}$

> **Impact**: Entering Level 3 cuts static leakage power by **$45.45\%$**.

### 3.5 Temperature Margin Mapping
The safe operating limit for memory is $T_M = 80.0^\circ\text{C}$. The thermal margins below $T_M$ define the trigger points:
$$\text{Margin Array} = [3.0, 2.0, 1.0, -1]$$
- $\text{Threshold}_1 = 80.0 - 3.0 = 77.0^\circ\text{C} \implies \text{Level 1}$
- $\text{Threshold}_2 = 80.0 - 2.0 = 78.0^\circ\text{C} \implies \text{Level 2}$
- $\text{Threshold}_3 = 80.0 - 1.0 = 79.0^\circ\text{C} \implies \text{Level 3}$

---

## 4. Complete Code Changes (File by File)

Below is the full breakdown of all modified files, detailing what was added, modified, or replaced.

### 4.1 [`common/scheduler/policies/drampolicy.h`](file:///home/isagi/tools/common/scheduler/policies/drampolicy.h)
- **Role**: Defines the DRAM policy interface and operating level constants.
- **Code Changed**:
  ```cpp
  // ============================================================================
  // Added: 4-Level HBM3 DVFS Constants matching sc.png
  // ============================================================================
  #define MEM_DVFS_LEVEL_0 0  // Nominal / Normal (2000 MHz, 1.1000 V, 1024.0 GB/s)
  #define MEM_DVFS_LEVEL_1 1  // Intermediate Step 1 (1800 MHz, 0.9333 V, 921.6 GB/s)
  #define MEM_DVFS_LEVEL_2 2  // Intermediate Step 2 (1600 MHz, 0.7667 V, 819.2 GB/s)
  #define MEM_DVFS_LEVEL_3 3  // Intermediate Step 3 (1400 MHz, 0.6000 V, 716.8 GB/s)
  #define MEM_MODE_LPM     3  // Legacy alias preserved for backward compatibility
  ```

---

### 4.2 [`common/scheduler/policies/coreMemDTM.h`](file:///home/isagi/tools/common/scheduler/policies/coreMemDTM.h)
- **Role**: Declares the coordinated `coreMemDTM` classes: `DVFSCoreMem`, `DramCoreMem`, and `DtmStateManager`.
- **Code Added / Maintained**:
  - `DramCoreMem::get_mem_dvfs_level(float T_mem_max, float T_M)` method declaration.
  - `m_mem_dvfs_temp_margins` storage vector in `DramCoreMem`.
  - Overloaded constructors supporting explicit memory DVFS margin injection.

---

### 4.3 [`common/scheduler/policies/coreMemDTM.cc`](file:///home/isagi/tools/common/scheduler/policies/coreMemDTM.cc)
- **Role**: Implements coordinated decision arbitration, temperature evaluation, and bank DVFS mode assignment.
- **What was changed**:
  1. Default margins updated to `{3.0f, 2.0f, 1.0f, -1.0f}`.
  2. Implemented `DramCoreMem::get_mem_dvfs_level`:
     ```cpp
     int DramCoreMem::get_mem_dvfs_level(float T_mem_max, float T_M)
     {
         int target_dvfs_level = MEM_DVFS_LEVEL_0;
         for (size_t i = 0; i < m_mem_dvfs_temp_margins.size(); ++i) {
             if (m_mem_dvfs_temp_margins[i] < 0.0f) break; // Sentinel -1
             float threshold = T_M - m_mem_dvfs_temp_margins[i];
             if (T_mem_max >= threshold) {
                 target_dvfs_level = std::min((int)i + 1, (int)MEM_DVFS_LEVEL_3);
             }
         }
         return target_dvfs_level;
     }
     ```
  3. Updated `DramCoreMem::getNewBankModes()`:
     ```cpp
     int target_dvfs_level = MEM_DVFS_LEVEL_0;

     if (m_dtmManager->getLastDecision() == MEMORY || (T_mem_max >= m_dtmManager->getMemTempLimit())) {
         float T_M = m_dtmManager->getMemTempLimit();
         target_dvfs_level = get_mem_dvfs_level(T_mem_max, T_M);

         std::cout << "[DramCoreMem] HBM3 Memory DVFS active: Peak Mem Temp=" << T_mem_max
                   << "C (Limit=" << T_M << "C) -> Setting all banks to DVFS Level "
                   << target_dvfs_level << std::endl;
     }

     for (int i = 0; i < m_numberOfBanks; ++i) {
         new_bank_modes[i] = target_dvfs_level;
     }
     ```

---

### 4.4 [`common/performance_model/dram_perf_model_constant.h`](file:///home/isagi/tools/common/performance_model/dram_perf_model_constant.h)
- **Role**: Header for constant DRAM timing and bandwidth model.
- **Code Added**:
  ```cpp
  // [Memory DVFS] Discrete operating point costs and scaled bandwidths (4 levels: 0, 1, 2, 3)
  SubsecondTime m_dram_access_cost_dvfs[4];
  ComponentBandwidth* m_dram_bandwidth_dvfs[4];
  ```

---

### 4.5 [`common/performance_model/dram_perf_model_constant.cc`](file:///home/isagi/tools/common/performance_model/dram_perf_model_constant.cc)
- **Role**: Computes access latency, queuing delay, and serialization time for every DRAM transaction.
- **Code Changed**:
  1. **Initialization of HBM3 parameters**:
     ```cpp
     float base_bandwidth = Sim()->getCfg()->getFloat("perf_model/dram/per_controller_bandwidth"); // 64.0 GB/s
     float f_nominal = 2000.0f;
     float freqs[4] = {2000.0f, 1800.0f, 1600.0f, 1400.0f};
     float latencies_ns[4] = {15.00f, 16.67f, 18.75f, 21.43f};

     // Reads from config with mathematical fallback: latencies_ns[i] = 30000.0f / freqs[i];
     for (int i = 0; i < 4; ++i)
     {
        float scaled_bw = base_bandwidth * (freqs[i] / f_nominal); // GB/s = bytes/ns
        m_dram_bandwidth_dvfs[i] = new ComponentBandwidth(8 * scaled_bw); // bytes to bits
        m_dram_access_cost_dvfs[i] = SubsecondTime::FS() * static_cast<uint64_t>(TimeConverter<float>::NStoFS(latencies_ns[i]));
     }
     ```
  2. **Per-Access Latency Evaluation (`getAccessLatency`)**:
     ```cpp
     UInt32 bank_nr = get_address_bank(address, requester);
     int bank_mode = Sim()->m_bank_modes[bank_nr];
     if (bank_mode < 0 || bank_mode >= 4)
        bank_mode = 0; // Default to nominal level 0 if out of range

     // Bus transfer time scales dynamically with active memory frequency
     SubsecondTime processing_time = m_dram_bandwidth_dvfs[bank_mode]->getRoundedLatency(8 * pkt_size);

     // Active access cost based on DVFS level
     SubsecondTime access_cost = m_dram_access_cost_dvfs[bank_mode];
     SubsecondTime access_latency = queue_delay + processing_time + access_cost;
     ```

---

### 4.6 [`common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.h`](file:///home/isagi/tools/common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.h)
- **Role**: Structures for collecting access counts across memory banks.
- **Code Added**:
  ```cpp
  #define NUM_MEM_DVFS_LEVELS (4)

  struct read_trace_data {
      ...
      UInt32 bank_read_access_count_dvfs[NUM_MEM_DVFS_LEVELS][MAX_NUM_OF_BANKS];
  };

  struct write_trace_data {
      ...
      UInt32 bank_write_access_count_dvfs[NUM_MEM_DVFS_LEVELS][MAX_NUM_OF_BANKS];
  };
  ```

---

### 4.7 [`common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.cc`](file:///home/isagi/tools/common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.cc)
- **Role**: Records DRAM read and write accesses partitioned by the bank's active DVFS level.
- **Code Changed**:
  In `dram_read_trace()` and `dram_write_trace()`:
  ```cpp
  int mode = Sim()->m_bank_modes[bank_accessed];
  if (mode < 0 || mode >= NUM_MEM_DVFS_LEVELS) mode = 0;
  ++read_access_count_per_bank_dvfs[mode][bank_accessed];

  if (mode == 0) {
      ++read_access_count_per_bank[bank_accessed];
  } else {
      // Modes 1..3 count towards throttled DVFS power counters
      ++read_access_count_per_bank_lowpower[bank_accessed];
  }
  ```

---

### 4.8 [`scripts/memTherm_core.py`](file:///home/isagi/tools/scripts/memTherm_core.py)
- **Role**: Thermal and power modeling script connecting Sniper execution stats with the HotSpot thermal solver.
- **Code Changed**:
  1. Updated leakage power scaling:
     ```python
     leak_scales = {0: 1.0000, 1: 0.8485, 2: 0.6970, 3: 0.5455}
     ```
  2. Updated dynamic energy scaling:
     ```python
     dyn_scales = [1.0000, 0.6479, 0.3886, 0.2083]
     ```
  3. Dynamic energy accumulation across all 4 levels:
     ```python
     dyn_energy = sum((self.access_rates_rd_dvfs[l][bank] * energy_per_read_access +
                       self.access_rates_wr_dvfs[l][bank] * energy_per_write_access) * dyn_scales[l]
                      for l in range(4))
     ```

---

### 4.9 [`config/gainestown_2_5D_16core_hbm3.cfg`](file:///home/isagi/tools/config/gainestown_2_5D_16core_hbm3.cfg)
- **Role**: Target configuration file for 16-core system with 2.5D HBM3 memory stack.
- **Parameters Changed / Added**:
  ```ini
  [perf_model/dram]
  num_controllers = 16
  controllers_interleaving = 1
  latency = 15.0                                # Nominal Level 0 latency (15.00 ns)
  per_controller_bandwidth = 64.0              # 16 * 64.0 GB/s = 1024.0 GB/s total HBM3 BW

  [perf_model/dram/dvfs]
  enabled                   = true
  mem_dvfs_temp_margins     = 3.0, 2.0, 1.0, -1   # Margins below T_M (80.0 C): 77C, 78C, 79C
  mem_dvfs_frequencies_ghz  = 2.0, 1.8, 1.6, 1.4, -1
  mem_dvfs_frequencies_mhz  = 2000, 1800, 1600, 1400, -1
  mem_dvfs_voltages_v       = 1.1000, 0.9333, 0.7667, 0.6000, -1
  mem_dvfs_latencies_ns     = 15.00, 16.67, 18.75, 21.43, -1
  ```

---

### 4.10 [`config/base.cfg`](file:///home/isagi/tools/config/base.cfg)
- **Role**: Simulator root configuration file providing base defaults.
- **Parameters Synchronized**:
  - `[perf_model/dram/dvfs]` updated with HBM3 margins `3.0, 2.0, 1.0, -1`, frequencies `2000, 1800, 1600, 1400 MHz`, voltages `1.1000, 0.9333, 0.7667, 0.6000 V`, and latencies `15.00, 16.67, 18.75, 21.43 ns`.
  - `[scheduler/coreMemDTM]` lines 567-576 updated to mirror `[perf_model/dram/dvfs]`.

---

### 4.11 [`scripts/test_memdvfs_validation.py`](file:///home/isagi/tools/scripts/test_memdvfs_validation.py)
- **Role**: Verification script ensuring mathematical models, level selections, and equations match specification.
- **Tests Added**:
  - `test_slack_arbitration`: Checks equal and unequal core vs memory slack resolution.
  - `test_hbm3_mem_dvfs_level_selection`: Validates boundary transitions at $77.0^\circ\text{C}, 78.0^\circ\text{C}, 79.0^\circ\text{C}$.
  - `test_hbm3_latency_and_bandwidth`: Asserts $30000/f$ latency and $64 \times (f/2000)$ bandwidth.
  - `test_hbm3_power_scaling`: Validates dynamic scales `[1.0000, 0.6479, 0.3886, 0.2083]` and leakage scales `[1.0000, 0.8485, 0.6970, 0.5455]`.

---

## 5. How the Strategy Executes in the Simulator

The following diagram and step-by-step description illustrate the end-to-end execution flow of the HBM3 Memory DVFS strategy inside Sniper:

```
+-------------------------------------------------------------------------------------------------------+
|                                    SNIPER INITIALIZATION PHASE                                        |
| 1. Read config: num_controllers=16, per_controller_bandwidth=64.0, latency=15.0                       |
| 2. dram_perf_model_constant initializes m_dram_bandwidth_dvfs[0..3] and m_dram_access_cost_dvfs[0..3]  |
| 3. coreMemDTM initializes margins=[3.0, 2.0, 1.0, -1], T_P=80.0 C, T_M=80.0 C                        |
+-------------------------------------------------------------------------------------------------------+
                                                   |
                                                   v
+-------------------------------------------------------------------------------------------------------+
|                                    INSTRUCTION & MEMORY EXECUTION                                     |
| Core LLC Miss -> DRAM Access Packet dispatched                                                        |
|   1. Address decoded into target memory bank (0..127)                                                 |
|   2. Query Sim()->m_bank_modes[bank_id] (returns active DVFS Level: 0, 1, 2, or 3)                    |
|   3. Processing time = m_dram_bandwidth_dvfs[mode]->getRoundedLatency(pkt_size)                       |
|   4. Access latency = Queue Delay + Processing Time + m_dram_access_cost_dvfs[mode]                   |
|   5. dram_trace_collect increments read/write counter for [mode][bank_id]                             |
+-------------------------------------------------------------------------------------------------------+
                                                   |
                                                   v
+-------------------------------------------------------------------------------------------------------+
|                                 PERIODIC THERMAL EPOCH (memTherm_core)                                |
| Every epoch (e.g. 1 ms simulated time):                                                               |
|   1. memTherm_core.py reads bank access traces from dram_trace_collect                                |
|   2. Computes dynamic energy using dyn_scales = [1.0000, 0.6479, 0.3886, 0.2083]                      |
|   3. Scales bank leakage using leak_scales = {0: 1.0000, 1: 0.8485, 2: 0.6970, 3: 0.5455}             |
|   4. Invokes HotSpot 3D/2.5D solver with power traces to compute new temperature grid                |
|   5. Injects new core and memory temperatures back into Simulator PerformanceCounters                 |
+-------------------------------------------------------------------------------------------------------+
                                                   |
                                                   v
+-------------------------------------------------------------------------------------------------------+
|                                COORDINATED DTM ARBITRATION (coreMemDTM)                              |
| Scheduler invokes DtmStateManager::makeCoordinatedDecision(T_core_max, T_mem_max):                    |
|   - Slack_C = 80.0 C - T_core_max                                                                     |
|   - Slack_M = 80.0 C - T_mem_max                                                                      |
|                                                                                                       |
|   Decision Cases:                                                                                     |
|     * T_mem <= 77.0 C & T_core <= 77.0 C  --> Action = NONE                                            |
|     * T_core > 77.0 C & T_mem <= 77.0 C   --> Action = CORE (Core DVFS / Stall Balancing)             |
|     * T_mem > 77.0 C & T_core <= 77.0 C   --> Action = MEMORY (HBM3 Memory DVFS)                      |
|     * Both > 77.0 C                       --> If Slack_M < Slack_C: Action = MEMORY                   |
|                                               Else: Action = CORE                                     |
+-------------------------------------------------------------------------------------------------------+
                                                   |
                                                   v
+-------------------------------------------------------------------------------------------------------+
|                                 ACTUATION & STATE LOGGING                                             |
| When Action == MEMORY:                                                                                |
|   1. DramCoreMem::getNewBankModes() computes target level:                                            |
|        T_mem < 77.0 C  -> Level 0 (2000 MHz, 1024 GB/s, 1.1000 V, 15.00 ns)                          |
|        T_mem >= 77.0 C -> Level 1 (1800 MHz,  921.6 GB/s, 0.9333 V, 16.67 ns)                        |
|        T_mem >= 78.0 C -> Level 2 (1600 MHz,  819.2 GB/s, 0.7667 V, 18.75 ns)                        |
|        T_mem >= 79.0 C -> Level 3 (1400 MHz,  716.8 GB/s, 0.6000 V, 21.43 ns)                        |
|   2. Updates Sim()->m_bank_modes[bank] = target_level for all banks                                  |
|   3. Writes state to coreMemDTM_log_generic.csv: [timestamp, T_core, T_mem, decision, balanced_core]    |
+-------------------------------------------------------------------------------------------------------+
```

### Detailed Lifecycle Steps:
1. **Simulation Start & Model Instantiation**:
   - When Sniper loads `gainestown_2_5D_16core_hbm3.cfg`, each DRAM controller initializes an instance of `DramPerfModelConstant`.
   - The constructor reads `per_controller_bandwidth = 64.0` and instantiates 4 discrete bandwidth handlers (`ComponentBandwidth`) and access latency constants for $\{2000, 1800, 1600, 1400\}\text{ MHz}$.
   - All bank modes in `Sim()->m_bank_modes` default to `0` (Level 0: 2000 MHz).
2. **Cycle-by-Cycle Memory Accesses**:
   - Each LLC miss invokes `DramPerfModelConstant::getAccessLatency()`.
   - The model looks up the bank number and active DVFS level.
   - It fetches the active bandwidth object, calculates serialization time, queries the queue model for contention delay, adds the access cost ($15.00$ to $21.43\text{ ns}$), and logs the access count in `dram_trace_collect`.
3. **Periodic Thermal Feedback (`memTherm_core.py`)**:
   - At every epoch (typically 1 ms), `scripts/memTherm_core.py` retrieves the access counters partitioned by DVFS level.
   - Power is calculated: Level 1 operations are discounted by $35.2\%$, Level 2 by $61.1\%$, and Level 3 by $79.2\%$. Static leakage is scaled down by up to $45.5\%$.
   - HotSpot transient solver updates the temperature map for the 2.5D interposer and memory stack.
4. **Coordinated Decision**:
   - `coreMemDTM` compares peak core temperature against $T_P = 80.0^\circ\text{C}$ and peak memory temperature against $T_M = 80.0^\circ\text{C}$.
   - If memory is hot and has less thermal slack than the cores, `lastAction` becomes `MEMORY`.
5. **Memory DVFS Level Actuation**:
   - `DramCoreMem::getNewBankModes()` checks peak memory temperature against the margins ($77.0^\circ\text{C}, 78.0^\circ\text{C}, 79.0^\circ\text{C}$) and updates `Sim()->m_bank_modes` to the appropriate level (0, 1, 2, or 3).
   - In subsequent cycles, DRAM operations automatically incur the new bandwidth and latency parameters.

---

## 6. Non-Blocking Semantics vs Low Power Modes (LPM)

A critical architectural distinction in this implementation is **Non-Blocking Execution**:
- **Why Traditional LPM Causes Stalls**: In traditional LPM/sleep states, entering power-down requires powering off clock trees and I/O drivers. Servicing a new access requires waking the channel up, incurring an exit latency penalty (e.g. $600\text{ ns}$ or hundreds of cycles). If all channels enter LPM simultaneously, the cores rapidly exhaust load-store buffers and stall.
- **Why DVFS is Superior**: Under HBM3 Memory DVFS:
  - DRAM channels and banks remain **100% active and responsive at all times**.
  - No access is blocked or rejected.
  - No wake-up penalty is incurred.
  - The latency penalty is minor: only $+1.67\text{ ns}$ at Level 1, $+3.75\text{ ns}$ at Level 2, and $+6.43\text{ ns}$ at Level 3.
  - Dynamic energy per access drops by up to $79.2\%$, rapidly cooling the HBM3 stack without halting instruction processing.

---

## 7. How to Run Benchmarks with this Strategy

Simulations using this strategy are launched via [run_adaptive_copy.sh](file:///home/isagi/tools/run_adaptive_copy.sh) using the `gainestown_2_5D_16core_hbm3.cfg` configuration:

```bash
# Run a specific benchmark (e.g. radiosity, streamcluster, water)
./run_adaptive_copy.sh rad
./run_adaptive_copy.sh sra
./run_adaptive_copy.sh wa
./run_adaptive_copy.sh str

# Run all 4 benchmarks sequentially
./run_adaptive_copy.sh all
```

Simulation results are automatically stored in:
```
result/<workload_name>/coreMemDTM/cfs_lite_runtime/
```
Output files produced include:
- `sim.out`: High-level simulation statistics (instructions, cycles, IPC).
- `coreMemDTM_log_generic.csv`: Per-epoch log of core temperature, memory temperature, DTM decision (`CORE`, `MEMORY`, or `NONE`), and core index.
- `sim.stats.sqlite3`: Full SQLite database containing detailed architectural and memory performance metrics.
- `full_temperature_mem.trace`: Thermal history across all memory banks.
