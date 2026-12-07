# HBM3 Memory DVFS Implementation Report (sc.png Specification)

## 1. Overview & Specification Table

This report details the implementation of the **HBM3 4-Level Memory DVFS Strategy** in the `coreMemDTM` thermal management policy within the Sniper multicore simulator. The implementation directly adheres to the operating points provided in `sc.png`.

### HBM3 Operating Points Table (sc.png)

| Level | Frequency (MHz) | Total Bandwidth (GB/s) | Per-Channel BW (GB/s) | Supply Voltage (V) | Latency (ns) | Dynamic Power Scale ($V^2 f / V_0^2 f_0$) | Leakage Power Scale ($V / V_0$) | Thermal Trigger (Margin below $T_M=80^\circ\text{C}$) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **0** | **2000** | **1024.0** | 64.0 | **1.1000** | **15.00** | 1.0000 (100.0%) | 1.0000 (100.0%) | Nominal ($T_{\text{mem}} < 77.0^\circ\text{C}$) |
| **1** | **1800** | **921.6**  | 57.6 | **0.9333** | **16.67** | 0.6479 (64.8%)  | 0.8485 (84.8%)  | Margin 3.0 ($77.0^\circ\text{C} \le T_{\text{mem}} < 78.0^\circ\text{C}$) |
| **2** | **1600** | **819.2**  | 51.2 | **0.7667** | **18.75** | 0.3886 (38.9%)  | 0.6970 (69.7%)  | Margin 2.0 ($78.0^\circ\text{C} \le T_{\text{mem}} < 79.0^\circ\text{C}$) |
| **3** | **1400** | **716.8**  | 44.8 | **0.6000** | **21.43** | 0.2083 (20.8%)  | 0.5455 (54.5%)  | Margin 1.0 ($T_{\text{mem}} \ge 79.0^\circ\text{C}$) |

---

## 2. Mathematical Modeling & Derivations

### 2.1 Bandwidth Scaling
HBM3 architecture features 16 pseudo-channels across the stack:
$$\text{Per-Channel Bandwidth}(f) = \frac{\text{Total Bandwidth}(f)}{16}$$
- Nominal: $1024.0\text{ GB/s} / 16 = 64.0\text{ GB/s}$
- Level 1: $921.6\text{ GB/s} / 16 = 57.6\text{ GB/s}$
- Level 2: $819.2\text{ GB/s} / 16 = 51.2\text{ GB/s}$
- Level 3: $716.8\text{ GB/s} / 16 = 44.8\text{ GB/s}$

Bandwidth scales in direct proportionality to clock frequency:
$$\text{BW}(f) = \text{BW}_0 \times \left(\frac{f}{f_0}\right) = 64.0 \times \left(\frac{f}{2000}\right)$$

### 2.2 Access Latency Derivation
From the table values:
- Level 0: $\frac{30000}{2000} = 15.00\text{ ns}$
- Level 1: $\frac{30000}{1800} = 16.667\text{ ns} \approx 16.67\text{ ns}$
- Level 2: $\frac{30000}{1600} = 18.75\text{ ns}$
- Level 3: $\frac{30000}{1400} = 21.428\text{ ns} \approx 21.43\text{ ns}$

This corresponds exactly to a constant memory cycle count of **30 memory clock cycles**:
$$t_{\text{access}}(f) = 30 \times t_{\text{ck}}(f) = 30 \times \frac{1000}{f\text{ [MHz]}} = \frac{30000}{f}\text{ ns}$$

### 2.3 Power Scaling Factors
- **Dynamic Energy/Power** scales quadratically with voltage and linearly with frequency:
  $$S_{\text{dyn}}(i) = \left(\frac{V_i}{V_0}\right)^2 \times \left(\frac{f_i}{f_0}\right)$$
  - Level 0: $(1.1000/1.1000)^2 \times (2000/2000) = 1.0000$
  - Level 1: $(0.9333/1.1000)^2 \times (1800/2000) = 0.6479$
  - Level 2: $(0.7667/1.1000)^2 \times (1600/2000) = 0.3886$
  - Level 3: $(0.6000/1.1000)^2 \times (1400/2000) = 0.2083$ (cuts dynamic power by **$79.2\%$**)

- **Leakage Power** scales linearly with voltage:
  $$S_{\text{leak}}(i) = \frac{V_i}{V_0}$$
  - Level 0: $1.1000/1.1000 = 1.0000$
  - Level 1: $0.9333/1.1000 = 0.8485$
  - Level 2: $0.7667/1.1000 = 0.6970$
  - Level 3: $0.6000/1.1000 = 0.5455$ (cuts leakage power by **$45.5\%$**)

---

## 3. Coordinated Thermal Management Architecture

In `coreMemDTM`, arbitration between core cooling and memory cooling is governed by thermal slack:
- Core Thermal Slack: $\text{Slack}_C = T_P - T_{\text{core, max}}$ ($T_P = 80.0^\circ\text{C}$)
- Memory Thermal Slack: $\text{Slack}_M = T_M - T_{\text{mem, max}}$ ($T_M = 80.0^\circ\text{C}$)

```
                        +----------------------------+
                        |  Peak Temperature Sensors  |
                        | Core: T_core  Mem: T_mem   |
                        +--------------+-------------+
                                       |
                                       v
                        +----------------------------+
                        |  makeCoordinatedDecision   |
                        +--------------+-------------+
                                       |
         +-----------------------------+-----------------------------+
         |                             |                             |
         v                             v                             v
+------------------+         +-------------------+         +-------------------+
| T_core > 77.0 C  |         |  T_mem > 77.0 C   |         |    Both > 77 C    |
| T_mem <= 77.0 C  |         |  T_core <= 77.0 C |         |                   |
+--------+---------+         +---------+---------+         +---------+---------+
         |                             |                             |
         v                             v                             v
    [Action: CORE]              [Action: MEMORY]             Compare Slack:
(Core DVFS / Stall Bal)       (HBM3 Memory DVFS)       Slack_C <= Slack_M -> CORE
                                                       Slack_M < Slack_C  -> MEMORY
```

When Memory DTM is active (`lastAction == MEMORY` or emergency floor $T_{\text{mem}} \ge 80^\circ\text{C}$):
- `DramCoreMem::get_mem_dvfs_level` maps peak memory temperature into DVFS levels:
  - $T_{\text{mem}} < 77.0^\circ\text{C} \implies \text{Level 0}$ (2000 MHz)
  - $77.0^\circ\text{C} \le T_{\text{mem}} < 78.0^\circ\text{C} \implies \text{Level 1}$ (1800 MHz)
  - $78.0^\circ\text{C} \le T_{\text{mem}} < 79.0^\circ\text{C} \implies \text{Level 2}$ (1600 MHz)
  - $T_{\text{mem}} \ge 79.0^\circ\text{C} \implies \text{Level 3}$ (1400 MHz)

---

## 4. Code Implementation Summary

### 4.1 Header Definitions ([`common/scheduler/policies/drampolicy.h`](file:///home/isagi/tools/common/scheduler/policies/drampolicy.h))
```cpp
#define MEM_DVFS_LEVEL_0 0  // Nominal / Normal (2000 MHz, 1.1000 V, 1024.0 GB/s)
#define MEM_DVFS_LEVEL_1 1  // Intermediate Step 1 (1800 MHz, 0.9333 V, 921.6 GB/s)
#define MEM_DVFS_LEVEL_2 2  // Intermediate Step 2 (1600 MHz, 0.7667 V, 819.2 GB/s)
#define MEM_DVFS_LEVEL_3 3  // Intermediate Step 3 (1400 MHz, 0.6000 V, 716.8 GB/s)
```

### 4.2 Policy Implementation ([`common/scheduler/policies/coreMemDTM.cc`](file:///home/isagi/tools/common/scheduler/policies/coreMemDTM.cc))
- Default margins configured as `{3.0f, 2.0f, 1.0f, -1.0f}`.
- `DramCoreMem::get_mem_dvfs_level()` evaluates thresholds $T_M - \text{margin}[i]$ ($77.0^\circ\text{C}, 78.0^\circ\text{C}, 79.0^\circ\text{C}$).
- `DramCoreMem::getNewBankModes()` assigns all banks to the designated DVFS level and emits informational logs.

### 4.3 DRAM Performance Model ([`common/performance_model/dram_perf_model_constant.cc`](file:///home/isagi/tools/common/performance_model/dram_perf_model_constant.cc))
- Configured 4-entry arrays `m_dram_bandwidth_dvfs[4]` and `m_dram_access_cost_dvfs[4]`.
- Initialized with $\{2000, 1800, 1600, 1400\}\text{ MHz}$ and $\{15.00, 16.67, 18.75, 21.43\}\text{ ns}$.
- Bus transfer time scaled as $\text{BW}_0 \times (f / 2000)$ with queue delay and access cost dynamically adjusted per access.

### 4.4 Trace Collection ([`common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.cc`](file:///home/isagi/tools/common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.cc))
- Tracks accesses per bank across all 4 DVFS levels: `read_access_count_per_bank_dvfs[mode][bank]` and `write_access_count_per_bank_dvfs[mode][bank]`.

### 4.5 Thermal & Power Simulator ([`scripts/memTherm_core.py`](file:///home/isagi/tools/scripts/memTherm_core.py))
- Dynamic power scale array:
  ```python
  dyn_scales = [1.0000, 0.6479, 0.3886, 0.2083]
  ```
- Leakage power map:
  ```python
  leak_scales = {0: 1.0000, 1: 0.8485, 2: 0.6970, 3: 0.5455}
  ```

### 4.6 Configuration Files
- [`config/gainestown_2_5D_16core_hbm3.cfg`](file:///home/isagi/tools/config/gainestown_2_5D_16core_hbm3.cfg):
  - `latency = 15.0`
  - `per_controller_bandwidth = 64.0` (16 controllers $\times$ 64.0 = 1024.0 GB/s)
  - `[perf_model/dram/dvfs]` populated with margins `3.0, 2.0, 1.0, -1`, freqs `2000, 1800, 1600, 1400`, voltages `1.1000, 0.9333, 0.7667, 0.6000`, latencies `15.00, 16.67, 18.75, 21.43`.
- [`config/base.cfg`](file:///home/isagi/tools/config/base.cfg):
  - Updated both `[perf_model/dram/dvfs]` and `[scheduler/coreMemDTM]` sections with the HBM3 parameters.

---

## 5. Verification & Validation Results

1. **Simulator Compilation**:
   - Executed `make -j$(nproc)`.
   - `lib/sniper` compiled and linked cleanly with exit status 0.
2. **Validation Suite (`scripts/test_memdvfs_validation.py`)**:
   - `test_slack_arbitration`: Verified core vs memory arbitration across edge and equal-slack cases.
   - `test_hbm3_mem_dvfs_level_selection`: Verified level transitions at $77.0^\circ\text{C}, 78.0^\circ\text{C}, 79.0^\circ\text{C}$.
   - `test_hbm3_latency_and_bandwidth`: Verified latency formula $30000/f$ and bandwidth scaling matching `sc.png`.
   - `test_hbm3_power_scaling`: Verified dynamic power scales $[1.0000, 0.6479, 0.3886, 0.2083]$ and leakage scales $[1.0000, 0.8485, 0.6970, 0.5455]$.
   - Result: **All tests passed successfully.**
