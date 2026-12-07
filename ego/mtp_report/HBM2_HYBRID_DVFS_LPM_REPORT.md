# Technical Specification: HBM2 6-Tier Hybrid Memory DVFS + Selective-Channel LPM in coreMemDTM

This document provides a comprehensive record of the implementation, mathematical models, physical parameters, and code modifications for the **6-Tier Hybrid Memory DVFS and Selective-Channel Low Power Mode (LPM)** strategy within the Sniper simulator's coordinated thermal management architecture (`coreMemDTM`).

---

## 1. Executive Summary & Policy Objectives

The objective is to combine fine-grained frequency/voltage scaling (**DVFS**) with coarse-grained power gating (**LPM**) on a 16-channel 2.5D HBM2 memory subsystem:
1. **$2^\circ\text{C}$ Shift-Down in DVFS Trigger Thresholds**:
   - Memory throttling engages earlier (at $70.0^\circ\text{C}$ instead of $72.0^\circ\text{C}$) to arrest rapid thermal transients before reaching the critical boundary.
   - Memory warning threshold is updated from $72.0^\circ\text{C} \to \mathbf{70.0^\circ\text{C}}$ (`mem_dtm_threshold = 70.0`).
2. **Channel-Selective Low Power Mode (LPM)**:
   - When memory temperature reaches **$\ge 73.0^\circ\text{C}$**, $1/4$ of memory channels (4 of 16 channels, 32 banks) are placed into LPM ($600.0\text{ ns}$ wake-up latency, $10\%$ dynamic power, $1\%$ leakage power). The remaining 12 channels stay in DVFS Level 3 (1000 MHz @ 0.60 V, $30.0\text{ ns}$).
   - When memory temperature reaches **$\ge 74.0^\circ\text{C}$**, $1/2$ (half) of memory channels (8 of 16 channels, 64 banks) are placed into LPM. The remaining 8 channels stay in DVFS Level 3.
3. **Emergency Safe Limit ($75.0^\circ\text{C}$)**:
   - When peak memory temperature reaches or exceeds the memory safe limit ($T_M = \mathbf{75.0^\circ\text{C}}$), **all 16 channels** (all 128 banks) are forced into LPM.
4. **Core Limits Invariant**:
   - Processor core safe limit remains $T_P = \mathbf{80.0^\circ\text{C}}$, with warning threshold $T_{\text{core,warn}} = \mathbf{77.0^\circ\text{C}}$.
   - Arbitration between core DTM and memory DTM continues to prioritize the domain with smaller thermal slack: $\text{slack}_{\text{mem}} = 75.0 - T_{\text{mem}}$ vs. $\text{slack}_{\text{core}} = 80.0 - T_{\text{core}}$.

---

## 2. 6-Tier Operating Table & Physical Parameters

The 16-channel HBM2 subsystem operates across 6 distinct temperature tiers:

| Tier | Peak Memory Temp ($T_{\text{mem}}$) | Operating State / Throttling Mode | LPM Channels ($600\text{ ns}$) | Active Channels ($30\text{ ns}$) | Effective Memory Bandwidth | Nominal Access Latency | Dynamic Power Scale | Leakage Power Scale |
|:---:|:---:|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| **0** | $T_{\text{mem}} < 70.0^\circ\text{C}$ | **Nominal (Level 0)**: 1600 MHz @ 1.20 V | 0 ch (0 banks) | 16 ch @ 1600 MHz | 409.6 GB/s (25.6 GB/s/ch) | 18.75 ns | $1.0000$ | $1.0000$ |
| **1** | $70.0^\circ\text{C} \le T_{\text{mem}} < 71.0^\circ\text{C}$ | **DVFS Level 1**: 1400 MHz @ 1.00 V | 0 ch (0 banks) | 16 ch @ 1400 MHz | 358.4 GB/s (22.4 GB/s/ch) | 21.43 ns | $0.6076$ | $0.8333$ |
| **2** | $71.0^\circ\text{C} \le T_{\text{mem}} < 72.0^\circ\text{C}$ | **DVFS Level 2**: 1200 MHz @ 0.80 V | 0 ch (0 banks) | 16 ch @ 1200 MHz | 307.2 GB/s (19.2 GB/s/ch) | 25.00 ns | $0.3333$ | $0.6667$ |
| **3** | $72.0^\circ\text{C} \le T_{\text{mem}} < 73.0^\circ\text{C}$ | **DVFS Level 3**: 1000 MHz @ 0.60 V | 0 ch (0 banks) | 16 ch @ 1000 MHz | 256.0 GB/s (16.0 GB/s/ch) | 30.00 ns | $0.1563$ | $0.5000$ |
| **4** | $73.0^\circ\text{C} \le T_{\text{mem}} < 74.0^\circ\text{C}$ | **1/4 LPM + 3/4 DVFS Level 3** | **4 ch** (32 banks) | **12 ch** @ 1000 MHz | 192.0 GB/s active (+ 4 ch LPM) | 30.0 ns (act) / 600.0 ns (LPM) | $0.1422$ avg | $0.3775$ avg |
| **5** | $74.0^\circ\text{C} \le T_{\text{mem}} < 75.0^\circ\text{C}$ | **1/2 LPM + 1/2 DVFS Level 3** | **8 ch** (64 banks) | **8 ch** @ 1000 MHz | 128.0 GB/s active (+ 8 ch LPM) | 30.0 ns (act) / 600.0 ns (LPM) | $0.1281$ avg | $0.2550$ avg |
| **6** | $T_{\text{mem}} \ge 75.0^\circ\text{C}$ | **Emergency All-LPM (Safe Limit)** | **16 ch** (128 banks) | **0 ch** (all in LPM) | 0 GB/s active (all 16 ch in LPM) | 600.0 ns (all banks) | $0.1000$ | $0.0100$ |

---

## 3. Mathematical Models & Calculations

### 3.1 Per-Channel and Total Bandwidth
In HBM2, each channel has a 128-bit data bus operating at double data rate (DDR, 2 data transfers per clock cycle):
$$\text{BW}_{\text{ch}}(f) = 128 \text{ bits} \times 2 \times f = 32 \text{ bytes/cycle} \times f \,(\text{GHz})$$

- **Level 0 (1600 MHz)**: $\text{BW}_{\text{ch}} = 32 \times 1.6 = 25.6\text{ GB/s/ch} \implies \text{Total} = 16 \times 25.6 = 409.6\text{ GB/s}$
- **Level 1 (1400 MHz)**: $\text{BW}_{\text{ch}} = 32 \times 1.4 = 22.4\text{ GB/s/ch} \implies \text{Total} = 16 \times 22.4 = 358.4\text{ GB/s}$
- **Level 2 (1200 MHz)**: $\text{BW}_{\text{ch}} = 32 \times 1.2 = 19.2\text{ GB/s/ch} \implies \text{Total} = 16 \times 19.2 = 307.2\text{ GB/s}$
- **Level 3 (1000 MHz)**: $\text{BW}_{\text{ch}} = 32 \times 1.0 = 16.0\text{ GB/s/ch} \implies \text{Total} = 16 \times 16.0 = 256.0\text{ GB/s}$
- **Tier 4 (1/4 LPM, 12 active channels @ 1000 MHz)**:
  $$\text{BW}_{\text{active}} = 12 \times 16.0\text{ GB/s} = 192.0\text{ GB/s}$$
- **Tier 5 (1/2 LPM, 8 active channels @ 1000 MHz)**:
  $$\text{BW}_{\text{active}} = 8 \times 16.0\text{ GB/s} = 128.0\text{ GB/s}$$
- **Tier 6 (All 16 channels in LPM)**:
  $$\text{BW}_{\text{active}} = 0.0\text{ GB/s}$$

### 3.2 Access Latencies
Nominal timing corresponds to 30 clock cycles:
$$t_{\text{access}} = \frac{30 \text{ cycles}}{f}$$
- Level 0 (1600 MHz): $30 / 1.6 = 18.75\text{ ns}$
- Level 1 (1400 MHz): $30 / 1.4 = 21.4286 \approx 21.43\text{ ns}$
- Level 2 (1200 MHz): $30 / 1.2 = 25.00\text{ ns}$
- Level 3 (1000 MHz): $30 / 1.0 = 30.00\text{ ns}$
- LPM Mode (Bank mode 4): $600.0\text{ ns}$ wake-up and bus resynchronization penalty.

### 3.3 Dynamic and Static Power Scaling
Dynamic power scales with $V^2 f$:
$$S_{\text{dyn}}(V, f) = \left(\frac{V}{V_0}\right)^2 \times \left(\frac{f}{f_0}\right)$$
Static leakage power scales linearly with supply voltage $V$:
$$S_{\text{leak}}(V) = \frac{V}{V_0}$$

For hybrid tiers, the aggregate scaling across the 16 channels is the weighted average:
- **Tier 4 ($4\text{ LPM} + 12\text{ Level 3}$)**:
  $$S_{\text{dyn,Tier 4}} = \frac{4 \times 0.1000 + 12 \times 0.15625}{16} = \frac{0.4000 + 1.8750}{16} = 0.14219 \quad (85.78\% \text{ reduction})$$
  $$S_{\text{leak,Tier 4}} = \frac{4 \times 0.0100 + 12 \times 0.5000}{16} = \frac{0.0400 + 6.0000}{16} = 0.37750 \quad (62.25\% \text{ reduction})$$
- **Tier 5 ($8\text{ LPM} + 8\text{ Level 3}$)**:
  $$S_{\text{dyn,Tier 5}} = \frac{8 \times 0.1000 + 8 \times 0.15625}{16} = \frac{0.8000 + 1.2500}{16} = 0.128125 \quad (87.19\% \text{ reduction})$$
  $$S_{\text{leak,Tier 5}} = \frac{8 \times 0.0100 + 8 \times 0.5000}{16} = \frac{0.0800 + 4.0000}{16} = 0.25500 \quad (74.50\% \text{ reduction})$$
- **Tier 6 ($16\text{ LPM}$)**:
  $$S_{\text{dyn,Tier 6}} = 0.1000 \quad (90.0\% \text{ reduction}), \quad S_{\text{leak,Tier 6}} = 0.0100 \quad (99.0\% \text{ reduction})$$

---

## 4. Channel Mapping & Round-Robin Rotation

In the 2.5D HBM2 physical organization:
$$\text{Total Banks} = 128, \quad \text{Total Channels} = 16 \implies \frac{128}{16} = 8 \text{ banks per channel}$$
Every bank $b \in [0, 127]$ maps to channel index:
$$c = \left\lfloor \frac{b}{8} \right\rfloor$$
Channel $c$ spans banks:
$$\text{Banks}(c) = [c \times 8, \, c \times 8 + 7]$$

### Round-Robin Throttling
To prevent thermal wear clustering and prevent starving specific cores/threads accessing fixed channels, channels placed in LPM are rotated across epochs:
```cpp
int channels_to_lpm = num_channels / 4; // 4 channels in Tier 4, 8 in Tier 5
int last_channel_idx = m_dtmManager->getLastLpmChannel();
std::vector<bool> channel_in_lpm(num_channels, false);

for (int i = 1; i <= channels_to_lpm; ++i) {
    int ch = (last_channel_idx + i) % num_channels;
    channel_in_lpm[ch] = true;
}
m_dtmManager->setLastLpmChannel((last_channel_idx + channels_to_lpm) % num_channels);

for (int b = 0; b < m_numberOfBanks; ++b) {
    int ch = b / banks_per_channel;
    new_bank_modes[b] = channel_in_lpm[ch] ? MEM_MODE_LPM : MEM_DVFS_LEVEL_3;
}
```

---

## 5. File Inventory & Specific Code Changes

### 5.1 Source Code Implementation
- **[`common/scheduler/policies/coreMemDTM.cc`](file:///home/isagi/tools/common/scheduler/policies/coreMemDTM.cc)**:
  - Updated default `m_mem_dvfs_temp_margins` to `{5.0f, 4.0f, 3.0f, 2.0f, 1.0f, 0.0f, -1.0f}`.
  - Implemented the 6-tier hierarchy in `DramCoreMem::getNewBankModes()`:
    - Tier 1 ($70^\circ\text{C}$): all banks to Level 1.
    - Tier 2 ($71^\circ\text{C}$): all banks to Level 2.
    - Tier 3 ($72^\circ\text{C}$): all banks to Level 3.
    - Tier 4 ($73^\circ\text{C}$): 4 channels in LPM (mode 4), 12 in Level 3 with round-robin rotation.
    - Tier 5 ($74^\circ\text{C}$): 8 channels in LPM (mode 4), 8 in Level 3 with round-robin rotation.
    - Tier 6 ($75^\circ\text{C}$): all 16 channels (128 banks) in LPM (mode 4).
  - Updated `get_mem_dvfs_level()` to reflect the shifted thresholds ($70^\circ\text{C}, 71^\circ\text{C}, 72^\circ\text{C}, 73^\circ\text{C}, 75^\circ\text{C}$).

### 5.2 Configuration Files
- **[`config/gainestown_2_5D_16core_hbm2.cfg`](file:///home/isagi/tools/config/gainestown_2_5D_16core_hbm2.cfg)**:
  - Set `mem_dtm_threshold = 70.0`.
  - Configured `mem_dvfs_temp_margins = 5.0, 4.0, 3.0, 2.0, 1.0, 0.0, -1`.
  - Configured matching arrays for frequencies, voltages, and latencies.
- **[`config/gainestown_2_5D_16core_hbm3.cfg`](file:///home/isagi/tools/config/gainestown_2_5D_16core_hbm3.cfg)**:
  - Synchronized with `mem_dtm_threshold = 70.0` and 6-tier margins.
- **[`config/base.cfg`](file:///home/isagi/tools/config/base.cfg)**:
  - Updated `[perf_model/dram/dvfs]` and `[scheduler/coreMemDTM]` sections with `mem_dtm_threshold = 70.0` and 6-tier margins.

### 5.3 Runner Scripts
- **[`run_adaptive_copy.sh`](file:///home/isagi/tools/run_adaptive_copy.sh)** & **[`run_adaptive.sh`](file:///home/isagi/tools/run_adaptive.sh)** & **[`final_run.sh`](file:///home/isagi/tools/final_run.sh)**:
  - Updated flag: `-g "--scheduler/coreMemDTM/mem_dtm_threshold=70.0"`.

### 5.4 Test & Validation Suite
- **[`scripts/test_memdvfs_validation.py`](file:///home/isagi/tools/scripts/test_memdvfs_validation.py)**:
  - Updated `test_slack_arbitration()` with $T_{\text{mem,thresh}} = 70.0^\circ\text{C}$.
  - Added multi-channel validation in `test_hbm2_mem_dvfs_level_selection()` testing LPM channel counts across Tiers 0..6.

---

## 6. Build & Verification Status

1. **Compilation**:
   `make -j$(nproc)` built cleanly with zero errors, linking [`lib/sniper`](file:///home/isagi/tools/lib/sniper).
2. **Automated Unit & Physics Test**:
   `python3 scripts/test_memdvfs_validation.py` executed with all tests passing:
   - Coordinated slack arbitration ($T_P=80^\circ\text{C}, T_M=75^\circ\text{C}, T_{\text{mem,warn}}=70^\circ\text{C}$).
   - 6-Tier multi-channel LPM distribution.
   - Frequency, latency, and bandwidth scaling.
   - Dynamic and leakage power scaling factors.
   - Dynamic access energy scaling.
3. **Simulator Execution Sanity**:
   Successfully executed full Sniper test run (`./run-sniper ... -- /bin/true`) in 3.68 seconds:
   - Initialized CFS-Lite-Runtime with 16 cores.
   - Instantiated `DramCoreMem` and `DtmStateManager` managing all 128 banks across 16 HBM2 channels.
