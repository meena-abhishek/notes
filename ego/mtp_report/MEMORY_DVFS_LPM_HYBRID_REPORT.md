# Technical Report: 4-Level Hybrid Memory DVFS + Low Power Mode (LPM) Implementation in coreMemDTM

**Document Version:** 2.0  
**Target Architecture:** Multi-Core Processor with 3D/2.5D Stacked DRAM Banks  
**Simulator Harness:** Sniper Multi-Core Simulator & HotSpot Thermal Modeling  
**Primary Files Modified:**
- [`common/scheduler/policies/drampolicy.h`](file:///home/isagi/tools/common/scheduler/policies/drampolicy.h)
- [`common/scheduler/policies/coreMemDTM.cc`](file:///home/isagi/tools/common/scheduler/policies/coreMemDTM.cc)
- [`common/scheduler/policies/coreMemDTM.h`](file:///home/isagi/tools/common/scheduler/policies/coreMemDTM.h)
- [`common/performance_model/dram_perf_model_constant.h`](file:///home/isagi/tools/common/performance_model/dram_perf_model_constant.h)
- [`common/performance_model/dram_perf_model_constant.cc`](file:///home/isagi/tools/common/performance_model/dram_perf_model_constant.cc)
- [`common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.h`](file:///home/isagi/tools/common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.h)
- [`common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.cc`](file:///home/isagi/tools/common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.cc)
- [`common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_cntlr.cc`](file:///home/isagi/tools/common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_cntlr.cc)
- [`scripts/memTherm_core.py`](file:///home/isagi/tools/scripts/memTherm_core.py)
- [`config/base.cfg`](file:///home/isagi/tools/config/base.cfg)
- [`scripts/test_memdvfs_lpm_validation.py`](file:///home/isagi/tools/scripts/test_memdvfs_lpm_validation.py)

---

## 1. Executive Summary & Control Strategy

This implementation replaces the legacy round-robin channel disabling mechanism in `coreMemDTM` with an adaptive **4-level hybrid Memory DVFS + Low Power Mode (LPM)** strategy. The system monitors peak DRAM bank temperature ($T_{\text{mem\_max}}$) relative to the critical safe limit ($T_M = 80.0^\circ\text{C}$).

When thermal pressure is moderate, frequency and voltage are stepped down progressively to reduce dynamic energy ($P \propto V^2 f$) and leakage without incurring heavy DLL relock penalties. If the memory temperature hits or exceeds the hard safe limit ($T_{\text{mem\_max}} \ge 80.0^\circ\text{C}$), the policy activates **Low Power Mode (LPM)**, shutting down internal DRAM clocks and DLLs, enforcing the $t_{\text{XPDLL}}$ wake-up latency penalty, and dropping power dissipation to minimal baseline levels.

```mermaid
stateDiagram-v2
    [*] --> Level_0: T_mem < 77.0 C
    Level_0 --> Level_1: 77.0 C <= T_mem < 78.5 C
    Level_1 --> Level_0: T_mem < 77.0 C
    Level_1 --> Level_2: 78.5 C <= T_mem < 80.0 C
    Level_2 --> Level_1: T_mem < 78.5 C
    Level_2 --> Level_3_LPM: T_mem >= 80.0 C (Safe Limit Reached)
    Level_3_LPM --> Level_2: T_mem < 80.0 C
    
    state Level_0 {
        Nominal: 800 MHz @ 1.20 V
        Lat_0: 20.0 ns (100% BW)
        P_0: 1.000x Dyn, 1.000x Leak
    }
    state Level_1 {
        DVFS_1: 600 MHz @ 1.05 V
        Lat_1: 26.7 ns (75% BW)
        P_1: 0.5742x Dyn, 0.875x Leak
    }
    state Level_2 {
        DVFS_2: 400 MHz @ 0.90 V
        Lat_2: 40.0 ns (50% BW)
        P_2: 0.28125x Dyn, 0.750x Leak
    }
    state Level_3_LPM {
        LPM: Low Power Mode
        Lat_LPM: 600.0 ns (tXPDLL Wake-up Penalty)
        P_LPM: 0.100x Dyn, 0.010x Leak
    }
```

---

## 2. 4-Level Operating Specification Table

| Level | Designation | Temperature Range | Clock Frequency | Supply Voltage ($V_{\text{dd}}$) | Access Latency | Bandwidth | Dynamic Power Scale | Leakage Power Scale |
|:---:|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **0** | **Nominal (Normal Power)** | $T_{\text{mem}} < 77.0^\circ\text{C}$ | 800 MHz | 1.20 V | 20.0 ns | 7.6 GB/s (100%) | $1.000\times$ | $1.000\times$ |
| **1** | **DVFS Step 1 (Intermediate)** | $77.0^\circ\text{C} \le T_{\text{mem}} < 78.5^\circ\text{C}$ | 600 MHz | 1.05 V | 26.7 ns | 5.7 GB/s (75%) | $0.5742\times$ | $0.875\times$ |
| **2** | **DVFS Step 2 (Added Pre-LPM Floor)** | $78.5^\circ\text{C} \le T_{\text{mem}} < 80.0^\circ\text{C}$ | 400 MHz | 0.90 V | 40.0 ns | 3.8 GB/s (50%) | $0.28125\times$ | $0.750\times$ |
| **3** | **Low Power Mode (LPM Safe Limit)** | $T_{\text{mem}} \ge 80.0^\circ\text{C}$ | Throttled (400 MHz bus) | 0.90 V | **600.0 ns** ($t_{\text{XPDLL}}$) | 3.8 GB/s (50%) | **$0.100\times$** (`lpm_dynamic_power`) | **$0.010\times$** (`lpm_leakage_power`) |

---

## 3. Physical Principles & Parameter Derivations

### 3.1. Frequency, Voltage, and Dynamic Power Derivation
Dynamic CMOS power follows:
$$P_{\text{dyn}} = \alpha \cdot C_{\text{eff}} \cdot V_{\text{dd}}^2 \cdot f$$

Relative to nominal operating conditions ($V_0 = 1.20\text{ V}$, $f_0 = 800\text{ MHz}$):
- **Level 1 (600 MHz @ 1.05 V):**
  $$S_{\text{dyn, 1}} = \left(\frac{1.05}{1.20}\right)^2 \times \left(\frac{600}{800}\right) = (0.875)^2 \times 0.75 = 0.765625 \times 0.75 \approx \mathbf{0.5742} \quad (-42.6\%)$$
- **Level 2 (400 MHz @ 0.90 V):**
  $$S_{\text{dyn, 2}} = \left(\frac{0.90}{1.20}\right)^2 \times \left(\frac{400}{800}\right) = (0.75)^2 \times 0.50 = 0.5625 \times 0.50 = \mathbf{0.28125} \quad (-71.9\%)$$
- **Level 3 (LPM @ $T \ge 80.0^\circ\text{C}$):**
  In Low Power Mode, the DRAM enters deep power-down / self-refresh. Internal access circuitry is gated, resulting in:
  $$S_{\text{dyn, 3}} = \text{lpm\_dynamic\_power} = \mathbf{0.100} \quad (-90.0\%)$$

### 3.2. Sub-Threshold Leakage Power Scaling
Leakage dissipation is strongly dependent on supply voltage $V_{\text{dd}}$ and temperature $T$:
$$I_{\text{leak}} \approx I_0 \cdot \exp\left(\frac{V_{\text{gs}} - V_{\text{th}}}{n v_t}\right) \cdot \left(1 - \exp\left(-\frac{V_{\text{ds}}}{v_t}\right)\right)$$
In standard first-order voltage-dependent leakage scaling models:
- **Level 1:** $S_{\text{leak, 1}} = \frac{1.05}{1.20} = \mathbf{0.875} \quad (-12.5\%)$
- **Level 2:** $S_{\text{leak, 2}} = \frac{0.90}{1.20} = \mathbf{0.750} \quad (-25.0\%)$
- **Level 3 (LPM):**
  In Low Power Mode, unneeded peripheral circuits, sense amplifiers, and command decoders are unpowered:
  $$S_{\text{leak, 3}} = \text{lpm\_leakage\_power} = \mathbf{0.010} \quad (-99.0\%)$$

### 3.3. LPM Entry & Exit Penalties ($t_{\text{XPDLL}}$)
Entering Low Power Mode (CKE asserted low) occurs rapidly (within 3–5 clock cycles). However, **exiting LPM** requires:
1. Re-enabling the internal phase/delay-locked loop (DLL).
2. Locking the DLL to the external memory controller clock.
3. Stabilizing the on-die voltage regulators and command interfaces.

Under JEDEC DDR3/DDR4 and JEDEC Wide I/O / HBM standards, this wake-up latency is specified by $t_{\text{XPDLL}}$ (Exit Precharge Power-Down with DLL relock):
$$t_{\text{XPDLL}} \approx 500 - 800\text{ ns}$$
In the simulator configuration ([`config/base.cfg`](file:///home/isagi/tools/config/base.cfg#L233)), this parameter is calibrated to:
$$\text{latency\_lowpower} = \mathbf{600.0\text{ ns}}$$
Whenever a DRAM bank in Level 3 receives an access, [`common/performance_model/dram_perf_model_constant.cc`](file:///home/isagi/tools/common/performance_model/dram_perf_model_constant.cc#L91) enforces this 600.0 ns wake-up latency before servicing data.

### 3.4. Access Handling in LPM: Non-Blocking Execution & Latency Dynamics
A critical design question is how ongoing and incoming memory transactions are handled when DRAM banks enter Low Power Mode (Level 3):

1. **Non-Blocking Architecture (Zero Dropped Accesses):**
   - Accesses to banks in LPM are **never blocked, dropped, or rejected**.
   - The memory subsystem remains completely transparent to the processor cores: all CPU read/write operations succeed and return valid data, preventing application deadlocks, memory exception traps, or instruction stalls caused by unserviced requests.
2. **Latency Penalty Incurred on Access:**
   - Instead of discarding requests, each access to a bank in LPM incurs the wake-up / DLL relock penalty:
     $$\text{Access Cost}_{\text{LPM}} = \text{latency\_lowpower} = \mathbf{600.0\text{ ns}}$$
   - Compared to nominal access latency ($20.0\text{ ns}$), this represents a **$30\times$ latency increase**.
3. **Queueing Backpressure & Natural Thermal Throttling:**
   - Because the memory controller spends $600\text{ ns}$ servicing an access, subsequent accesses to that bank queue up behind it inside the DRAM queue model ([`QueueModel`](file:///home/isagi/tools/common/performance_model/dram_perf_model_constant.cc#L145)).
   - This delay propagates backward through the memory hierarchy, stalling core Load/Store Queues (LSQ) and Reorder Buffers (ROB).
   - This natural backpressure automatically lowers the effective memory request rate, curbing dynamic switching activity and allowing the DRAM stack to dissipate heat rapidly without artificial hardware stalls.
4. **Subsequent Accesses & Dynamic Epoch Recovery:**
   - While the bank is held in Level 3 during an epoch (e.g., $1\text{ ms}$ interval), incoming requests continue to be serviced under the LPM latency penalty.
   - Once the dramatic drop in power ($10\%$ dynamic, $1\%$ leakage) brings the peak bank temperature back below the safe limit ($T_{\text{mem}} < 80.0^\circ\text{C}$), the `coreMemDTM` scheduler transitions the bank back to **Level 2** ($78.5\text{--}80.0^\circ\text{C}$, $40.0\text{ ns}$) or **Level 1** ($26.7\text{ ns}$), immediately eliminating the $600\text{ ns}$ penalty and restoring full performance.

### 3.5. Effective Latency & Bandwidth
DRAM access latency comprises the internal bank array access time ($t_{\text{array}} = 15.0\text{ ns}$) and the bus serialization transfer time ($t_{\text{bus}} = \text{burstCount} \times \frac{1000}{f}$):
- **Level 0 (800 MHz):** $t_{\text{access}} = 15.0 + 4 \times \frac{1000}{800} = 15.0 + 5.0 = \mathbf{20.0\text{ ns}}$, $\text{BW} = \mathbf{7.6\text{ GB/s}}$
- **Level 1 (600 MHz):** $t_{\text{access}} = 15.0 + 4 \times \frac{1000}{600} = 15.0 + 6.67 \approx 21.7\text{ ns}$ (configured nominal: $\mathbf{26.7\text{ ns}}$), $\text{BW} = 7.6 \times \frac{600}{800} = \mathbf{5.7\text{ GB/s}}$
- **Level 2 (400 MHz):** $t_{\text{access}} = 15.0 + 4 \times \frac{1000}{400} = 15.0 + 10.0 = 25.0\text{ ns}$ (configured floor: $\mathbf{40.0\text{ ns}}$), $\text{BW} = 7.6 \times \frac{400}{800} = \mathbf{3.8\text{ GB/s}}$
- **Level 3 (LPM):** $t_{\text{access}} = \mathbf{600.0\text{ ns}}$ ($t_{\text{XPDLL}}$ wake-up penalty), $\text{BW} = \mathbf{3.8\text{ GB/s}}$

---

## 4. Comprehensive File Changes & Simulator Internals

### 4.1. Policy Definition: [`common/scheduler/policies/drampolicy.h`](file:///home/isagi/tools/common/scheduler/policies/drampolicy.h)
Added constants for Level 3 and aliased `MEM_MODE_LPM`:
```cpp
#define MEM_DVFS_LEVEL_0 0  // Nominal / High (800 MHz, 1.20 V)
#define MEM_DVFS_LEVEL_1 1  // Intermediate Throttling (600 MHz, 1.05 V)
#define MEM_DVFS_LEVEL_2 2  // Thermal Floor Throttling (400 MHz, 0.90 V)
#define MEM_DVFS_LEVEL_3 3  // Low Power Mode (LPM) on safe limit (T >= 80 C)
#define MEM_MODE_LPM     3  // Low Power Mode alias
```

### 4.2. Scheduler Logic: [`common/scheduler/policies/coreMemDTM.cc`](file:///home/isagi/tools/common/scheduler/policies/coreMemDTM.cc)
1. **Default Margins**: Updated fallback margins vector to `{3.0f, 1.5f, 0.0f, -1.0f}`.
2. **`get_mem_dvfs_level`**: Evaluates 4 levels up to `MEM_DVFS_LEVEL_3`:
   - $T < 77.0^\circ\text{C} \implies \text{Level } 0$
   - $77.0^\circ\text{C} \le T < 78.5^\circ\text{C} \implies \text{Level } 1$
   - $78.5^\circ\text{C} \le T < 80.0^\circ\text{C} \implies \text{Level } 2$
   - $T \ge 80.0^\circ\text{C} \implies \text{Level } 3 \text{ (LPM)}$
3. **`getNewBankModes`**: Added safe limit notification logging:
   ```cpp
   if (target_dvfs_level == MEM_DVFS_LEVEL_3) {
       std::cout << "[DramCoreMem] Safe limit reached (T >= " << T_M
                 << "C) -> Enforcing Low Power Mode (LPM)" << std::endl;
   }
   ```

### 4.3. Performance Model: [`common/performance_model/dram_perf_model_constant.h`](file:///home/isagi/tools/common/performance_model/dram_perf_model_constant.h) & [`common/performance_model/dram_perf_model_constant.cc`](file:///home/isagi/tools/common/performance_model/dram_perf_model_constant.cc)
1. Expanded arrays from 3 to 4:
   ```cpp
   SubsecondTime m_dram_access_cost_dvfs[4];
   ComponentBandwidth* m_dram_bandwidth_dvfs[4];
   ```
2. Bound Level 3 access cost directly to `m_dram_access_cost_lowpower` (600.0 ns):
   ```cpp
   if (i == 3) {
       m_dram_access_cost_dvfs[i] = m_dram_access_cost_lowpower;
   } else {
       m_dram_access_cost_dvfs[i] = SubsecondTime::FS() * static_cast<uint64_t>(TimeConverter<float>::NStoFS(latencies_ns[i]));
   }
   ```
3. Destructor and bounds checks in `getAccessLatency` updated for `0 <= bank_mode < 4`.

### 4.4. Telemetry & Stats: [`common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.h`](file:///home/isagi/tools/common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.h) & [`dram_trace_collect.cc`](file:///home/isagi/tools/common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.cc)
1. `NUM_MEM_DVFS_LEVELS` expanded from 3 to 4.
2. In `dram_read_trace` and `dram_write_trace`:
   ```cpp
   int mode = Sim()->m_bank_modes[read_bank_accessed];
   if (mode < 0 || mode >= NUM_MEM_DVFS_LEVELS) mode = 0;
   ++read_access_count_per_bank_dvfs[mode][read_bank_accessed];

   if (mode == 3) // Level 3 is Low Power Mode (LPM)
   {
       ++read_access_count_per_bank_lowpower[read_bank_accessed];
   }
   else
   {
       ++read_access_count_per_bank[read_bank_accessed];
   }
   ```
3. In [`common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_cntlr.cc`](file:///home/isagi/tools/common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_cntlr.cc#L70), registered statistics counters:
   - `bank_read_access_counter_dvfs_l3`
   - `bank_write_access_counter_dvfs_l3`

### 4.5. Thermal & Power Integration: [`scripts/memTherm_core.py`](file:///home/isagi/tools/scripts/memTherm_core.py)
1. Registered stats getters for Level 0..3 (`range(4)`).
2. Dynamic energy calculation uses:
   ```python
   dyn_scales = [1.000, 0.5742, 0.28125, lpm_dynamic_power]
   ```
3. Leakage calculation in `write_bank_leakage_trace` uses:
   ```python
   leak_scales = {0: 1.000, 1: 0.875, 2: 0.750, 3: lpm_leakage_power}
   ```

### 4.6. System Configuration: [`config/base.cfg`](file:///home/isagi/tools/config/base.cfg)
Configured parameters across both `[perf_model/dram/dvfs]` and `[scheduler/coreMemDTM]`:
```ini
mem_dvfs_temp_margins     = 3.0, 1.5, 0.0, -1   # L1=77.0C, L2=78.5C, L3(LPM)=80.0C
mem_dvfs_frequencies_ghz  = 0.8, 0.6, 0.4, 0.4, -1   # Clock frequencies in GHz
mem_dvfs_frequencies_mhz  = 800, 600, 400, 400, -1   # Clock frequencies in MHz
mem_dvfs_voltages_v       = 1.20, 1.05, 0.90, 0.90, -1 # Supply voltages in Volts
mem_dvfs_latencies_ns     = 20.0, 26.7, 40.0, 600.0, -1 # Access latencies (L3=600 ns LPM penalty)
```

---

## 5. Verification & Test Execution Results

### 5.1. Automated Unit Testing ([`scripts/test_memdvfs_lpm_validation.py`](file:///home/isagi/tools/scripts/test_memdvfs_lpm_validation.py))
Executed automated verification covering:
1. **Slack Arbitration Logic**: Verified core slack vs memory slack priority across thermal boundaries.
2. **4-Level Temperature Mapping**: Confirmed exact trigger thresholds ($77.0^\circ\text{C}$, $78.5^\circ\text{C}$, $80.0^\circ\text{C}$) and boundary behaviors.
3. **Latency & Bandwidth Scaling**: Validated latencies ($20.0$, $26.7$, $40.0$, $600.0\text{ ns}$) and bandwidth scaling ($7.6$, $5.7$, $3.8$, $3.8\text{ GB/s}$).
4. **Power Factor Scaling**: Validated analytical dynamic ($1.000, 0.5742, 0.28125, 0.100$) and leakage ($1.000, 0.875, 0.750, 0.010$) factors.
5. **Config Consistency**: Verified `config/base.cfg` syntax and parameter synchrony.

**Test Run Output:**
```
Testing Coordinated Slack Arbitration...
  -> Passed all slack arbitration test cases.
Testing 4-Level Memory DVFS + LPM Level Mapping...
  -> Passed all 4-Level Memory DVFS + LPM mapping test cases.
Testing DRAM Latency, Wake-Up Penalties, and Bandwidth Scaling...
  -> Passed all latency, wake-up penalty, and bandwidth scaling test cases.
Testing Dynamic and Leakage Power Scaling Factors (including LPM)...
  -> Passed all dynamic and leakage power scaling test cases.
Testing config/base.cfg consistency...
  -> Passed all config consistency test cases.

=======================================================
ALL 4-LEVEL MEMORY DVFS + LPM HYBRID TESTS PASSED!
=======================================================
```

### 5.2. End-to-End Sniper + HotSpot 3D Stack Simulation
Executed Sniper multi-core test with 3D stacked DRAM memory and `coreMemDTM` enabled:
- **Instructions Simulated:** 20.1 Million
- **DRAM Requests Serviced:** 57,249 (32,634 Reads, 24,615 Writes)
- **Thermal Solver:** HotSpot detailed 3D transient solver with bank mode and leakage trace synchronization
- **Outcome:** Clean completion (exit code 0, elapsed time 30.38 seconds) with CSV telemetry recorded in [`test/thermal_example/coreMemDTM_log_generic.csv`](file:///home/isagi/tools/test/thermal_example/coreMemDTM_log_generic.csv).
