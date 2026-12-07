# Implementation Report: 3-Level Memory DVFS in CoreMemDTM

This document provides a complete technical audit and report of the implementation of **3-Level Memory Dynamic Voltage and Frequency Scaling (Memory DVFS)** within the **`coreMemDTM`** policy in the CoMeT simulator.

---

## 1. Summary of Accomplished Objectives

1. **Replaced Binary LPM with 3-Level Memory DVFS**:
   - Replaced binary Low Power Mode (0/1 channel rotation) with a fine-grained, 3-level Memory DVFS controller in `DramCoreMem::getNewBankModes()`.
   - Discrete operating levels:
     - **Mode 0 (Nominal / High)**: 800 MHz @ 1.20 V, 20.0 ns, 7.6 GB/s (100% bandwidth, 100% power).
     - **Mode 1 (Intermediate)**: 600 MHz @ 1.05 V, 26.7 ns, 5.7 GB/s (75% bandwidth, $-43\%$ dynamic power, $-12.5\%$ leakage).
     - **Mode 2 (Thermal Floor)**: 400 MHz @ 0.90 V, 40.0 ns, 3.8 GB/s (50% bandwidth, $-72\%$ dynamic power, $-25\%$ leakage).
2. **Re-enabled Memory Thermal Slack Arbitration**:
   - Re-enabled memory thermal triggers ($T_{\text{mem}} > T_{M, \text{thresh}} = 77.0^\circ\text{C}$) and slack arbitration ($coreSlack$ vs $memSlack$) in `DtmStateManager::makeCoordinatedDecision()`.
3. **Preserved CPU Core Baseline Frequencies**:
   - During memory thermal events (`lastAction == MEMORY`), CPU core frequencies remain untouched at baseline in `DVFSCoreMem::getFrequencies()`.
4. **Dynamic DRAM Timing & Bandwidth Modeling**:
   - Scaled access latency and bus processing time dynamically in `DramPerfModelConstant::getAccessLatency()` according to active bank DVFS modes.
5. **Subsystem Telemetry & Power Scaling**:
   - Extended `dram_trace_collect` to track discrete access counts per DVFS level.
   - Updated `scripts/memTherm_core.py` to calculate dynamic power with $(V/V_0)^2 \times (f/f_0)$ and leakage power with $V/V_0$.
6. **Non-Destructive Implementation**:
   - All legacy code and LPM implementations were preserved in clearly documented comments and fallback paths.

---

## 2. Matrix of All Modified Files

| # | File Path | Subsystem | Purpose & Modifications Made |
|---|:---|:---|:---|
| **1** | [`common/scheduler/policies/drampolicy.h`](file:///home/isagi/tools/common/scheduler/policies/drampolicy.h) | Scheduler Policy | Defined discrete DVFS state constants (`MEM_DVFS_LEVEL_0 = 0`, `MEM_DVFS_LEVEL_1 = 1`, `MEM_DVFS_LEVEL_2 = 2`) while preserving legacy definitions. |
| **2** | [`common/scheduler/policies/coreMemDTM.h`](file:///home/isagi/tools/common/scheduler/policies/coreMemDTM.h) | Scheduler Policy | Declared overloaded constructor, `m_mem_dvfs_temp_margins`, and `get_mem_dvfs_level()` prototype in `DramCoreMem`. |
| **3** | [`common/scheduler/policies/coreMemDTM.cc`](file:///home/isagi/tools/common/scheduler/policies/coreMemDTM.cc) | Scheduler Policy | Re-enabled coordinated slack arbitration in `makeCoordinatedDecision()`; implemented 3-level Memory DVFS in `DramCoreMem::getNewBankModes()`; ensured CPU frequencies remain untouched during memory events. |
| **4** | [`common/system/simulator.cc`](file:///home/isagi/tools/common/system/simulator.cc) | Simulator Kernel | Initialized DRAM bank status map to `MEM_DVFS_LEVEL_0` (0) so memory starts in nominal high-performance mode. |
| **5** | [`common/performance_model/dram_perf_model_constant.h`](file:///home/isagi/tools/common/performance_model/dram_perf_model_constant.h) | Performance Model | Added arrays for discrete DVFS access latencies (`m_dram_access_cost_dvfs[3]`) and scaled bandwidth components (`m_dram_bandwidth_dvfs[3]`). |
| **6** | [`common/performance_model/dram_perf_model_constant.cc`](file:///home/isagi/tools/common/performance_model/dram_perf_model_constant.cc) | Performance Model | Loaded DVFS parameters and initialized `ComponentBandwidth` and latencies; updated `getAccessLatency()` to dynamically scale bus transfer time and access latency based on active bank mode. |
| **7** | [`common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.h`](file:///home/isagi/tools/common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.h) | Memory Telemetry | Added `NUM_MEM_DVFS_LEVELS (3)`, per-level counters to `read_trace_data` and `write_trace_data`, and declared export arrays. |
| **8** | [`common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.cc`](file:///home/isagi/tools/common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.cc) | Memory Telemetry | Implemented per-level counters in `dram_read_trace()` and `dram_write_trace()`, epoch accumulation, and export arrays. |
| **9** | [`common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_cntlr.cc`](file:///home/isagi/tools/common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_cntlr.cc) | Controller Telemetry | Registered statistics metrics for `bank_read_access_counter_dvfs_l[0-2]` and `bank_write_access_counter_dvfs_l[0-2]`. |
| **10** | [`scripts/memTherm_core.py`](file:///home/isagi/tools/scripts/memTherm_core.py) | Power / Thermal Engine | Added stats getters for DVFS counters; updated `calc_power_trace()` to scale dynamic power ($P_{\text{dyn}} \propto V^2 f$); updated `write_bank_leakage_trace()` to write leakage multipliers ($V/V_0$) to `bank_mode.trace` for HotSpot. |
| **11** | [`config/base.cfg`](file:///home/isagi/tools/config/base.cfg) | Configuration | Added `[perf_model/dram/dvfs]` section and updated `[scheduler/coreMemDTM]` with DVFS margins, frequencies, voltages, and latencies. |
| **12** | [`test/thermal_example/sim.cfg`](file:///home/isagi/tools/test/thermal_example/sim.cfg) | Configuration | Added `[perf_model/dram/dvfs]` section and updated `[scheduler/coreMemDTM]` with DVFS arrays. |

---

## 3. Detailed File-by-File Changes

### 3.1 [`common/scheduler/policies/drampolicy.h`](file:///home/isagi/tools/common/scheduler/policies/drampolicy.h)
Added constants for discrete Memory DVFS levels:
```cpp
// Memory DVFS Operating Levels
#define MEM_DVFS_LEVEL_0 0  // Nominal / High (800 MHz, 1.20 V)
#define MEM_DVFS_LEVEL_1 1  // Intermediate Throttling (600 MHz, 1.05 V)
#define MEM_DVFS_LEVEL_2 2  // Thermal Floor Throttling (400 MHz, 0.90 V)

// Legacy definitions preserved for backward compatibility
#define LOW_POWER 0
#define NORMAL_POWER 1
```

---

### 3.2 [`common/scheduler/policies/coreMemDTM.h`](file:///home/isagi/tools/common/scheduler/policies/coreMemDTM.h)
Extended `DramCoreMem` class definition:
```cpp
class DramCoreMem : public DramPolicy {
public:
    DramCoreMem(
        const PerformanceCounters *performanceCounters,
        int numberOfBanks,
        DtmStateManager *dtmManager,
        const std::vector<float>& tempThresholds_M,
        const std::vector<int>& channelCounts_L
    );

    // [Memory DVFS] Overloaded constructor supporting explicit memory DVFS margins
    DramCoreMem(
        const PerformanceCounters *performanceCounters,
        int numberOfBanks,
        DtmStateManager *dtmManager,
        const std::vector<float>& tempThresholds_M,
        const std::vector<int>& channelCounts_L,
        const std::vector<float>& mem_dvfs_temp_margins
    );

    virtual std::map<int, int> getNewBankModes(std::map<int, int> old_bank_modes);

    // [Memory DVFS] Helper to evaluate active DVFS level from peak memory temperature
    int get_mem_dvfs_level(float T_mem_max, float T_M);

private:
    const PerformanceCounters *m_performanceCounters;
    DtmStateManager *m_dtmManager;
    int m_numberOfBanks;
    std::vector<float> m_tempThresholds_M;
    std::vector<int> m_channelCounts_L;
    // [Memory DVFS] Temperature margins below T_M for triggering Memory DVFS levels
    std::vector<float> m_mem_dvfs_temp_margins;
};
```

---

### 3.3 [`common/scheduler/policies/coreMemDTM.cc`](file:///home/isagi/tools/common/scheduler/policies/coreMemDTM.cc)
1. **Re-enabled Coordinated Decision Logic in `makeCoordinatedDecision()`**:
   ```cpp
   coreHeated = (peakCoreTemp > coreDtmThreshold);
   memHeated = (peakMemTemp > memDtmThreshold);

   if (coreHeated && !memHeated) {
       lastAction = CORE;
   }
   else if (!coreHeated && memHeated) {
       lastAction = MEMORY;
   }
   else if (coreHeated && memHeated) {
       float coreSlack = coreTempLimit - peakCoreTemp;
       float memSlack = memTempLimit - peakMemTemp;
       lastAction = (coreSlack <= memSlack) ? CORE : MEMORY;
   }
   else {
       lastAction = NONE;
   }
   ```
2. **Implemented Memory DVFS in `DramCoreMem`**:
   ```cpp
   int DramCoreMem::get_mem_dvfs_level(float T_mem_max, float T_M)
   {
       int target_dvfs_level = MEM_DVFS_LEVEL_0;
       for (size_t i = 0; i < m_mem_dvfs_temp_margins.size(); ++i) {
           if (m_mem_dvfs_temp_margins[i] < 0.0f) break;
           float threshold = T_M - m_mem_dvfs_temp_margins[i];
           if (T_mem_max >= threshold) {
               target_dvfs_level = std::min((int)i + 1, (int)MEM_DVFS_LEVEL_2);
           }
       }
       return target_dvfs_level;
   }

   std::map<int, int> DramCoreMem::getNewBankModes(std::map<int, int> old_bank_modes)
   {
       std::map<int, int> new_bank_modes;
       for (int i = 0; i < m_numberOfBanks; ++i) {
           new_bank_modes[i] = MEM_DVFS_LEVEL_0;
       }

       float T_mem_max = 0.0f;
       for (int i = 0; i < m_numberOfBanks; ++i) {
           float temp = m_performanceCounters->getTemperatureOfBank(i);
           if (temp > T_mem_max) T_mem_max = temp;
       }

       int target_dvfs_level = MEM_DVFS_LEVEL_0;
       if (m_dtmManager->getLastDecision() == MEMORY || (T_mem_max >= m_dtmManager->getMemTempLimit())) {
           float T_M = m_dtmManager->getMemTempLimit();
           target_dvfs_level = get_mem_dvfs_level(T_mem_max, T_M);
       }

       for (int i = 0; i < m_numberOfBanks; ++i) {
           new_bank_modes[i] = target_dvfs_level;
       }
       return new_bank_modes;
   }
   ```
3. **Core Isolation in `DVFSCoreMem::getFrequencies()`**:
   When `lastDecision == MEMORY`, `final_frequencies` is returned unmodified without stall balancing.

---

### 3.4 [`common/performance_model/dram_perf_model_constant.cc`](file:///home/isagi/tools/common/performance_model/dram_perf_model_constant.cc)
1. **Initialized 3 DVFS Operating Points**:
   ```cpp
   float base_bandwidth = Sim()->getCfg()->getFloat("perf_model/dram/per_controller_bandwidth");
   float freqs[3] = {800.0f, 600.0f, 400.0f};
   float latencies_ns[3] = {20.0f, 26.7f, 40.0f};

   for (int i = 0; i < 3; ++i) {
       float scaled_bw = base_bandwidth * (freqs[i] / freqs[0]);
       m_dram_bandwidth_dvfs[i] = new ComponentBandwidth(8 * scaled_bw);
       m_dram_access_cost_dvfs[i] = SubsecondTime::FS() * static_cast<uint64_t>(TimeConverter<float>::NStoFS(latencies_ns[i]));
   }
   ```
2. **Dynamic Latency Evaluation in `getAccessLatency()`**:
   ```cpp
   int bank_mode = Sim()->m_bank_modes[bank_nr];
   if (bank_mode < 0 || bank_mode >= 3) bank_mode = 0;

   SubsecondTime processing_time = m_dram_bandwidth_dvfs[bank_mode]->getRoundedLatency(8 * pkt_size);
   SubsecondTime access_cost = m_dram_access_cost_dvfs[bank_mode];
   SubsecondTime access_latency = queue_delay + processing_time + access_cost;
   ```

---

### 3.5 [`common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.cc`](file:///home/isagi/tools/common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.cc)
1. Added per-level arrays:
   ```cpp
   UInt64 read_access_count_per_bank_dvfs[NUM_MEM_DVFS_LEVELS][MAX_NUM_OF_BANKS];
   UInt64 read_access_count_export_dvfs[NUM_MEM_DVFS_LEVELS][MAX_NUM_OF_BANKS];
   UInt64 write_access_count_per_bank_dvfs[NUM_MEM_DVFS_LEVELS][MAX_NUM_OF_BANKS];
   UInt64 write_access_count_export_dvfs[NUM_MEM_DVFS_LEVELS][MAX_NUM_OF_BANKS];
   ```
2. Updated trace functions:
   ```cpp
   int mode = Sim()->m_bank_modes[read_bank_accessed];
   if (mode < 0 || mode >= NUM_MEM_DVFS_LEVELS) mode = 0;
   ++read_access_count_per_bank_dvfs[mode][read_bank_accessed];
   ```

---

### 3.6 [`scripts/memTherm_core.py`](file:///home/isagi/tools/scripts/memTherm_core.py)
1. **Dynamic Power Calculation**:
   ```python
   dyn_scales = [1.000, 0.5742, 0.28125]
   if has_dvfs:
       dyn_energy = sum((self.access_rates_rd_dvfs[l][bank] * energy_per_read_access +
                         self.access_rates_wr_dvfs[l][bank] * energy_per_write_access) * dyn_scales[l] for l in range(3))
       bank_power_trace[bank] = dyn_energy / (timestep * 1000) + bank_static_power + avg_refresh_power
   ```
2. **Leakage Power Multipliers**:
   ```python
   leak_scales = {0: 1.000, 1: 0.875, 2: 0.750}
   for bank in range(NUM_BANKS):
       mode = bank_mode_trace[bank]
       leakage = leak_scales.get(mode, 1.0) if mem_dtm != 'off' else 1.0
       bank_mode_trace_string += "{:.3f}".format(leakage) + '\t'
   ```

---

### 3.7 Configuration Files ([`config/base.cfg`](file:///home/isagi/tools/config/base.cfg) & [`test/thermal_example/sim.cfg`](file:///home/isagi/tools/test/thermal_example/sim.cfg))
Added parameters:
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

## 4. Validation and Verification Results

### 4.1 Build Verification
- Full project compilation completed successfully:
  ```bash
  make -j$(nproc)
  ```
- Result: **Exit Code 0**, generating `lib/libcarbon_sim.a` and `lib/sniper` without any compilation or linker errors.

### 4.2 Mathematical & Algorithmic Unit Test
Executed validation suite [`scripts/test_memdvfs_validation.py`](file:///home/isagi/tools/scripts/test_memdvfs_validation.py):
- **Slack Arbitration**: Verified proper transition to `MEMORY` decision when $T_{\text{mem}} > 77.0^\circ\text{C}$ and $memSlack < coreSlack$.
- **Level Mapping**: Verified exact transition points at $77.0^\circ\text{C}$ (Level 1) and $79.0^\circ\text{C}$ (Level 2).
- **Latency & Bandwidth**: Verified 20.0 ns, 26.7 ns, and 40.0 ns latencies and 7.6, 5.7, and 3.8 GB/s bandwidths.
- **Power Scaling**: Verified $1.000\times$, $0.574\times$, and $0.281\times$ dynamic scaling and $1.000\times$, $0.875\times$, and $0.750\times$ static leakage scaling.
- Result: **ALL MEMORY DVFS VALIDATION TESTS PASSED SUCCESSFULLY!**

### 4.3 Simulation Integration Test
- Ran test simulation in `test/thermal_example` with `memTherm_core`:
  - Verified clean execution and generation of `sim.stats.sqlite3` and `sim.info`.
