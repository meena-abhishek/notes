# 3-Level Memory DVFS in CoreMemDTM - Executive Summary

This document provides a concise executive summary of the 3-Level Memory DVFS implementation in the `coreMemDTM` policy of the CoMeT simulator, replacing the legacy binary Low Power Mode (LPM).

---

## 1. Documentation & Deliverables

- **Strategy & Analytical Derivations**: [`MEMORY_DVFS_STRATEGY_AND_DESIGN.md`](file:///home/isagi/tools/MEMORY_DVFS_STRATEGY_AND_DESIGN.md)
  - Detailed physical derivations of operating frequencies, voltages, latencies, power scaling laws, simulator internals, and parameter selection rationale.
- **Implementation & Audit Report**: [`MEMORY_DVFS_IMPLEMENTATION_REPORT.md`](file:///home/isagi/tools/MEMORY_DVFS_IMPLEMENTATION_REPORT.md)
  - Full code diffs, file-by-file audit, telemetry metrics, and validation test reports.

---

## 2. Summary of Modifications

| Subsystem | Modified Files | Key Changes |
|---|---|---|
| **Scheduler Policy** | [`common/scheduler/policies/drampolicy.h`](file:///home/isagi/tools/common/scheduler/policies/drampolicy.h)<br>[`common/scheduler/policies/coreMemDTM.h`](file:///home/isagi/tools/common/scheduler/policies/coreMemDTM.h)<br>[`common/scheduler/policies/coreMemDTM.cc`](file:///home/isagi/tools/common/scheduler/policies/coreMemDTM.cc) | • Defined discrete DVFS states (`MEM_DVFS_LEVEL_0` = 0, `MEM_DVFS_LEVEL_1` = 1, `MEM_DVFS_LEVEL_2` = 2).<br>• Re-enabled thermal slack arbitration between core and memory (`coreSlack` vs `memSlack`).<br>• Evaluated memory temperature margins in `DramCoreMem::getNewBankModes()` to scale bank DVFS levels.<br>• Preserved core baseline frequencies when `lastAction == MEMORY`.<br>• Kept legacy LPM code preserved in comments. |
| **Simulator Kernel** | [`common/system/simulator.cc`](file:///home/isagi/tools/common/system/simulator.cc) | Initialized DRAM bank status to `MEM_DVFS_LEVEL_0` (nominal high performance). |
| **Performance Model** | [`common/performance_model/dram_perf_model_constant.h`](file:///home/isagi/tools/common/performance_model/dram_perf_model_constant.h)<br>[`common/performance_model/dram_perf_model_constant.cc`](file:///home/isagi/tools/common/performance_model/dram_perf_model_constant.cc) | • Instantiated discrete latencies (20.0 ns, 26.7 ns, 40.0 ns) and bandwidth components (100%, 75%, 50%).<br>• Updated `getAccessLatency()` to dynamically scale bus transfer time and access latency based on active bank mode. |
| **Telemetry & Stats** | [`common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.h`](file:///home/isagi/tools/common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.h)<br>[`common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.cc`](file:///home/isagi/tools/common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.cc)<br>[`common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_cntlr.cc`](file:///home/isagi/tools/common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_cntlr.cc) | Tracked read and write accesses separately per DVFS level in epoch traces and registered SQLite statistics metrics (`bank_read_access_counter_dvfs_l0..l2` and `bank_write_access_counter_dvfs_l0..l2`). |
| **Power / Thermal Engine** | [`scripts/memTherm_core.py`](file:///home/isagi/tools/scripts/memTherm_core.py) | • Dynamic power scaled using $P_{\text{dyn}} \propto V^2 f$ with discrete factors $[1.000, 0.5742, 0.28125]$.<br>• Leakage scaling multipliers ($V/V_0 = [1.000, 0.875, 0.750]$) written to `bank_mode.trace` for HotSpot. |
| **Configuration** | [`config/base.cfg`](file:///home/isagi/tools/config/base.cfg)<br>[`test/thermal_example/sim.cfg`](file:///home/isagi/tools/test/thermal_example/sim.cfg) | Added `[perf_model/dram/dvfs]` and updated `[scheduler/coreMemDTM]` with margins (`3.0, 1.0, 0.0`), frequencies (`800, 600, 400`), voltages (`1.20, 1.05, 0.90`), and latencies (`20.0, 26.7, 40.0`). |

---

## 3. Discrete Memory DVFS Operating Points

| Level | Frequency ($f_{\text{mem}}$) | Supply Voltage ($V_{DD}$) | Access Latency ($t_{\text{access}}$) | Bandwidth | Dynamic Power Factor | Leakage Factor |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **Level 0 (Nominal)** | 800 MHz (1.000) | 1.20 V (1.000) | 20.0 ns | 7.6 GB/s (100%) | $1.000\times$ | $1.000\times$ |
| **Level 1 (Intermediate)** | 600 MHz (0.750) | 1.05 V (0.875) | 26.7 ns | 5.7 GB/s (75%) | $0.5742\times$ ($-42.6\%$) | $0.875\times$ ($-12.5\%$) |
| **Level 2 (Thermal Floor)** | 400 MHz (0.500) | 0.90 V (0.750) | 40.0 ns | 3.8 GB/s (50%) | $0.28125\times$ ($-71.9\%$) | $0.750\times$ ($-25.0\%$) |

---

## 4. Validation and Verification Summary

1. **Simulator Compilation**:
   - `make -j$(nproc)` built cleanly with exit code 0.
   - Verified that `lib/libcarbon_sim.a` and `lib/sniper` linked without errors.
2. **Algorithmic Validation**:
   - Executed [`scripts/test_memdvfs_validation.py`](file:///home/isagi/tools/scripts/test_memdvfs_validation.py).
   - Validated:
     - Slack arbitration logic ($memSlack < coreSlack \Rightarrow \text{MEMORY}$ action).
     - Margin level threshold selection ($T_{\text{mem}} \ge 77.0^\circ\text{C} \Rightarrow \text{Level 1}$, $T_{\text{mem}} \ge 79.0^\circ\text{C} \Rightarrow \text{Level 2}$).
     - Latency equation $t_{\text{access}}(f) = 10.0\text{ ns} + 8 \times (1000/f_{\text{mem}})\text{ ns}$ (20.0 ns, 26.7 ns, 40.0 ns).
     - Bandwidth scaling (7.6, 5.7, 3.8 GB/s).
     - Power scaling factors for both dynamic and leakage power.
   - Result: All test assertions passed.
3. **Simulation Integration**:
   - Ran `test/thermal_example` simulation verifying runtime stability and generation of `sim.stats.sqlite3` and `sim.info`.
