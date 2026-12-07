# CoreMemDTM Implementation: Diff Breakdown & Code Analysis
> **Upstream Reference**: [`marg-tools/CoMeT:main`](https://github.com/marg-tools/CoMeT)
> **Local Repository**: `/home/reze/tools/CoMeT`
> **Unified Patch File**: [`corememdtm_implementation.diff`](file:///home/reze/tools/CoMeT/corememdtm_implementation.diff)

## Executive Summary
This document presents the complete code changes required to implement the **CoreMemDTM** policy in CoMeT, comparing this repository against the official online baseline (`marg-tools/CoMeT`).

CoreMemDTM is a coordinated thermal management technique designed for 2.5D/3D multi-core architectures with integrated high-bandwidth memory (HBM). It coordinates:
1. **Coarse-Grained DVFS**: Throttling core frequencies dynamically across multi-epoch intervals ($K$-epoch window) based on thermal margins.
2. **Fine-Grained Stall Balancing**: Stalling individual cores ($S$ cores) using thermal slack (theta_C) with an localized hotspot test (alpha, beta).
3. **Memory Channel Low-Power Mode (LPM)**: Putting memory channels ($L$ channels) into low-power states using a Round-Robin channel selection scheme to manage peak HBM temperature (theta_M).
4. **CFS-Lite Runtime Dynamic Scheduler**: A completely fair dynamic scheduler that invokes periodic thermal evaluation and coordinates thread migrations.

### Summary Table of Changed Files

| File | Added Lines | Deleted Lines | Role / Description |
| :--- | :--- | :--- | :--- |
| [`dram_cntlr.cc`](file:///home/reze/tools/CoMeT/common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_cntlr.cc) | `+9` | `-0` | Registers per-channel read/write access counters for stats reporting. |
| [`dram_trace_collect.h`](file:///home/reze/tools/CoMeT/common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.h) | `+2` | `-11` | Defines MAX_NUM_OF_CHANNELS and prototypes get_address_channel(). |
| [`dram_trace_collect.cc`](file:///home/reze/tools/CoMeT/common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.cc) | `+195` | `-67` | Implements channel identification and per-channel access accounting. |
| [`dram_perf_model_constant.cc`](file:///home/reze/tools/CoMeT/common/performance_model/dram_perf_model_constant.cc) | `+5` | `-11` | Updates DRAM access latency calculation to reflect normal vs. low-power mode. |
| [`barrier_sync_server.h`](file:///home/reze/tools/CoMeT/common/system/barrier_sync_server.h) | `+79` | `-14` | Declares barrier trace file streams, per-core metric tracking, and notifyCFSStarted() hook. |
| [`barrier_sync_server.cc`](file:///home/reze/tools/CoMeT/common/system/barrier_sync_server.cc) | `+183` | `-2` | Initializes barrier trace files and logs periodic instruction / thread metrics. |
| [`scheduler.cc`](file:///home/reze/tools/CoMeT/common/scheduler/scheduler.cc) | `+6` | `-0` | Adds factory instantiation branches for 'cfs_lite' and 'cfs_lite_runtime'. |
| [`performance_counters.cc`](file:///home/reze/tools/CoMeT/common/scheduler/performance_counters.cc) | `+4` | `-0` | Adds std::isfinite guards to prevent division-by-zero or NaN in core utilization calculations. |
| [`dtmpolicy.h`](file:///home/reze/tools/CoMeT/common/scheduler/policies/dtmpolicy.h) | `+82` | `-0` | Defines enum class DtmAction (NONE, DVFS, YIELD, MIGRATE, DRAM_MODE), struct DtmDecision, and pure-virtual class DtmPolicy. |
| [`coreMemDTM.h`](file:///home/reze/tools/CoMeT/common/scheduler/policies/coreMemDTM.h) | `+181` | `-0` | Header declarations for DVFSCoreMem, DramCoreMem, and singleton DtmStateManager. |
| [`coreMemDTM.cc`](file:///home/reze/tools/CoMeT/common/scheduler/policies/coreMemDTM.cc) | `+525` | `-0` | Full algorithm: hotspot detection, core frequency adjustments, core stalling with alpha/beta localized checks, round-robin LPM channel transitions, and state logging. |
| [`scheduler_cfs_lite_runtime.h`](file:///home/reze/tools/CoMeT/common/scheduler/scheduler_cfs_lite_runtime.h) | `+187` | `-0` | Class declaration of SchedulerCFSLiteRuntime with thread affinity, scheduling queues, and thermal tracing. |
| [`scheduler_cfs_lite_runtime.cc`](file:///home/reze/tools/CoMeT/common/scheduler/scheduler_cfs_lite_runtime.cc) | `+1782` | `-0` | Implementation of dynamic CFS scheduling, parsing CoreMemDTM configuration knobs, and executing DTM decisions. |
| [`base.cfg`](file:///home/reze/tools/CoMeT/config/base.cfg) | `+180` | `-26` | Base configuration setting default quantum, core frequency step sizes, scheduler mode, and the full [scheduler/coreMemDTM] section. |
| [`cfs_lite_runtime.cfg`](file:///home/reze/tools/CoMeT/config/cfs_lite_runtime.cfg) | `+43` | `-0` | Standalone runtime configuration for running with SchedulerCFSLiteRuntime and thermal management enabled. |
| **Total (15 Files)** | **`+3463`** | **`-131`** | **Full CoreMemDTM implementation** |

---

## 1. Memory Subsystem & Channel Tracking

Tracks per-channel DRAM read/write accesses, extracts memory channel IDs from physical addresses, and incorporates DRAM low-power mode latencies into the performance model.

### [`common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_cntlr.cc`](file:///home/reze/tools/CoMeT/common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_cntlr.cc)

**Changes**: `+9` / `-0` lines  
**Purpose**: Registers per-channel read/write access counters for stats reporting.

```diff
diff --git a/common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_cntlr.cc b/common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_cntlr.cc
index 5a70719a..6efeb64f 100644
--- a/common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_cntlr.cc
+++ b/common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_cntlr.cc
@@ -21,8 +21,11 @@ extern UInt64 read_access_count_export[MAX_NUM_OF_BANKS];
 extern UInt64 read_access_count_export_lowpower[MAX_NUM_OF_BANKS];
 extern UInt64 write_access_count_export[MAX_NUM_OF_BANKS];
 extern UInt64 write_access_count_export_lowpower[MAX_NUM_OF_BANKS];
+extern UInt64 read_access_count_export_per_channel[MAX_NUM_OF_CHANNELS];
+extern UInt64 write_access_count_export_per_channel[MAX_NUM_OF_CHANNELS];
 extern UInt64 bank_mode_export[MAX_NUM_OF_BANKS]; // Keep track of memory bank power status.
 extern UInt64 NUM_OF_BANKS;
+extern UInt64 NUM_OF_CHANNELS;
 
 UInt32 stats_initialized=0;
 
@@ -62,6 +65,12 @@ DramCntlr::DramCntlr(MemoryManagerBase* memory_manager,
 
          registerStatsMetric("dram", i, "bank_mode", &Sim()->m_bank_modes[i]);
       }
+
+      for (UInt64 i = 0; i < NUM_OF_CHANNELS; i++) {
+         registerStatsMetric("dram", i, "channel_read_access_counter", &read_access_count_export_per_channel[i]);
+         registerStatsMetric("dram", i, "channel_write_access_counter", &write_access_count_export_per_channel[i]);
+      }
+
       stats_initialized = 1;
    }
 }
```

### [`common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.h`](file:///home/reze/tools/CoMeT/common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.h)

**Changes**: `+2` / `-11` lines  
**Purpose**: Defines MAX_NUM_OF_CHANNELS and prototypes get_address_channel().

```diff
diff --git a/common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.h b/common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.h
index 1c73e62d..d7550956 100644
--- a/common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.h
+++ b/common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.h
@@ -22,6 +22,7 @@
 
 using namespace std;
 #define MAX_NUM_OF_BANKS (128)
+#define MAX_NUM_OF_CHANNELS (128)
 
 struct read_trace_data
 {
@@ -39,18 +40,8 @@ struct write_trace_data
       UInt32 bank_write_access_count_lowpower[MAX_NUM_OF_BANKS];
 };
 
-struct dram_xyz_t
-{
-   UInt32 x_channel;
-   UInt32 y_layer;
-   UInt32 z_bank;
-};
-
 void read_memory_config(core_id_t requester);
 void dram_read_trace(IntPtr address, core_id_t requester, SubsecondTime now, UInt64 m_reads);
 void dram_write_trace(IntPtr address, core_id_t requester, SubsecondTime now, UInt64 m_writes);
 UInt32 get_address_bank(IntPtr address, core_id_t requester);
-dram_xyz_t get_address_xyz(IntPtr address, core_id_t requester, UInt32 model_bank);
-bool check_address_xyz(IntPtr address, UInt32 model_bank, const dram_xyz_t &xyz);
-double computeXYZLatencyFactor(const dram_xyz_t &xyz);
-
+UInt32 get_address_channel(IntPtr address, core_id_t requester);
\ No newline at end of file
```

### [`common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.cc`](file:///home/reze/tools/CoMeT/common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.cc)

**Changes**: `+195` / `-67` lines  
**Purpose**: Implements channel identification and per-channel access accounting.

```diff
diff --git a/common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.cc b/common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.cc
index ae1e6214..bef61213 100644
--- a/common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.cc
+++ b/common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.cc
@@ -32,11 +32,26 @@ UInt64 BANK_MASK;
 UInt64 NUM_OF_CHANNELS;
 String TYPE_OF_STACK;
 
+bool HBM_SID_CHANNEL_MAPPING;
+UInt64 NUM_OF_SIDS;
+UInt64 CHANNELS_PER_SID;
+UInt64 SID_BITS;
+UInt64 SID_OFFSET_IN_PA;
+UInt64 SID_MASK;
+UInt64 CHANNEL_BITS;
+UInt64 CHANNEL_OFFSET_IN_PA;
+UInt64 CHANNEL_MASK;
+UInt64 BANKS_PER_CHANNEL_COUNT;
+UInt64 BANKS_PER_CHANNEL_MASK;
+bool HBM_SID_MAPPING_LOGGED;
+
 unsigned long num_of_dram_reads;
 unsigned long num_of_dram_writes;
 
 UInt64 read_access_count_per_bank[MAX_NUM_OF_BANKS];
 UInt64 read_access_count_export[MAX_NUM_OF_BANKS];
+UInt64 read_access_count_per_channel[MAX_NUM_OF_CHANNELS];
+UInt64 read_access_count_export_per_channel[MAX_NUM_OF_CHANNELS];
 
 UInt64 read_access_count_per_bank_lowpower[MAX_NUM_OF_BANKS];
 UInt64 read_access_count_export_lowpower[MAX_NUM_OF_BANKS];
@@ -45,10 +60,13 @@ UInt64 bank_mode_export[MAX_NUM_OF_BANKS]; // For tracking memory bank power mod
 UInt32 read_access_count;
 UInt64 read_interval_start_time;
 UInt32 read_bank_accessed;
+UInt32 read_channel_accessed;
 UInt32 read_last_printed_timestamp;
 
 UInt64 write_access_count_per_bank[MAX_NUM_OF_BANKS];
 UInt64 write_access_count_export[MAX_NUM_OF_BANKS];
+UInt64 write_access_count_per_channel[MAX_NUM_OF_CHANNELS];
+UInt64 write_access_count_export_per_channel[MAX_NUM_OF_CHANNELS];
 
 UInt64 write_access_count_per_bank_lowpower[MAX_NUM_OF_BANKS];
 UInt64 write_access_count_export_lowpower[MAX_NUM_OF_BANKS];
@@ -56,6 +74,7 @@ UInt64 write_access_count_export_lowpower[MAX_NUM_OF_BANKS];
 UInt32 write_access_count;
 UInt64 write_interval_start_time;
 UInt32 write_bank_accessed;
+UInt32 write_channel_accessed;
 UInt32 write_last_printed_timestamp;
 
 UInt32 total_access_count;
@@ -77,6 +96,47 @@ UInt64 write_adv_count;
 
 UInt32 MCP_FLAG;
 
+static UInt64 int_log2(UInt64 value)
+{
+    UInt64 bits = 0;
+    while ((1ULL << bits) < value)
+        ++bits;
+    return bits;
+}
+
+static bool is_power_of_two(UInt64 value)
+{
+    return value && ((value & (value - 1)) == 0);
+}
+
+static UInt32 get_address_bank_hbm_sid(IntPtr address)
+{
+    UInt64 sid = (address >> SID_OFFSET_IN_PA) & SID_MASK;
+    UInt64 channel_in_sid = (address >> CHANNEL_OFFSET_IN_PA) & CHANNEL_MASK;
+    UInt64 bank_in_channel = (address >> BANK_OFFSET_IN_PA) & BANKS_PER_CHANNEL_MASK;
+
+    UInt64 bank = sid * (CHANNELS_PER_SID * BANKS_PER_CHANNEL_COUNT)
+                + channel_in_sid * BANKS_PER_CHANNEL_COUNT
+                + bank_in_channel;
+
+    if (bank >= NUM_OF_BANKS)
+        bank %= NUM_OF_BANKS;
+
+    return (UInt32) bank;
+}
+
+static UInt32 get_address_channel_hbm_sid(IntPtr address)
+{
+    UInt64 sid = (address >> SID_OFFSET_IN_PA) & SID_MASK;
+    UInt64 channel_in_sid = (address >> CHANNEL_OFFSET_IN_PA) & CHANNEL_MASK;
+
+    UInt64 channel = sid * CHANNELS_PER_SID + channel_in_sid;
+    if (channel >= NUM_OF_CHANNELS)
+        channel %= NUM_OF_CHANNELS;
+
+    return (UInt32) channel;
+}
+
 
 //#define CALL_TRACE 0
 
@@ -85,6 +145,14 @@ void read_memory_config(core_id_t requester)
     TYPE_OF_STACK = Sim()->getCfg()->getStringArray("memory/type_of_stack", requester);
     NUM_OF_CHANNELS = Sim()->getCfg()->getInt("memory/num_channels");
     NUM_OF_BANKS = Sim()->getCfg()->getInt("memory/num_banks");
+    LOG_ASSERT_ERROR(NUM_OF_CHANNELS > 0, "memory/num_channels must be > 0");
+    LOG_ASSERT_ERROR(NUM_OF_BANKS > 0, "memory/num_banks must be > 0");
+    LOG_ASSERT_ERROR(NUM_OF_BANKS <= MAX_NUM_OF_BANKS,
+        "memory/num_banks(%llu) exceeds MAX_NUM_OF_BANKS(%u)", NUM_OF_BANKS, MAX_NUM_OF_BANKS);
+    LOG_ASSERT_ERROR(NUM_OF_CHANNELS <= MAX_NUM_OF_CHANNELS,
+        "memory/num_channels(%llu) exceeds MAX_NUM_OF_CHANNELS(%u)", NUM_OF_CHANNELS, MAX_NUM_OF_CHANNELS);
+    LOG_ASSERT_ERROR(NUM_OF_BANKS % NUM_OF_CHANNELS == 0,
+        "memory/num_banks(%llu) must be divisible by memory/num_channels(%llu)", NUM_OF_BANKS, NUM_OF_CHANNELS);
     //BANK_ADDRESS_BITS = Sim()->getCfg()->getInt("memory/num_bank_address_bits");
     BANK_ADDRESS_BITS = log2(NUM_OF_BANKS);
     BANK_OFFSET_IN_PA = Sim()->getCfg()->getInt("memory/bank_offset_in_pa");
@@ -96,7 +164,62 @@ void read_memory_config(core_id_t requester)
 
     //BANKS_PER_CHANNEL = Sim()->getCfg()->getInt("memory/banks_per_channel");
     BANKS_PER_CHANNEL = (NUM_OF_BANKS/NUM_OF_CHANNELS) - 1;
+    BANKS_PER_CHANNEL_COUNT = NUM_OF_BANKS / NUM_OF_CHANNELS;
+    BANKS_PER_CHANNEL_MASK = BANKS_PER_CHANNEL_COUNT - 1;
     BANK_MASK = (((1<<(BANK_ADDRESS_BITS))-1) << BANK_OFFSET_IN_PA);
+
+    HBM_SID_CHANNEL_MAPPING = Sim()->getCfg()->getBoolDefault("memory/hbm_sid_channel_mapping", false);
+    if (HBM_SID_CHANNEL_MAPPING)
+    {
+        NUM_OF_SIDS = Sim()->getCfg()->hasKey("memory/num_sids")
+                    ? Sim()->getCfg()->getInt("memory/num_sids") : 1;
+        CHANNELS_PER_SID = Sim()->getCfg()->hasKey("memory/channels_per_sid")
+                         ? Sim()->getCfg()->getInt("memory/channels_per_sid") : NUM_OF_CHANNELS;
+        SID_BITS = Sim()->getCfg()->hasKey("memory/sid_bits")
+                 ? Sim()->getCfg()->getInt("memory/sid_bits") : int_log2(NUM_OF_SIDS);
+
+        BANKS_PER_CHANNEL_COUNT = NUM_OF_BANKS / NUM_OF_CHANNELS;
+        BANKS_PER_CHANNEL_MASK = BANKS_PER_CHANNEL_COUNT - 1;
+        CHANNEL_BITS = int_log2(CHANNELS_PER_SID);
+        CHANNEL_OFFSET_IN_PA = BANK_OFFSET_IN_PA + int_log2(BANKS_PER_CHANNEL_COUNT);
+
+        SID_OFFSET_IN_PA = Sim()->getCfg()->hasKey("memory/sid_offset_in_pa")
+                         ? Sim()->getCfg()->getInt("memory/sid_offset_in_pa")
+                         : (CHANNEL_OFFSET_IN_PA + CHANNEL_BITS);
+
+        SID_MASK = (1ULL << SID_BITS) - 1;
+        CHANNEL_MASK = (1ULL << CHANNEL_BITS) - 1;
+
+        LOG_ASSERT_ERROR(NUM_OF_BANKS % NUM_OF_CHANNELS == 0,
+            "HBM SID mapping invalid: num_banks(%llu) must be divisible by num_channels(%llu)",
+            NUM_OF_BANKS, NUM_OF_CHANNELS);
+        LOG_ASSERT_ERROR(NUM_OF_SIDS * CHANNELS_PER_SID == NUM_OF_CHANNELS,
+            "HBM SID mapping invalid: num_sids(%llu) * channels_per_sid(%llu) must equal num_channels(%llu)",
+            NUM_OF_SIDS, CHANNELS_PER_SID, NUM_OF_CHANNELS);
+        LOG_ASSERT_ERROR(is_power_of_two(NUM_OF_SIDS),
+            "HBM SID mapping invalid: num_sids(%llu) must be power-of-two for bit slicing", NUM_OF_SIDS);
+        LOG_ASSERT_ERROR(is_power_of_two(CHANNELS_PER_SID),
+            "HBM SID mapping invalid: channels_per_sid(%llu) must be power-of-two for bit slicing", CHANNELS_PER_SID);
+        LOG_ASSERT_ERROR(is_power_of_two(BANKS_PER_CHANNEL_COUNT),
+            "HBM SID mapping invalid: banks_per_channel(%llu) must be power-of-two for bit slicing", BANKS_PER_CHANNEL_COUNT);
+        LOG_ASSERT_ERROR((1ULL << SID_BITS) >= NUM_OF_SIDS,
+            "HBM SID mapping invalid: sid_bits(%llu) insufficient for num_sids(%llu)", SID_BITS, NUM_OF_SIDS);
+        LOG_ASSERT_ERROR(SID_OFFSET_IN_PA >= CHANNEL_OFFSET_IN_PA + CHANNEL_BITS,
+            "HBM SID mapping invalid: sid_offset_in_pa(%llu) overlaps channel bits ending at %llu",
+            SID_OFFSET_IN_PA, CHANNEL_OFFSET_IN_PA + CHANNEL_BITS - 1);
+
+        if (!HBM_SID_MAPPING_LOGGED)
+        {
+            printf("[HBM3-MAP] SID-aware mapping enabled: num_sids=%llu channels_per_sid=%llu banks_per_channel=%llu bank_offset=%llu channel_offset=%llu sid_offset=%llu\n",
+                (unsigned long long) NUM_OF_SIDS,
+                (unsigned long long) CHANNELS_PER_SID,
+                (unsigned long long) BANKS_PER_CHANNEL_COUNT,
+                (unsigned long long) BANK_OFFSET_IN_PA,
+                (unsigned long long) CHANNEL_OFFSET_IN_PA,
+                (unsigned long long) SID_OFFSET_IN_PA);
+            HBM_SID_MAPPING_LOGGED = true;
+        }
+    }
 }
 void 
 dram_read_trace(IntPtr address, core_id_t requester, SubsecondTime now, UInt64 m_reads)
@@ -125,9 +248,16 @@ dram_read_trace(IntPtr address, core_id_t requester, SubsecondTime now, UInt64 m
                 read_access_count_per_bank[i]=0;
                 read_access_count_per_bank_lowpower[i]=0;
             }
+            for(i = 0; i < NUM_OF_CHANNELS; i = i + 1){
+                read_access_count_per_channel[i]=0;
+            }
         }
 
         ++total_access_count;
+
+        if (HBM_SID_CHANNEL_MAPPING)
+            read_bank_accessed = get_address_bank_hbm_sid(address);
+        else {
         
         //read_bank_accessed = (((address & BANK_MASK) >> BANK_OFFSET_IN_PA) & BANKS_PER_CHANNEL) * BANKS_PER_LAYER + (requester/memory_controllers_interleaving);
         
@@ -163,6 +293,21 @@ dram_read_trace(IntPtr address, core_id_t requester, SubsecondTime now, UInt64 m
             }
             
         }
+        }
+
+        if (HBM_SID_CHANNEL_MAPPING)
+            read_channel_accessed = get_address_channel_hbm_sid(address);
+        else {
+            if (ENABLE_CHANNEL_PARTITIONING && memory_controllers_interleaving > 0)
+                read_channel_accessed = requester / memory_controllers_interleaving;
+            else if (BANKS_PER_CHANNEL_COUNT > 0)
+                read_channel_accessed = read_bank_accessed / BANKS_PER_CHANNEL_COUNT;
+            else
+                read_channel_accessed = read_bank_accessed % NUM_OF_CHANNELS;
+
+            if (read_channel_accessed >= NUM_OF_CHANNELS)
+                read_channel_accessed %= NUM_OF_CHANNELS;
+        }
         
 
         //printf("\nRead banked accessed %d\n", read_bank_accessed) ;
@@ -198,6 +343,12 @@ dram_read_trace(IntPtr address, core_id_t requester, SubsecondTime now, UInt64 m
                 read_access_count_per_bank[i]=0;
                 read_access_count_per_bank_lowpower[i]=0;
               }
+
+                        for(UInt32 i = 0; i < NUM_OF_CHANNELS; i = i + 1 ) {
+                                read_access_count_export_per_channel[i] = read_access_count_per_channel[i];
+                                read_access_count_per_channel[i] = 0;
+                        }
+
             ++read_adv_count;
             read_access_count=0;
             read_last_printed_timestamp = read_interval_start_time;
@@ -211,6 +362,7 @@ dram_read_trace(IntPtr address, core_id_t requester, SubsecondTime now, UInt64 m
             {
                 ++read_access_count_per_bank_lowpower[read_bank_accessed];
             }
+            ++read_access_count_per_channel[read_channel_accessed];
             ++read_access_count;
         }
     }
@@ -247,9 +399,16 @@ dram_write_trace(IntPtr address, core_id_t requester, SubsecondTime now, UInt64
                 write_access_count_per_bank[i]=0;
                 write_access_count_per_bank_lowpower[i]=0;
             }
+            for(i = 0; i < NUM_OF_CHANNELS; i = i + 1){
+                write_access_count_per_channel[i]=0;
+            }
         }
 
         ++total_access_count;
+
+        if (HBM_SID_CHANNEL_MAPPING)
+            write_bank_accessed = get_address_bank_hbm_sid(address);
+        else {
         
         //write_bank_accessed = (((address & BANK_MASK) >> BANK_OFFSET_IN_PA) & BANKS_PER_CHANNEL) * BANKS_PER_LAYER + (requester/memory_controllers_interleaving);
 
@@ -285,6 +444,21 @@ dram_write_trace(IntPtr address, core_id_t requester, SubsecondTime now, UInt64
             }
             
         }
+        }
+
+        if (HBM_SID_CHANNEL_MAPPING)
+            write_channel_accessed = get_address_channel_hbm_sid(address);
+        else {
+            if (ENABLE_CHANNEL_PARTITIONING && memory_controllers_interleaving > 0)
+                write_channel_accessed = requester / memory_controllers_interleaving;
+            else if (BANKS_PER_CHANNEL_COUNT > 0)
+                write_channel_accessed = write_bank_accessed / BANKS_PER_CHANNEL_COUNT;
+            else
+                write_channel_accessed = write_bank_accessed % NUM_OF_CHANNELS;
+
+            if (write_channel_accessed >= NUM_OF_CHANNELS)
+                write_channel_accessed %= NUM_OF_CHANNELS;
+        }
         
         //printf("\nWrite banked accessed %d\n", write_bank_accessed) ;
         UInt64 current_time = now.getUS();
@@ -319,12 +493,18 @@ dram_write_trace(IntPtr address, core_id_t requester, SubsecondTime now, UInt64
                 write_access_count_export_lowpower[i] = write_access_count_per_bank_lowpower[i];
                 write_access_count_per_bank_lowpower[i]=0;
               }
+
+            for(UInt32 i = 0; i < NUM_OF_CHANNELS; i = i + 1 ) {
+                write_access_count_export_per_channel[i] = write_access_count_per_channel[i];
+                write_access_count_per_channel[i] = 0;
+            }
+
             ++write_adv_count;
             write_access_count=0;
             write_last_printed_timestamp = write_interval_start_time;
         }
         else {
-            if (Sim()->m_bank_modes[read_bank_accessed] == NORMAL_POWER)
+            if (Sim()->m_bank_modes[write_bank_accessed] == NORMAL_POWER)
             {
                 ++write_access_count_per_bank[write_bank_accessed];
             }
@@ -332,6 +512,7 @@ dram_write_trace(IntPtr address, core_id_t requester, SubsecondTime now, UInt64
             {
                 ++write_access_count_per_bank_lowpower[write_bank_accessed];
             }
+            ++write_access_count_per_channel[write_channel_accessed];
             ++write_access_count;
         }
     }
@@ -346,6 +527,9 @@ get_address_bank(IntPtr address, core_id_t requester)
 
     UInt32 bank = -1;
 
+    if (HBM_SID_CHANNEL_MAPPING)
+        return get_address_bank_hbm_sid(address);
+
     if(TYPE_OF_STACK ==  "3Dmem" || TYPE_OF_STACK == "2.5D") {
         if(ENABLE_CHANNEL_PARTITIONING) {
             bank = (((address & BANK_MASK) >> BANK_OFFSET_IN_PA) & BANKS_PER_CHANNEL) * BANKS_PER_LAYER + (requester/memory_controllers_interleaving);
@@ -381,74 +565,18 @@ get_address_bank(IntPtr address, core_id_t requester)
     }
 }
 
-dram_xyz_t get_address_xyz(IntPtr address, core_id_t requester, UInt32 model_bank)
+UInt32
+get_address_channel(IntPtr address, core_id_t requester)
 {
-    dram_xyz_t xyz;
-
-    UInt32 memory_controllers_interleaving = Sim()->getCfg()->getInt("perf_model/dram/controllers_interleaving");
-
-    UInt32 banks_per_channel = NUM_OF_BANKS / NUM_OF_CHANNELS;
-    UInt32 bank_mask = banks_per_channel - 1;
+    if (HBM_SID_CHANNEL_MAPPING)
+        return get_address_channel_hbm_sid(address);
 
-    UInt32 raw_bank = (address & BANK_MASK) >> BANK_OFFSET_IN_PA;
+    UInt32 bank = get_address_bank(address, requester);
+    if (NUM_OF_CHANNELS == 0)
+        return 0;
 
-    xyz.z_bank = raw_bank & bank_mask;
-    xyz.y_layer = raw_bank / banks_per_channel;
+    if (BANKS_PER_CHANNEL_COUNT > 0)
+        return (bank / BANKS_PER_CHANNEL_COUNT) % NUM_OF_CHANNELS;
 
-    if (ENABLE_CHANNEL_PARTITIONING)
-        xyz.x_channel = requester / memory_controllers_interleaving;
-    else
-        xyz.x_channel = MCP_FLAG % (NUM_OF_CHANNELS * 1);
-
-    check_address_xyz(address, model_bank, xyz);
-
-    return xyz;
+    return bank % NUM_OF_CHANNELS;
 }
-
-bool check_address_xyz(IntPtr address, UInt32 model_bank, const dram_xyz_t &xyz)
-{
-    UInt32 banks_per_channel = NUM_OF_BANKS / NUM_OF_CHANNELS;
-    UInt32 raw_bank = (address & BANK_MASK) >> BANK_OFFSET_IN_PA;
-    UInt32 raw_reconstructed = xyz.y_layer * banks_per_channel + xyz.z_bank;
-    UInt32 model_reconstructed = xyz.z_bank * BANKS_PER_LAYER + xyz.x_channel;
-
-    bool ok = true;
-    if ((xyz.x_channel >= NUM_OF_CHANNELS) ||
-        (xyz.z_bank >= banks_per_channel) ||
-        (raw_reconstructed != raw_bank) ||
-        (model_reconstructed != model_bank))
-        ok = false;
-    return ok;
-}
-
-double computeXYZLatencyFactor(const dram_xyz_t &xyz)
-{
-    bool latency_enabled =
-        Sim()->getCfg()->getBool("perf_model/dram/xyz_latency/enabled");
-    UInt64 NUM_OF_LAYERS = NUM_OF_CHANNELS;
-
-    if (!latency_enabled){
-        return 1.0;
-    }
-
-    if (NUM_OF_CHANNELS <= 1 || NUM_OF_LAYERS <= 1 || (NUM_OF_BANKS / NUM_OF_CHANNELS) <= 1){
-        return 1.0;
-    }
-
-    double x = (double)xyz.x_channel / (NUM_OF_CHANNELS - 1);
-    double y = (double)xyz.y_layer / (NUM_OF_LAYERS - 1);
-    double z = (double)xyz.z_bank / ((NUM_OF_BANKS / NUM_OF_CHANNELS) - 1);
-
-    double channel_w = Sim()->getCfg()->getFloat("perf_model/dram/xyz_latency/channel_weight");
-    double tsv_w = Sim()->getCfg()->getFloat("perf_model/dram/xyz_latency/TSV_weight");
-    double bank_w = Sim()->getCfg()->getFloat("perf_model/dram/xyz_latency/bank_weight");
-    double local_w = Sim()->getCfg()->getFloat("perf_model/dram/xyz_latency/locality_weight");
-
-    const double distance = (x * x + y * y + z * z) / 3.0;
-    const double spatial_score = channel_w * x + tsv_w * y + bank_w * z + local_w * distance;
-
-    double kSensitivity = Sim()->getCfg()->getFloat("perf_model/dram/xyz_latency/sensitivity");
-    double factor = 1.0 + (spatial_score - 0.5) * kSensitivity;
-
-    return factor;
-}
\ No newline at end of file
```

### [`common/performance_model/dram_perf_model_constant.cc`](file:///home/reze/tools/CoMeT/common/performance_model/dram_perf_model_constant.cc)

**Changes**: `+5` / `-11` lines  
**Purpose**: Updates DRAM access latency calculation to reflect normal vs. low-power mode.

```diff
diff --git a/common/performance_model/dram_perf_model_constant.cc b/common/performance_model/dram_perf_model_constant.cc
old mode 100644
new mode 100755
index b32306f3..3b1ce6a4
--- a/common/performance_model/dram_perf_model_constant.cc
+++ b/common/performance_model/dram_perf_model_constant.cc
@@ -79,29 +79,23 @@ DramPerfModelConstant::getAccessLatency(SubsecondTime pkt_time, UInt64 pkt_size,
 
    UInt32 bank_nr = get_address_bank(address, requester);
    int bank_mode = Sim()->m_bank_modes[bank_nr];
-   dram_xyz_t xyz = get_address_xyz(address, requester, bank_nr);
 
-   SubsecondTime base_latency;
+   SubsecondTime access_latency;
 
    // Distinguish between dram power modes.
    if (bank_mode == LOW_POWER) // Low power mode
    {
-      base_latency = m_dram_access_cost_lowpower;
+      access_latency = queue_delay + processing_time + m_dram_access_cost_lowpower;
    }
    else // Normal power mode.
    {
-      base_latency = m_dram_access_cost;
+      access_latency = queue_delay + processing_time + m_dram_access_cost;
    }
 
-   double xyz_factor = computeXYZLatencyFactor(xyz);
-   SubsecondTime effective_latency = base_latency * xyz_factor;
-
-   SubsecondTime access_latency = queue_delay + processing_time + effective_latency;
-
    perf->updateTime(pkt_time);
    perf->updateTime(pkt_time + queue_delay, ShmemPerf::DRAM_QUEUE);
    perf->updateTime(pkt_time + queue_delay + processing_time, ShmemPerf::DRAM_BUS);
-   perf->updateTime(pkt_time + queue_delay + processing_time + effective_latency, ShmemPerf::DRAM_DEVICE);
+   perf->updateTime(pkt_time + queue_delay + processing_time + m_dram_access_cost, ShmemPerf::DRAM_DEVICE);
 
    // Update Memory Counters
    m_num_accesses ++;
@@ -109,4 +103,4 @@ DramPerfModelConstant::getAccessLatency(SubsecondTime pkt_time, UInt64 pkt_size,
    m_total_queueing_delay += queue_delay;
 
    return access_latency;
-}
\ No newline at end of file
+}
```

---

## 2. System Synchronization & Barrier Tracing

Extends the barrier synchronization server to track instruction count deltas, thread mappings, weights, and notify CFS-Lite of barrier epochs.

### [`common/system/barrier_sync_server.h`](file:///home/reze/tools/CoMeT/common/system/barrier_sync_server.h)

**Changes**: `+79` / `-14` lines  
**Purpose**: Declares barrier trace file streams, per-core metric tracking, and notifyCFSStarted() hook.

```diff
diff --git a/common/system/barrier_sync_server.h b/common/system/barrier_sync_server.h
index 227de9a0..fd267ccc 100644
--- a/common/system/barrier_sync_server.h
+++ b/common/system/barrier_sync_server.h
@@ -4,14 +4,26 @@
 #include "fixed_types.h"
 #include "cond.h"
 #include "hooks_manager.h"
-
+#include "clock_skew_minimization_object.h"
+#include <fstream>
 #include <vector>
+#include <map>
 
 class CoreManager;
+class StatsMetricBase;
+
 
 class BarrierSyncServer : public ClockSkewMinimizationServer
 {
    private:
+
+      std::ofstream m_function_log;
+      std::map<String, UInt64> m_function_count;
+
+      void logFunctionCall(
+         const char *func,
+         SubsecondTime time = SubsecondTime::Zero());
+
       SubsecondTime m_barrier_interval;
       SubsecondTime m_next_barrier_time;
       std::vector<SubsecondTime> m_local_clock_list;
@@ -20,10 +32,21 @@ class BarrierSyncServer : public ClockSkewMinimizationServer
       std::vector<core_id_t> m_to_release;
       std::vector<core_id_t> m_core_group;
       std::vector<thread_id_t> m_core_thread;
+      std::vector<UInt64> m_last_instruction_count;
       SubsecondTime m_global_time;
       bool m_fastforward;
       volatile bool m_disable;
 
+      std::ofstream m_barrier_instruction_trace;
+      std::ofstream m_barrier_thread_mapping_trace;
+      std::ofstream m_barrier_thread_weight_trace;
+      bool m_barrier_trace_enabled;
+      bool m_barrier_trace_counters_ready;
+
+      std::vector<StatsMetricBase*> m_core_running_thread_metrics;
+      std::vector<StatsMetricBase*> m_core_weight_metrics;
+      std::vector<StatsMetricBase*> m_thread_weight_metrics;
+
       bool isBarrierReached(void);
       bool barrierRelease(thread_id_t thread_id = INVALID_THREAD_ID, bool continue_until_release = false);
       void abortBarrier(void);
@@ -31,35 +54,77 @@ class BarrierSyncServer : public ClockSkewMinimizationServer
       void releaseThread(thread_id_t thread_id);
       void signal();
       void doRelease(int n);
+      void initializeBarrierTraceFiles();
+      void dumpBarrierStats();
 
-      static SInt64 hookThreadExit(UInt64 object, UInt64 argument) {
-         ((BarrierSyncServer*)object)->threadExit((HooksManager::ThreadTime*)argument); return 0;
+      static SInt64 hookThreadExit(UInt64 object, UInt64 argument)
+      {
+         ((BarrierSyncServer*)object)->threadExit(
+            (HooksManager::ThreadTime*)argument);
+         return 0;
       }
-      static SInt64 hookThreadStall(UInt64 object, UInt64 argument) {
-         ((BarrierSyncServer*)object)->threadStall((HooksManager::ThreadStall*)argument); return 0;
+
+      static SInt64 hookThreadStall(UInt64 object, UInt64 argument)
+      {
+         ((BarrierSyncServer*)object)->threadStall(
+            (HooksManager::ThreadStall*)argument);
+         return 0;
       }
-      static SInt64 hookThreadMigrate(UInt64 object, UInt64 argument) {
-         ((BarrierSyncServer*)object)->threadMigrate((HooksManager::ThreadMigrate*)argument); return 0;
+
+      static SInt64 hookThreadMigrate(UInt64 object, UInt64 argument)
+      {
+         ((BarrierSyncServer*)object)->threadMigrate(
+            (HooksManager::ThreadMigrate*)argument);
+         return 0;
       }
+
       void threadExit(HooksManager::ThreadTime *argument);
       void threadStall(HooksManager::ThreadStall *argument);
       void threadMigrate(HooksManager::ThreadMigrate *argument);
 
    public:
+
       BarrierSyncServer();
       ~BarrierSyncServer();
 
       virtual void setDisable(bool disable);
-      virtual void setGroup(core_id_t core_id, core_id_t master_core_id);
-      void synchronize(core_id_t core_id, SubsecondTime time);
+      virtual void setGroup(core_id_t core_id,
+                            core_id_t master_core_id);
+
+      void synchronize(core_id_t core_id,
+                       SubsecondTime time);
+
+      // Declared to match definition on line 660 of barrier_sync_server.cc
+      void notifyCFSStarted(SubsecondTime time);
+
       void release() { abortBarrier(); }
+
       void advance();
-      void setFastForward(bool fastforward, SubsecondTime next_barrier_time = SubsecondTime::MaxTime());
-      SubsecondTime getGlobalTime(bool upper_bound = false) { return upper_bound ? m_next_barrier_time : m_global_time; }
-      void setBarrierInterval(SubsecondTime barrier_interval) { m_barrier_interval = barrier_interval; }
-      SubsecondTime getBarrierInterval() const { return m_barrier_interval; }
+
+      void setFastForward(
+         bool fastforward,
+         SubsecondTime next_barrier_time =
+            SubsecondTime::MaxTime());
+
+      SubsecondTime getGlobalTime(bool upper_bound = false)
+      {
+         return upper_bound ?
+            m_next_barrier_time :
+            m_global_time;
+      }
+
+      void setBarrierInterval(
+         SubsecondTime barrier_interval)
+      {
+         m_barrier_interval = barrier_interval;
+      }
+
+      SubsecondTime getBarrierInterval() const
+      {
+         return m_barrier_interval;
+      }
 
       void printState(void);
 };
 
-#endif /* __BARRIER_SYNC_SERVER_H__ */
+#endif
```

### [`common/system/barrier_sync_server.cc`](file:///home/reze/tools/CoMeT/common/system/barrier_sync_server.cc)

**Changes**: `+183` / `-2` lines  
**Purpose**: Initializes barrier trace files and logs periodic instruction / thread metrics.

```diff
diff --git a/common/system/barrier_sync_server.cc b/common/system/barrier_sync_server.cc
index ae51d501..ea9eb908 100644
--- a/common/system/barrier_sync_server.cc
+++ b/common/system/barrier_sync_server.cc
@@ -21,9 +21,12 @@ BarrierSyncServer::BarrierSyncServer()
    , m_core_cond(Sim()->getConfig()->getApplicationCores(), NULL)
    , m_core_group(Sim()->getConfig()->getApplicationCores(), INVALID_CORE_ID)
    , m_core_thread(Sim()->getConfig()->getApplicationCores(), INVALID_THREAD_ID)
+   , m_last_instruction_count(Sim()->getConfig()->getApplicationCores(), 0)
    , m_global_time(SubsecondTime::Zero())
    , m_fastforward(false)
    , m_disable(false)
+   , m_barrier_trace_enabled(false)
+   , m_barrier_trace_counters_ready(false)
 {
    try
    {
@@ -45,14 +48,173 @@ BarrierSyncServer::BarrierSyncServer()
    Sim()->getHooksManager()->registerHook(HookType::HOOK_THREAD_MIGRATE, BarrierSyncServer::hookThreadMigrate, (UInt64)this, HooksManager::ORDER_NOTIFY_POST);
 
    registerStatsMetric("barrier", 0, "global_time", &m_global_time);
+
+  // Stop logging
+  // initializeBarrierTraceFiles();
 }
 
 BarrierSyncServer::~BarrierSyncServer()
 {
+   if (m_barrier_instruction_trace.is_open())
+      m_barrier_instruction_trace.close();
+   if (m_barrier_thread_mapping_trace.is_open())
+      m_barrier_thread_mapping_trace.close();
+   if (m_barrier_thread_weight_trace.is_open())
+      m_barrier_thread_weight_trace.close();
+
    for(core_id_t core_id = 0; core_id < (core_id_t)Sim()->getConfig()->getApplicationCores(); ++core_id)
       delete m_core_cond[core_id];
 }
 
+void
+BarrierSyncServer::initializeBarrierTraceFiles()
+{
+   const String instruction_path = Sim()->getConfig()->formatOutputFileName("barrier_instruction.trace");
+   const String mapping_path = Sim()->getConfig()->formatOutputFileName("barrier_thread_mapping.trace");
+   const String weight_path = Sim()->getConfig()->formatOutputFileName("barrier_thread_weight.trace");
+
+   m_barrier_instruction_trace.open(instruction_path.c_str(), std::ios::out | std::ios::trunc);
+   m_barrier_thread_mapping_trace.open(mapping_path.c_str(), std::ios::out | std::ios::trunc);
+   m_barrier_thread_weight_trace.open(weight_path.c_str(), std::ios::out | std::ios::trunc);
+
+   if (!m_barrier_instruction_trace.is_open() || !m_barrier_thread_mapping_trace.is_open() || !m_barrier_thread_weight_trace.is_open())
+   {
+      LOG_PRINT_WARNING("Could not open barrier-level trace files (%s, %s, %s)", instruction_path.c_str(), mapping_path.c_str(), weight_path.c_str());
+      m_barrier_trace_enabled = false;
+      return;
+   }
+
+   const UInt32 ncores = Sim()->getConfig()->getApplicationCores();
+   for (UInt32 core_id = 0; core_id < ncores; ++core_id)
+   {
+      m_barrier_instruction_trace << "C_" << core_id << "\t";
+      m_barrier_thread_mapping_trace << "C_" << core_id << "\t";
+      m_barrier_thread_weight_trace << "C_" << core_id << "\t";
+      m_last_instruction_count[core_id] = 0;
+   }
+
+   m_barrier_instruction_trace << "\n";
+   m_barrier_thread_mapping_trace << "\n";
+   m_barrier_thread_weight_trace << "\n";
+   m_barrier_trace_enabled = true;
+   m_barrier_trace_counters_ready = false;
+
+   m_core_running_thread_metrics.resize(ncores, nullptr);
+   m_core_weight_metrics.resize(ncores, nullptr);
+}
+
+void
+BarrierSyncServer::dumpBarrierStats()
+{
+   if (!m_barrier_trace_enabled)
+      return;
+
+   const UInt32 ncores = Sim()->getConfig()->getApplicationCores();
+
+   // First-epoch initialisation: snapshot baseline instruction counts.
+   // Use per-core guard so a single unready core doesn't abort the whole epoch.
+   if (!m_barrier_trace_counters_ready)
+   {
+      bool all_ready = true;
+      for (UInt32 core_id = 0; core_id < ncores; ++core_id)
+      {
+         Core *core = Sim()->getCoreManager()->getCoreFromID(core_id);
+         if (!core || !core->getPerformanceModel())
+         {
+            all_ready = false;
+            continue; // leave m_last_instruction_count[core_id] == 0
+         }
+         m_last_instruction_count[core_id] = core->getPerformanceModel()->getInstructionCount();
+      }
+      if (all_ready)
+         m_barrier_trace_counters_ready = true;
+      // Continue even if not all ready — write partial zeros rather than skip the epoch.
+   }
+
+   for (UInt32 core_id = 0; core_id < ncores; ++core_id)
+   {
+      Core *core = Sim()->getCoreManager()->getCoreFromID(core_id);
+
+      // ── Instruction delta ────────────────────────────────────────────────
+      UInt64 delta_icount = 0;
+      if (core && core->getPerformanceModel())
+      {
+         UInt64 current_icount = core->getPerformanceModel()->getInstructionCount();
+         delta_icount = current_icount - m_last_instruction_count[core_id];
+         m_last_instruction_count[core_id] = current_icount;
+      }
+
+      // ── Thread mapping ───────────────────────────────────────────────────
+      thread_id_t tid = INVALID_THREAD_ID;
+
+      if (!m_core_running_thread_metrics[core_id])
+         m_core_running_thread_metrics[core_id] = Sim()->getStatsManager()->getMetricObject("scheduler", core_id, "running_thread");
+
+      StatsMetricBase *thread_metric = m_core_running_thread_metrics[core_id];
+      if (thread_metric)
+      {
+         UInt64 r_tid = thread_metric->recordMetric();
+         if (r_tid == (UInt64)-1)
+            tid = INVALID_THREAD_ID;
+         else
+            tid = (thread_id_t)r_tid;
+      }
+      else
+      {
+         if (m_barrier_acquire_list[core_id] && m_core_thread[core_id] != INVALID_THREAD_ID)
+            tid = m_core_thread[core_id];
+         else if (core && core->getThread())
+            tid = core->getThread()->getId();
+      }
+
+      // ── Thread weight ────────────────────────────────────────────────────
+      // Prefer per-thread weight stat when available (CFS-lite). For other
+      // schedulers, fall back to per-core running_weight if exported, otherwise
+      // use a default active-thread weight.
+      UInt64 running_weight = 0;
+      if (tid != INVALID_THREAD_ID) {
+         if ((size_t)tid >= m_thread_weight_metrics.size())
+            m_thread_weight_metrics.resize(tid + 16, nullptr);
+
+         if (!m_thread_weight_metrics[tid])
+            m_thread_weight_metrics[tid] = Sim()->getStatsManager()->getMetricObject("scheduler_thread", (UInt32)tid, "weight");
+
+         StatsMetricBase *weight_metric = m_thread_weight_metrics[tid];
+
+         if (weight_metric)
+            running_weight = weight_metric->recordMetric();
+
+         if (!running_weight)
+         {
+            if (!m_core_weight_metrics[core_id])
+               m_core_weight_metrics[core_id] = Sim()->getStatsManager()->getMetricObject("scheduler", core_id, "running_weight");
+
+            StatsMetricBase *core_weight_metric = m_core_weight_metrics[core_id];
+
+            if (core_weight_metric)
+               running_weight = core_weight_metric->recordMetric();
+         }
+
+         if (!running_weight)
+            running_weight = 1024;
+      }
+
+      // ── Emit ─────────────────────────────────────────────────────────────
+      m_barrier_instruction_trace << delta_icount << "\t";
+
+      if (tid == INVALID_THREAD_ID)
+         m_barrier_thread_mapping_trace << -1 << "\t";
+      else
+         m_barrier_thread_mapping_trace << (UInt64)tid << "\t";
+
+      m_barrier_thread_weight_trace << running_weight << "\t";
+   }
+
+   m_barrier_instruction_trace << "\n";
+   m_barrier_thread_mapping_trace << "\n";
+   m_barrier_thread_weight_trace << "\n";
+}
+
 void
 BarrierSyncServer::synchronize(core_id_t core_id, SubsecondTime time)
 {
@@ -66,13 +228,31 @@ BarrierSyncServer::synchronize(core_id_t core_id, SubsecondTime time)
       master_core_id = core_id;  // In fast-forward, the SMT performance model in not active so every core (HW context) calls into the barrier
    else
       master_core_id = m_core_group[core_id] == INVALID_CORE_ID ? core_id : m_core_group[core_id];
-   Core *master_core = Sim()->getCoreManager()->getCoreFromID(core_id);
+   Core *master_core = Sim()->getCoreManager()->getCoreFromID(master_core_id);
    thread_id_t thread_me = core->getThread()->getId();
 
    CLOG("barrier", "Core %d entry (master core %d, thread %d, ffwd %d)", core_id, master_core_id, thread_me, m_fastforward);
    LOG_PRINT("Received 'SIM_BARRIER_WAIT' from Core(%i), Time(%s)", core_id, itostr(time).c_str());
 
    LOG_ASSERT_ERROR(core->getState() == Core::RUNNING || core->getState() == Core::INITIALIZING, "Core(%i) is not running or initializing at time(%s)", core_id, itostr(time).c_str());
+
+   // releaseThread() marks a barrier participant for deferred release by zeroing
+   // its local clock while keeping acquire=true until barrierRelease() processes it.
+   // Also, if the same thread re-enters on this master core while acquire is still
+   // set, the previous acquire state is stale and must be cleared before re-acquire.
+   if (m_barrier_acquire_list[master_core_id])
+   {
+      const bool stale_release = m_local_clock_list[master_core_id] == SubsecondTime::Zero();
+      const bool stale_same_thread = m_core_thread[master_core_id] == thread_me;
+      if (stale_release || stale_same_thread)
+      {
+         CLOG("barrier", "Clearing stale acquire on master core %d (old thread %d, new thread %d, zero_clock %d, same_thread %d)",
+            master_core_id, m_core_thread[master_core_id], thread_me, stale_release, stale_same_thread);
+         m_barrier_acquire_list[master_core_id] = false;
+         m_core_thread[master_core_id] = INVALID_THREAD_ID;
+      }
+   }
+
    LOG_ASSERT_ERROR(m_barrier_acquire_list[master_core_id] == false, "Core(%i) or its sibling is already in the barrier (this is thread %d, we have thread %d)", master_core_id, thread_me, m_core_thread[master_core_id]);
 
    if (time < m_next_barrier_time && !m_fastforward)
@@ -138,7 +318,7 @@ BarrierSyncServer::releaseThread(thread_id_t thread_id)
    {
       if (m_barrier_acquire_list[core_id] && m_core_thread[core_id] == thread_id)
       {
-         // Make sure thread is released on next barrierRelease()
+         // Make sure thread is released on next barrierRelease().
          m_local_clock_list[core_id] = SubsecondTime::Zero();
       }
    }
@@ -269,6 +449,7 @@ BarrierSyncServer::barrierRelease(thread_id_t caller_id, bool continue_until_rel
       m_global_time = m_next_barrier_time;
       CLOG("barrier", "Barrier %" PRId64 "ns", m_next_barrier_time.getNS());
       Sim()->getHooksManager()->callHooks(HookType::HOOK_PERIODIC, static_cast<subsecond_time_t>(m_next_barrier_time).m_time);
+      dumpBarrierStats();
 
       if (continue_until_release)
       {
```

---

## 3. Scheduler Core Infrastructure

Registers the CFS Lite and CFS Lite Runtime schedulers into the simulation factory, and adds finite-value guards to CPU utilization metrics.

### [`common/scheduler/scheduler.cc`](file:///home/reze/tools/CoMeT/common/scheduler/scheduler.cc)

**Changes**: `+6` / `-0` lines  
**Purpose**: Adds factory instantiation branches for 'cfs_lite' and 'cfs_lite_runtime'.

```diff
diff --git a/common/scheduler/scheduler.cc b/common/scheduler/scheduler.cc
index 5ec34fa1..b55c18b9 100644
--- a/common/scheduler/scheduler.cc
+++ b/common/scheduler/scheduler.cc
@@ -5,6 +5,8 @@
 #include "scheduler_big_small.h"
 #include "scheduler_sequential.h"
 #include "scheduler_open.h"
+#include "scheduler_cfs_lite.h"
+#include "scheduler_cfs_lite_runtime.h"
 #include "simulator.h"
 #include "config.hpp"
 #include "core_manager.h"
@@ -27,6 +29,10 @@ Scheduler* Scheduler::create(ThreadManager *thread_manager)
        return new SchedulerSequential(thread_manager);
     else if (type == "open")
         return new SchedulerOpen(thread_manager);
+   else if (type == "cfs_lite")
+      return new SchedulerCFSLite(thread_manager);
+   else if (type == "cfs_lite_runtime")
+      return new SchedulerCFSLiteRuntime(thread_manager);
    else
       LOG_PRINT_ERROR("Unknown scheduler type %s", type.c_str());
 }
```

### [`common/scheduler/performance_counters.cc`](file:///home/reze/tools/CoMeT/common/scheduler/performance_counters.cc)

**Changes**: `+4` / `-0` lines  
**Purpose**: Adds std::isfinite guards to prevent division-by-zero or NaN in core utilization calculations.

```diff
diff --git a/common/scheduler/performance_counters.cc b/common/scheduler/performance_counters.cc
index 6b536bb3..17c9afe6 100755
--- a/common/scheduler/performance_counters.cc
+++ b/common/scheduler/performance_counters.cc
@@ -1,5 +1,6 @@
 #include "performance_counters.h"
 
+#include <cmath>
 #include <fstream>
 #include <sstream>
 #include <iostream>
@@ -207,6 +208,9 @@ double PerformanceCounters::getUtilizationOfCore(int coreId) const {
         }
     }
     float total = getCPIOfCore(coreId);
+    if (!std::isfinite(cpi) || !std::isfinite(total) || total <= 0.0f) {
+        return 0.0;
+    }
     return cpi / total;
 }
```

---

## 4. DTM Policy Abstraction Interface

Defines the abstract interface and decision structures for dynamic thermal management policies in CoMeT.

### [`common/scheduler/policies/dtmpolicy.h`](file:///home/reze/tools/CoMeT/common/scheduler/policies/dtmpolicy.h)

**Changes**: `+82` / `-0` lines  
**Purpose**: Defines enum class DtmAction (NONE, DVFS, YIELD, MIGRATE, DRAM_MODE), struct DtmDecision, and pure-virtual class DtmPolicy.

```diff
diff --git a/common/scheduler/policies/dtmpolicy.h b/common/scheduler/policies/dtmpolicy.h
new file mode 100644
index 00000000..9d69efe0
--- /dev/null
+++ b/common/scheduler/policies/dtmpolicy.h
@@ -0,0 +1,82 @@
+/**
+ * dtmpolicy.h
+ *
+ * Abstract interface for pluggable Dynamic Thermal Management (DTM) policies
+ * used by SchedulerCFSLite.
+ *
+ * To add a new DTM policy:
+ *   1. Create a new class in the policies/ folder that inherits DtmPolicy.
+ *   2. Implement getDecisions().
+ *   3. Add an `else if (logic == "your_name")` branch in
+ *      SchedulerCFSLite::initDtmPolicy().
+ *   4. Add `logic = your_name` under [scheduler/cfs_lite/dtm] in base.cfg.
+ */
+
+#ifndef __DTMPOLICY_H
+#define __DTMPOLICY_H
+
+#include <vector>
+#include <map>
+
+// ─────────────────────────────────────────────────────────────────────────────
+// Shared decision types (used by every DtmPolicy implementation)
+// ─────────────────────────────────────────────────────────────────────────────
+
+/** Action types that a DTM policy can request from the scheduler. */
+enum class DtmAction {
+    NONE,       ///< No action required for this entry.
+    DVFS,       ///< Change frequency of core_id to target_freq (MHz).
+    YIELD,      ///< Cooperatively yield thread_id off its core.
+    MIGRATE,    ///< Move thread_id to target_core, optionally swapping with target_thread_id.
+    DRAM_MODE   ///< Set DRAM bank bank_id to bank_mode (0=lowpower, 1=normal).
+                ///<   Low-power mode has higher latency, limiting effective memory bandwidth.
+};
+
+/**
+ * A single scheduling/thermal action returned by a DtmPolicy.
+ * The scheduler inspects the 'action' field and executes the relevant fields.
+ */
+struct DtmDecision {
+    DtmAction action      = DtmAction::NONE;
+    int       core_id     = -1;   ///< Core affected (DVFS) or currently running thread (YIELD/MIGRATE).
+    int       thread_id   = -1;   ///< Thread to yield or migrate  (-1 = N/A).
+    int       target_core = -1;   ///< Destination core             (MIGRATE only).
+    int       target_thread_id = -1; ///< Occupant to exchange with (MIGRATE only).
+    int       target_freq = -1;   ///< New frequency in MHz         (DVFS only).
+    int       bank_id     = -1;   ///< DRAM bank to change          (DRAM_MODE only).
+    int       bank_mode   = -1;   ///< New bank mode: 0=lowpower, 1=normal (DRAM_MODE only).
+};
+
+// ─────────────────────────────────────────────────────────────────────────────
+// Abstract policy interface
+// ─────────────────────────────────────────────────────────────────────────────
+
+/**
+ * Abstract base class for DTM policies used with SchedulerCFSLite.
+ *
+ * Each policy receives a lightweight snapshot of the scheduler's state and
+ * returns a list of DtmDecision structs.  The scheduler executes each decision
+ * via its own threadYield / migrateThread / setCoreFrequency APIs, keeping
+ * the policy fully decoupled from Sniper internals.
+ *
+ * @param core_thread_running  Vector of size num_cores.
+ *                             core_thread_running[c] = thread_id running on core c,
+ *                             or -1 if the core is idle.
+ * @param thread_priorities    Map from thread_id to nice-style priority
+ *                             (lower value = higher priority).
+ * @param core_rq_empty        core_rq_empty[c] = true when the per-core
+ *                             run-queue for core c has no waiting threads.
+ * @return                     List of DtmDecision structs; at most one
+ *                             non-NONE action per core per call.
+ */
+class DtmPolicy {
+public:
+    virtual ~DtmPolicy() {}
+
+    virtual std::vector<DtmDecision> getDecisions(
+        const std::vector<int>&    core_thread_running,
+        const std::map<int,double>& thread_weights,
+        const std::vector<bool>&   core_rq_empty) = 0;
+};
+
+#endif // __DTMPOLICY_H
```

---

## 5. CoreMemDTM Algorithm Implementation

The central implementation of the CoreMemDTM coordinated policy, comprising coarse-grained DVFS, fine-grained stall balancing, round-robin memory channel throttling, and singleton state coordination.

### [`common/scheduler/policies/coreMemDTM.h`](file:///home/reze/tools/CoMeT/common/scheduler/policies/coreMemDTM.h)

**Changes**: `+181` / `-0` lines  
**Purpose**: Header declarations for DVFSCoreMem, DramCoreMem, and singleton DtmStateManager.

```diff
diff --git a/common/scheduler/policies/coreMemDTM.h b/common/scheduler/policies/coreMemDTM.h
new file mode 100755
index 00000000..efd9d3a4
--- /dev/null
+++ b/common/scheduler/policies/coreMemDTM.h
@@ -0,0 +1,181 @@
+#ifndef __CORE_MEM_DTM_H
+#define __CORE_MEM_DTM_H
+
+#include "dvfspolicy.h"
+#include "drampolicy.h"
+#include "performance_counters.h"
+#include "subsecond_time.h"
+#include <vector>
+#include <map>
+#include <string>
+#include <fstream> // Required for std::ofstream
+
+// Forward declaration
+class DtmStateManager;
+
+// ENUM for last decision made
+enum LastDecision { NONE, CORE, MEMORY };
+
+
+// ############################################################################
+// ## 1. Coordinated Core DTM Policy (DVFSCoreMem)
+// ############################################################################
+class DVFSCoreMem : public DVFSPolicy {
+public:
+    DVFSCoreMem(
+        const PerformanceCounters *performanceCounters,
+        int numberOfCores,
+        int minFrequency,
+        int maxFrequency,
+        int frequencyStepSize,
+        DtmStateManager *dtmManager,
+        const std::vector<float>& dvfs_temp_margins,
+        const std::vector<int>& dvfs_frequencies,
+        const std::vector<float>& sb_temp_thresholds_C,
+        const std::vector<int>& sb_stall_counts_S,
+        float alpha,
+        float beta
+    );
+
+    virtual std::vector<int> getFrequencies(
+        const std::vector<int> &oldFrequencies,
+        const std::vector<bool> &activeCores
+    );
+
+private:
+    // Pointers to simulation objects
+    const PerformanceCounters *m_performanceCounters;
+    DtmStateManager *m_dtmManager;
+
+    // System configuration
+    int m_numberOfCores;
+    int m_minFrequency;
+    int m_maxFrequency;
+    int m_frequencyStepSize;
+
+    // --- Parameters for Coarse-Grained DVFS (get_baseline_frequency) ---
+    std::vector<float> m_dvfs_temp_margins;
+    std::vector<int> m_dvfs_frequencies;
+    bool m_dvfs_initialized = false;
+
+    // --- Parameters for Fine-Grained Stall Balancing (get_SB_count) ---
+    std::vector<float> m_sb_temp_thresholds_C;
+    std::vector<int> m_sb_stall_counts_S;
+    float m_alpha;
+    float m_beta;
+
+    int get_baseline_frequency(float T_dvfs, float T_P);
+    int get_SB_count(float T_max, float T_avg, float T_P);
+};
+
+
+// ############################################################################
+// ## 2. Coordinated Memory DTM Policy (DramCoreMem)
+// ############################################################################
+class DramCoreMem : public DramPolicy {
+public:
+    DramCoreMem(
+        const PerformanceCounters *performanceCounters,
+        int numberOfBanks,
+        DtmStateManager *dtmManager,
+        const std::vector<float>& tempThresholds_M,
+        const std::vector<int>& channelCounts_L
+    );
+
+    virtual std::map<int, int> getNewBankModes(std::map<int, int> old_bank_modes);
+
+private:
+    const PerformanceCounters *m_performanceCounters;
+    DtmStateManager *m_dtmManager;
+    int m_numberOfBanks;
+    std::vector<float> m_tempThresholds_M;
+    std::vector<int> m_channelCounts_L;
+    // [Round-Robin LPM] Optional internal channel index for policy-local tracking:
+    // int m_lastLpmChannelIndex;
+};
+
+
+// ############################################################################
+// ## 3. The Singleton State Manager
+// ############################################################################
+class DtmStateManager {
+public:
+    static DtmStateManager* getInstance();
+
+    void makeCoordinatedDecision(
+        float peakCoreTemp,
+        float peakMemTemp
+    );
+
+    // --- Getters for config limits ---
+    float getCoreTempLimit() const;
+    float getMemTempLimit() const;
+
+    // --- Public logging function ---
+    void logCurrentState(SubsecondTime currentTime, float peakCoreTemp, float peakMemTemp);
+
+
+    // --- K-Epoch State Management for Core DTM ---
+    int getLastStallBalancedCore() const;
+    void setLastStallBalancedCore(int coreId);
+    void incrementEpoch();
+    bool isKthEpoch() const;
+    void updateKEpochMaxTemps(const std::vector<float>& current_temps);
+    void resetKEpochMaxTemps();
+    const std::vector<float>& getKEpochMaxTemps() const;
+    const std::vector<int>& getBaselineFrequencies() const;
+    void setBaselineFrequencies(const std::vector<int>& freqs);
+    
+    // --- Current Epoch Temperature Tracking ---
+    void updateCurrentEpochMaxTemps(const std::vector<float>& current_temps);
+    void resetCurrentEpochMaxTemps();
+    const std::vector<float>& getCurrentEpochMaxTemps() const;
+    float getCurrentEpochPeakTemp() const;
+
+    // --- Round-Robin LPM State Management for Memory Channels ---
+    // [Round-Robin LPM] Getters and setters for round-robin channel throttling
+    int getLastLpmChannel() const;
+    void setLastLpmChannel(int channelId);
+
+    // Fetch state
+    LastDecision getLastDecision() const;
+
+private:
+    DtmStateManager();
+    ~DtmStateManager();
+
+    // ===== 1. Configuration Parameters =====
+    float coreTempLimit;
+    float memTempLimit;
+    float coreDtmThreshold;
+    float memDtmThreshold;
+
+    // ===== 2. Per-Epoch Coordinated Decision State =====
+    bool coreHeated;
+    bool memHeated;
+
+    // ===== 3. State for Fine-Grained Stall-Balancing =====
+    int lastStallBalancedCoreIndex;
+
+    // ===== 3.1 State for Round-Robin LPM Channel Selection =====
+    // [Round-Robin LPM] Persistent pointer tracking last channel throttled
+    int lastLpmChannelIndex;
+
+    // ===== 4. State for Coarse-Grained DVFS =====
+    unsigned long long m_currentDvfsEpoch;
+    int m_dvfsIntervalK;
+    std::vector<float> m_k_epoch_max_temps;
+    std::vector<float> m_current_epoch_max_temps;  // Track current epoch max temps for logging
+    std::vector<int> m_baseline_frequencies;
+
+    // ===== 5. State for Debugging and History Logging =====
+    LastDecision lastAction;
+    SubsecondTime lastActionTime;
+    std::ofstream m_logFile;
+
+    // ===== Singleton instance pointer =====
+    static DtmStateManager* instance;
+};
+
+#endif // __CORE_MEM_DTM_H
+
```

### [`common/scheduler/policies/coreMemDTM.cc`](file:///home/reze/tools/CoMeT/common/scheduler/policies/coreMemDTM.cc)

**Changes**: `+525` / `-0` lines  
**Purpose**: Full algorithm: hotspot detection, core frequency adjustments, core stalling with alpha/beta localized checks, round-robin LPM channel transitions, and state logging.

```diff
diff --git a/common/scheduler/policies/coreMemDTM.cc b/common/scheduler/policies/coreMemDTM.cc
new file mode 100755
index 00000000..4f56d00c
--- /dev/null
+++ b/common/scheduler/policies/coreMemDTM.cc
@@ -0,0 +1,525 @@
+#include "coreMemDTM.h"
+#include "config.hpp"     // For Sim()->getCfg()
+#include "simulator.h"    // For Sim()
+#include <numeric>   // For std::accumulate
+#include <algorithm> // For std::sort, std::max_element
+#include <vector>
+#include <iostream>
+
+// Initialize the static instance pointer for the singleton to null
+DtmStateManager* DtmStateManager::instance = nullptr;
+
+// ============================================================================
+// 1. Constructor & Destructor
+// ============================================================================
+
+DtmStateManager::DtmStateManager()
+    // Initialize member variables to default values
+    : coreHeated(false)
+    , memHeated(false)
+    , lastStallBalancedCoreIndex(0)
+    , lastLpmChannelIndex(0) // [Round-Robin LPM] Initialize last throttled channel index to 0
+    , lastAction(NONE)
+    , lastActionTime(SubsecondTime::Zero())
+{
+    // --- Load configuration parameters from the config file ---
+    coreTempLimit = Sim()->getCfg()->getFloat("scheduler/coreMemDTM/core_temp_limit");
+    memTempLimit = Sim()->getCfg()->getFloat("scheduler/coreMemDTM/mem_temp_limit");
+    coreDtmThreshold = Sim()->getCfg()->getFloat("scheduler/coreMemDTM/core_dtm_threshold");
+    memDtmThreshold = Sim()->getCfg()->getFloat("scheduler/coreMemDTM/mem_dtm_threshold");
+
+    // --- Initialize the K-epoch tracking for the Core DTM ---
+    m_dvfsIntervalK = Sim()->getCfg()->getInt("scheduler/coreMemDTM/k_interval");
+    int numCores = Sim()->getConfig()->getApplicationCores();
+    m_k_epoch_max_temps.resize(numCores, 0.0f);
+    m_current_epoch_max_temps.resize(numCores, 0.0f);
+    m_baseline_frequencies.resize(numCores, (int)(Sim()->getCfg()->getFloat("perf_model/core/max_frequency") * 1000 + 0.5));
+
+    // --- Open the log file and write the CSV header ---
+    std::string logFileName(Sim()->getCfg()->getString("scheduler/coreMemDTM/log_file_name").c_str());
+    m_logFile.open(logFileName.c_str());
+    if (m_logFile.is_open()) {
+        std::cout << "[DtmStateManager] Logging to " << logFileName << std::endl;
+        m_logFile << "Timestamp,PeakCoreTemp,PeakMemTemp,Decision,LastStallBalancedCore\n";
+    }
+}
+
+DtmStateManager::~DtmStateManager()
+{
+    // Ensure the log file is properly closed when the simulation ends
+    if (m_logFile.is_open()) {
+        m_logFile.close();
+    }
+}
+
+// ============================================================================
+// 2. Singleton Accessor
+// ============================================================================
+
+DtmStateManager* DtmStateManager::getInstance()
+{
+    // If the instance doesn't exist yet, create it.
+    if (instance == nullptr) {
+        instance = new DtmStateManager();
+    }
+    return instance;
+}
+
+// ============================================================================
+// 3. Core DTM Logic
+// ============================================================================
+
+void DtmStateManager::makeCoordinatedDecision(
+    float peakCoreTemp, float peakMemTemp)
+{
+    lastAction = NONE; // Default to no action
+
+    // Step 1: Determine the thermal state of each component for this epoch
+    coreHeated = (peakCoreTemp > coreDtmThreshold);
+    memHeated = (peakMemTemp > memDtmThreshold);
+
+    // Step 2: Implement the decision logic
+    if (coreHeated && !memHeated) {
+        // Case 1: Only the core is hot. Apply CoreDTM.
+        lastAction = CORE;
+    }
+    else if (!coreHeated && memHeated) {
+        // Case 2: Only the memory is hot. Apply MemoryDTM.
+        lastAction = MEMORY;
+    }
+    else if (coreHeated && memHeated) {
+        // Case 3: Both are hot. Prioritize the one with less thermal slack.
+        float coreSlack = coreTempLimit - peakCoreTemp;
+        float memSlack = memTempLimit - peakMemTemp;
+
+        if (coreSlack <= memSlack) {
+            // Core is in more danger, or equally so. Prioritize CoreDTM.
+            lastAction = CORE;
+        } else {
+            // Memory is in more danger. Prioritize MemoryDTM.
+            lastAction = MEMORY;
+        }
+    }
+    else {
+        // Case 4: Neither is hot. Do nothing.
+        lastAction = NONE;
+    }
+
+    // Update the timestamp for the last action taken for logging purposes
+    if (lastAction != NONE) {
+        lastActionTime = Sim()->getClockSkewMinimizationServer()->getGlobalTime();
+    }
+}
+
+
+// ============================================================================
+// 4. Getters and Setters for Policy State
+// ============================================================================
+
+int DtmStateManager::getLastStallBalancedCore() const {
+    return lastStallBalancedCoreIndex;
+}
+
+void DtmStateManager::setLastStallBalancedCore(int coreId) {
+    lastStallBalancedCoreIndex = coreId;
+}
+
+// [Round-Robin LPM] Getters and Setters for round-robin channel selection
+int DtmStateManager::getLastLpmChannel() const {
+    return lastLpmChannelIndex;
+}
+
+void DtmStateManager::setLastLpmChannel(int channelId) {
+    lastLpmChannelIndex = channelId;
+}
+
+void DtmStateManager::incrementEpoch() {
+    m_currentDvfsEpoch++;
+}
+
+bool DtmStateManager::isKthEpoch() const {
+    return (m_currentDvfsEpoch % m_dvfsIntervalK == 0);
+}
+
+void DtmStateManager::updateKEpochMaxTemps(const std::vector<float>& current_temps) {
+    for (size_t i = 0; i < current_temps.size(); ++i) {
+        if (current_temps[i] > m_k_epoch_max_temps[i]) {
+            m_k_epoch_max_temps[i] = current_temps[i];
+        }
+    }
+}
+
+void DtmStateManager::resetKEpochMaxTemps() {
+    std::fill(m_k_epoch_max_temps.begin(), m_k_epoch_max_temps.end(), 0.0f);
+}
+
+const std::vector<float>& DtmStateManager::getKEpochMaxTemps() const {
+    return m_k_epoch_max_temps;
+}
+
+void DtmStateManager::updateCurrentEpochMaxTemps(const std::vector<float>& current_temps) {
+    for (size_t i = 0; i < current_temps.size(); ++i) {
+        if (current_temps[i] > m_current_epoch_max_temps[i]) {
+            m_current_epoch_max_temps[i] = current_temps[i];
+        }
+    }
+}
+
+void DtmStateManager::resetCurrentEpochMaxTemps() {
+    std::fill(m_current_epoch_max_temps.begin(), m_current_epoch_max_temps.end(), 0.0f);
+}
+
+const std::vector<float>& DtmStateManager::getCurrentEpochMaxTemps() const {
+    return m_current_epoch_max_temps;
+}
+
+float DtmStateManager::getCurrentEpochPeakTemp() const {
+    return *std::max_element(m_current_epoch_max_temps.begin(), m_current_epoch_max_temps.end());
+}
+
+const std::vector<int>& DtmStateManager::getBaselineFrequencies() const {
+    return m_baseline_frequencies;
+}
+
+void DtmStateManager::setBaselineFrequencies(const std::vector<int>& freqs) {
+    m_baseline_frequencies = freqs;
+}
+
+float DtmStateManager::getCoreTempLimit() const {
+    return coreTempLimit;
+}
+
+float DtmStateManager::getMemTempLimit() const {
+    return memTempLimit;
+}
+
+LastDecision DtmStateManager::getLastDecision() const {
+    return lastAction;
+}
+
+// ============================================================================
+// 5. Logging Function
+// ============================================================================
+
+void DtmStateManager::logCurrentState(SubsecondTime currentTime, float peakCoreTemp, float peakMemTemp)
+{
+    if (m_logFile.is_open()) {
+        std::string decision_str;
+        switch (lastAction) {
+            case CORE:   decision_str = "CORE";   break;
+            case MEMORY: decision_str = "MEMORY"; break;
+            case NONE:   decision_str = "NONE";   break;
+        }
+        m_logFile << currentTime.getNS() << ","
+                  << peakCoreTemp << ","
+                  << peakMemTemp << ","
+                  << decision_str << ","
+                  << lastStallBalancedCoreIndex << "\n";
+        m_logFile.flush(); // Ensure data is written promptly
+        std::cout << "[DtmStateManager] Logged state at " << currentTime.getNS() << " ns: "
+             << "PeakCoreTemp=" << peakCoreTemp << "C, "
+             << "PeakMemTemp=" << peakMemTemp << "C, "
+             << "Decision=" << decision_str << ", "
+             << "LastStallBalancedCore=" << lastStallBalancedCoreIndex << std::endl;
+    }
+}
+
+// ============================================================================
+// DVFSCoreMem Implementation
+// ============================================================================
+
+DVFSCoreMem::DVFSCoreMem(
+    const PerformanceCounters *performanceCounters,
+    int numberOfCores,
+    int minFrequency,
+    int maxFrequency,
+    int frequencyStepSize,
+    DtmStateManager *dtmManager,
+    const std::vector<float>& dvfs_temp_margins,
+    const std::vector<int>& dvfs_frequencies,
+    const std::vector<float>& sb_temp_thresholds_C,
+    const std::vector<int>& sb_stall_counts_S,
+    float alpha,
+    float beta)
+    : m_performanceCounters(performanceCounters)
+    , m_dtmManager(dtmManager)
+    , m_numberOfCores(numberOfCores)
+    , m_minFrequency(minFrequency)
+    , m_maxFrequency(maxFrequency)
+    , m_frequencyStepSize(frequencyStepSize)
+    , m_dvfs_temp_margins(dvfs_temp_margins)
+    , m_dvfs_frequencies(dvfs_frequencies)
+    , m_sb_temp_thresholds_C(sb_temp_thresholds_C)
+    , m_sb_stall_counts_S(sb_stall_counts_S)
+    , m_alpha(alpha)
+    , m_beta(beta)
+    , m_dvfs_initialized(false)
+{}
+
+std::vector<int> DVFSCoreMem::getFrequencies(
+    const std::vector<int> &oldFrequencies,
+    const std::vector<bool> &activeCores)
+{
+    // --- Step 1: Gather Current System State ---
+    std::vector<float> current_temps(m_numberOfCores);
+    std::cout << "[DVFSCoreMem] Current core temperatures: ";
+    for (int i = 0; i < m_numberOfCores; ++i) {
+        current_temps[i] = m_performanceCounters->getTemperatureOfCore(i);
+        std::cout << i << ":" << current_temps[i] << " ";
+    }
+    std::cout << std::endl;
+
+    float T_max = *std::max_element(current_temps.begin(), current_temps.end());
+    float T_avg = std::accumulate(current_temps.begin(), current_temps.end(), 0.0f) / m_numberOfCores;
+    float T_P = m_dtmManager->getCoreTempLimit();
+
+    // Update both K-epoch and current epoch max temperatures
+    m_dtmManager->updateKEpochMaxTemps(current_temps);
+    m_dtmManager->updateCurrentEpochMaxTemps(current_temps);
+    m_dtmManager->incrementEpoch();
+
+    // --- Step 2: Coarse-Grained DVFS (runs every K epochs) or first run ---
+    if (m_dtmManager->isKthEpoch() || !m_dvfs_initialized) {
+        const std::vector<float>& k_epoch_temps = m_dtmManager->getKEpochMaxTemps();
+        std::vector<int> new_baselines(m_numberOfCores);
+        for (int i = 0; i < m_numberOfCores; ++i) {
+            new_baselines[i] = get_baseline_frequency(k_epoch_temps[i], T_P);
+        }
+        m_dtmManager->setBaselineFrequencies(new_baselines);
+        m_dtmManager->resetKEpochMaxTemps();
+        // Don't reset current epoch temps here - they reset at end of each epoch
+
+        // --- Coordinated Decision with Memory DTM ---
+        // Find Peak Mem Temp
+        int m_numberOfBanks = Sim()->getCfg()->getInt("memory/num_banks");
+        std::vector<std::pair<float, int>> bank_temps; // {temp, bank_id}
+        float T_mem_max = 0.0f;
+        for (int i = 0; i < m_numberOfBanks; ++i) {
+            float temp = m_performanceCounters->getTemperatureOfBank(i);
+            bank_temps.push_back({temp, i});
+            if (temp > T_mem_max) {
+                T_mem_max = temp;
+            }
+        }
+        m_dtmManager->makeCoordinatedDecision(T_max, T_mem_max);
+        m_dvfs_initialized = true;
+    }
+
+    // --- Step 3: Fine-Grained Stall Balancing (runs every epoch) ---
+    // Start with the current baseline frequencies from the manager
+    std::vector<int> final_frequencies = m_dtmManager->getBaselineFrequencies();
+
+    if(T_max >= (m_dtmManager->getCoreTempLimit())){
+        std::cout << "[DVFSCoreMem] Peak core temp " << T_max << "C exceeds absolute limit , applying Low Power Mode" << std::endl;
+        for(int i = 0; i < m_numberOfCores; i++){
+            final_frequencies[i] = m_minFrequency;
+        }
+        return final_frequencies;
+    }
+
+    if(m_dtmManager->getLastDecision() != CORE) {
+        return final_frequencies; // No stall balancing if CoreDTM wasn't applied this epoch
+    }
+
+    // Determine how many cores to stall
+    int S = get_SB_count(T_max, T_avg, T_P);
+
+    if (S > 0) {
+        std::cout << "[DVFSCoreMem] Applying stall balancing with S=" << S << " at T_max=" << T_max << "C" << std::endl;
+
+        int last_index = m_dtmManager->getLastStallBalancedCore();
+        int new_last_index = last_index;
+
+        for (int i = 1; i <= S; ++i) {
+            int core_to_stall = (last_index + i) % m_numberOfCores;
+
+            // Downgrade frequency by one step, ensuring it doesn't go below min
+            int new_freq = final_frequencies[core_to_stall] - m_frequencyStepSize;
+            if (new_freq < m_minFrequency) {
+                new_freq = m_minFrequency;
+            }
+            final_frequencies[core_to_stall] = new_freq;
+
+            new_last_index = core_to_stall;
+        }
+        m_dtmManager->setLastStallBalancedCore(new_last_index);
+        m_dtmManager->setBaselineFrequencies(final_frequencies);
+    }
+
+    return final_frequencies;
+}
+
+int DVFSCoreMem::get_baseline_frequency(float T_dvfs, float T_P)
+{
+    // m_dvfs_temp_margins: e.g. [4.0, 1.5, 1.0, -1]  (sentinel < 0)
+    // m_dvfs_frequencies: e.g. [3600, 3000, 2400, 1800, ...] (MHz)
+    size_t n_margins = m_dvfs_temp_margins.size();
+    size_t n_freqs = m_dvfs_frequencies.size();
+
+    // Defensive: frequencies must be at least margins + 1
+    if (n_freqs == 0) return 0;
+    if (n_margins + 1 > n_freqs) {
+        // fallback: return highest available or last
+        return m_dvfs_frequencies.back();
+    }
+
+    for (size_t i = 0; i < n_margins; ++i) {
+        float margin = m_dvfs_temp_margins[i];
+        if (margin < 0.0f) break; // sentinel -> stop
+        float threshold = T_P - margin;
+        // If temperature is <= threshold, we're in the safer (higher-frequency) bin
+        if (T_dvfs <= threshold) {
+            return m_dvfs_frequencies[i];
+        }
+    }
+
+    // If temperature exceeded all thresholds, return the last (lowest) frequency
+    return m_dvfs_frequencies[n_margins < n_freqs ? n_margins : (n_freqs - 1)];
+}
+
+int DVFSCoreMem::get_SB_count(float T_max, float T_avg, float T_P)
+{
+    float thermal_slack = T_P - T_max;
+    int S = 0;
+
+    // Determine base stall count based on thermal slack
+    for (size_t i = 0; i < m_sb_temp_thresholds_C.size(); ++i) {
+        std::cout << "[DEBUG][DVFSCoreMem] Thermal slack: " << thermal_slack << "C, Threshold: " << m_sb_temp_thresholds_C[i] << "C" << std::endl;
+        if (thermal_slack < m_sb_temp_thresholds_C[i]) {
+            S = m_sb_stall_counts_S[i];
+        } else {
+            // Stop at the first threshold we don't cross
+            break;
+        }
+    }
+
+    // If it's a localized hotspot, reduce the number of stalls
+    if (S > 0 && (T_max - T_avg) > m_alpha) {
+        S = std::max(0, S - (int)m_beta);
+    }
+
+    return S;
+}
+
+
+// ============================================================================
+// DramCoreMem Implementation
+// ============================================================================
+
+DramCoreMem::DramCoreMem(
+    const PerformanceCounters *performanceCounters,
+    int numberOfBanks,
+    DtmStateManager *dtmManager,
+    const std::vector<float>& tempThresholds_M,
+    const std::vector<int>& channelCounts_L)
+    : m_performanceCounters(performanceCounters)
+    , m_dtmManager(dtmManager)
+    , m_numberOfBanks(numberOfBanks)
+    , m_tempThresholds_M(tempThresholds_M)
+    , m_channelCounts_L(channelCounts_L)
+{}
+
+std::map<int, int> DramCoreMem::getNewBankModes(std::map<int, int> old_bank_modes)
+{
+    // Start with all banks in normal power mode (1)
+    std::map<int, int> new_bank_modes;
+    for (int i = 0; i < m_numberOfBanks; ++i) {
+        new_bank_modes[i] = 1;
+    }
+
+    // --- Step 1: Gather Current Memory Temperatures ---
+    std::vector<std::pair<float, int>> bank_temps; // {temp, bank_id}
+    float T_mem_max = 0.0f;
+    std::cout << "[DEBUG][DramCoreMem] Bank Temperatures: ";
+    for (int i = 0; i < m_numberOfBanks; ++i) {
+        float temp = m_performanceCounters->getTemperatureOfBank(i);
+        bank_temps.push_back({temp, i});
+        if (temp > T_mem_max) {
+            T_mem_max = temp;
+        }
+        std::cout << i << ":" << temp << " ";
+    }
+    std::cout << std::endl;
+
+    // --- Step 1.5: EMERGENCY peak OVERRIDE ---
+    if (T_mem_max >= (m_dtmManager->getCoreTempLimit())) {
+        std::cout << "[DramCoreMem] EMERGENCY: Memory temp " << T_mem_max
+                  << "C exceeds limit! Throttling all banks." << std::endl;
+
+        // Put all banks into Low Power Mode (0)
+        for (int i = 0; i < m_numberOfBanks; ++i) {
+            new_bank_modes[i] = 0;
+        }
+
+        // Log and return immediately, skipping the tiered threshold logic
+        SubsecondTime currentTime = Sim()->getClockSkewMinimizationServer()->getGlobalTime();
+        m_dtmManager->logCurrentState(currentTime, m_dtmManager->getCurrentEpochPeakTemp(), T_mem_max);
+        m_dtmManager->resetCurrentEpochMaxTemps();
+
+        return new_bank_modes;
+    }
+
+    // --- Step 2 & 3: Standard Tiered Memory Throttling ---
+    if(m_dtmManager->getLastDecision() == MEMORY || (T_mem_max >= m_dtmManager->getMemTempLimit())) {
+        float T_M = m_dtmManager->getMemTempLimit(); // Get T_M from the manager
+
+        // Determine Aggressiveness (how many channels to disable)
+        int channels_to_disable = 0;
+        for (size_t i = 0; i < m_tempThresholds_M.size(); ++i) {
+            // Check if peak temp has crossed the absolute threshold (T_M - margin)
+            if (T_mem_max > (T_M - m_tempThresholds_M[i])) {
+                channels_to_disable = m_channelCounts_L[i];
+            }
+        }
+
+        // Select Hottest Channels and Apply LPM (Commented out in favor of Round-Robin LPM)
+        /*
+        if (channels_to_disable > 0) {
+            // Sort banks by temperature in descending order
+            std::sort(bank_temps.rbegin(), bank_temps.rend());
+
+            // Place the L_i hottest banks into low power mode (0)
+            for (int i = 0; i < channels_to_disable; ++i) {
+                int bank_id_to_disable = bank_temps[i].second;
+                new_bank_modes[bank_id_to_disable] = 0;
+            }
+        }
+        */
+
+        // ============================================================================
+        // [Round-Robin LPM for Channels Implementation]
+        // When CoreMemDTM policy is applied to memory (i.e., when memory slack is less
+        // than core slack, or memory critical temperature is reached), throttle memory
+        // channels/banks in a round-robin rotational manner instead of greedily picking
+        // the hottest banks. This evenly distributes thermal reduction and avoids
+        // starving traffic directed to particular banks/channels:
+        // ============================================================================
+        if (channels_to_disable > 0) {
+            int last_channel_idx = m_dtmManager->getLastLpmChannel();
+            int new_last_channel_idx = last_channel_idx;
+            int num_channels_to_disable = std::min(channels_to_disable, m_numberOfBanks);
+
+            for (int i = 1; i <= num_channels_to_disable; ++i) {
+                int channel_to_disable = (last_channel_idx + i) % m_numberOfBanks;
+                new_bank_modes[channel_to_disable] = 0; // Set to Low Power Mode (0)
+                new_last_channel_idx = channel_to_disable;
+            }
+            m_dtmManager->setLastLpmChannel(new_last_channel_idx);
+
+            std::cout << "[DramCoreMem] Applied Round-Robin LPM to " << num_channels_to_disable
+                      << " channels: rotated from " << ((last_channel_idx + 1) % m_numberOfBanks)
+                      << " through " << new_last_channel_idx << std::endl;
+        }
+    }
+
+    // --- Step 4: Log state using current epoch peak temperatures ---
+    SubsecondTime currentTime = Sim()->getClockSkewMinimizationServer()->getGlobalTime();
+    float peakCoreTemp = m_dtmManager->getCurrentEpochPeakTemp();
+
+    m_dtmManager->logCurrentState(currentTime, peakCoreTemp, T_mem_max);
+
+    // Reset current epoch temps after logging (end of epoch)
+    m_dtmManager->resetCurrentEpochMaxTemps();
+
+    return new_bank_modes;
+}
\ No newline at end of file
```

---

## 6. CFS-Lite Runtime Dynamic Scheduler

Dynamic scheduler implementing Completely Fair Scheduling with thermal epoch triggers, thread migration, and DTM policy invocation.

### [`common/scheduler/scheduler_cfs_lite_runtime.h`](file:///home/reze/tools/CoMeT/common/scheduler/scheduler_cfs_lite_runtime.h)

**Changes**: `+187` / `-0` lines  
**Purpose**: Class declaration of SchedulerCFSLiteRuntime with thread affinity, scheduling queues, and thermal tracing.

```diff
diff --git a/common/scheduler/scheduler_cfs_lite_runtime.h b/common/scheduler/scheduler_cfs_lite_runtime.h
new file mode 100644
index 00000000..031a0b66
--- /dev/null
+++ b/common/scheduler/scheduler_cfs_lite_runtime.h
@@ -0,0 +1,187 @@
+#ifndef __SCHEDULER_CFS_LITE_RUNTIME_H
+#define __SCHEDULER_CFS_LITE_RUNTIME_H
+
+#include "scheduler_dynamic.h"
+#include "performance_counters.h"
+#include "policies/dvfspolicy.h"
+#include "policies/drampolicy.h"
+#include "policies/coreMemDTM.h"
+#include "policies/dtmpolicy.h"
+#include "policies/migrationpolicy.h"
+#include "policies/migrationRandom.h"
+#include "stats.h"
+
+#include <fstream>
+#include <deque>
+#include <vector>
+
+class SchedulerCFSLiteRuntime : public SchedulerDynamic
+{
+   public:
+      SchedulerCFSLiteRuntime(ThreadManager *thread_manager);
+      virtual ~SchedulerCFSLiteRuntime();
+
+      virtual core_id_t threadCreate(thread_id_t thread_id);
+      virtual void threadYield(thread_id_t thread_id);
+      virtual bool threadSetAffinity(thread_id_t calling_thread_id, thread_id_t thread_id, size_t cpusetsize, const cpu_set_t *mask);
+      virtual bool threadGetAffinity(thread_id_t thread_id, size_t cpusetsize, cpu_set_t *mask);
+
+      virtual void periodic(SubsecondTime time);
+      virtual void threadStart(thread_id_t thread_id, SubsecondTime time);
+      virtual void threadStall(thread_id_t thread_id, ThreadManager::stall_type_t reason, SubsecondTime time);
+      virtual void threadResume(thread_id_t thread_id, thread_id_t thread_by, SubsecondTime time);
+      virtual void threadExit(thread_id_t thread_id, SubsecondTime time);
+
+   private:
+   std::ofstream m_sched_trace;
+      std::ofstream m_scheduler_thread_mapping_trace; // scheduler thread mapping trace
+      std::ofstream m_scheduler_thread_weight_trace; // scheduler thread weight trace
+      std::ofstream m_scheduler_instruction_trace; // scheduler instruction count trace
+      std::ofstream m_mtcm_log_trace; // MTCM temperature prediction trace
+
+      class ThreadInfo
+      {
+         public:
+            ThreadInfo();
+
+            void clearAffinity();
+            void addAffinity(core_id_t core_id);
+            void setAffinitySingle(core_id_t core_id);
+            bool hasAffinity(core_id_t core_id) const;
+            bool hasAffinity() const;
+            bool hasExplicitAffinity() const;
+            void setExplicitAffinity();
+
+            void setCoreRunning(core_id_t core_id);
+            core_id_t getCoreRunning() const;
+            bool isRunning() const;
+
+            void setPriority(int priority);
+            int getPriority() const;
+            void setWeight(double weight);
+            double getWeight() const;
+
+            void setVruntime(double vruntime);
+            double getVruntime() const;
+            void addVruntime(double delta);
+
+            void setLastScheduledIn(SubsecondTime time);
+            void setLastScheduledOut(SubsecondTime time);
+            SubsecondTime getLastScheduledIn() const;
+            SubsecondTime getLastScheduledOut() const;
+
+         private:
+            bool m_has_affinity;
+            bool m_explicit_affinity;
+            std::vector<bool> m_core_affinity;
+            core_id_t m_core_running;
+            int m_priority;
+            double m_weight;
+            double m_vruntime;
+            SubsecondTime m_last_scheduled_in;
+            SubsecondTime m_last_scheduled_out;
+      };
+
+      // Configuration
+      SubsecondTime m_target_latency;
+      SubsecondTime m_min_granularity;
+      String m_priority_mode;
+      int m_default_priority;
+      std::vector<int> m_per_task_priorities;
+      std::vector<bool> m_core_mask;
+
+      bool m_dtm_enable_migration;
+      bool m_dtm_enable_yield;
+
+      // Internal load-balance migration (independent of DTM)  [from file 2]
+      bool m_lb_enable;
+      SubsecondTime m_lb_epoch;
+      UInt64 m_lb_imbalance_threshold;
+      UInt64 m_lb_max_migrations_per_epoch;
+
+      // DTM/DVFS state
+      PerformanceCounters *m_performance_counters;
+      DVFSPolicy *m_dvfs_policy;
+      DramPolicy *m_dram_policy;
+      DtmPolicy  *m_dtm_policy;    ///< Pluggable thermal management policy (nullptr = off)  [from file 1]
+       MigrationPolicy *m_migration_policy;
+      SubsecondTime m_dtm_epoch;
+      SubsecondTime m_dvfs_epoch;
+      SubsecondTime m_dram_epoch;
+
+      // Scheduler state
+      SubsecondTime m_last_periodic;
+      std::vector<ThreadInfo> m_thread_info;
+      std::vector<thread_id_t> m_core_thread_running;
+      std::vector<UInt64> m_last_instruction_count;
+      std::vector<double> m_slice_left;          ///< Remaining time-slice in runtime timesteps (ns)
+      std::vector<std::deque<thread_id_t> > m_core_runqueues;
+      std::vector<core_id_t> m_thread_home_core;
+
+      // Stats wrappers
+      std::vector<UInt64> m_stat_running_thread;
+      std::vector<UInt64> m_stat_running_weight;
+      std::vector<UInt64> m_stat_dtm_action;
+      std::deque<UInt64> m_stat_thread_weight;  ///< [thread_id] = CFS weight, set once at threadCreate.
+      SubsecondTime m_last_lb;                   ///< Timestamp of last load-balance pass  [from file 2]
+      SubsecondTime m_last_dtm;                  ///< Timestamp of last DTM pass
+      SubsecondTime m_last_dvfs_exec;            ///< Timestamp of last DVFS execution
+      SubsecondTime m_last_dram_exec;            ///< Timestamp of last DRAM policy execution
+
+      // Debug logging state
+      bool m_debug_logs_enabled;
+      SubsecondTime m_debug_log_period;
+      SubsecondTime m_last_debug_log;
+        // Custom MTCM logging state
+      UInt64 m_mtcm_epoch_count;
+      // Core helpers
+      void threadSetInitialAffinity(thread_id_t thread_id);
+      void ensureThreadInfoSize(thread_id_t thread_id);
+      core_id_t pickHomeCoreForThread(thread_id_t thread_id) const;
+      core_id_t ensureHomeCore(thread_id_t thread_id);
+      bool removeThreadFromRunqueue(core_id_t core_id, thread_id_t thread_id);
+      void enqueueThreadOnHomeCore(thread_id_t thread_id);
+      bool hasRunnablePinnedThread(core_id_t core_id) const;
+
+      // Load-balance helpers  [from file 2]
+      UInt64 getCoreLoad(core_id_t core_id) const;
+      thread_id_t pickMigrationCandidate(core_id_t from_core, core_id_t to_core) const;
+
+      // Priority / scheduling helpers
+      int getThreadPriority(thread_id_t thread_id) const;
+      double priorityToWeight(int priority) const;
+      double computeTimeSlice(thread_id_t thread_id) const;  ///< Returns slice in runtime timesteps (ns)
+
+      // Logging / statistics
+      void logCoreAssignments(const char *reason, SubsecondTime time, bool force = false);
+      UInt64 countRunnableThreads() const;
+      UInt64 countRunningThreads() const;
+
+      void logTraceToFile(SubsecondTime time, const char *event, core_id_t core, thread_id_t thread, int current, int next, const char *reason);
+      void dumpSchedulerStats(SubsecondTime time); // Matrix style layout multi-file trace engine
+      void logMTCMPredictions(SubsecondTime time); // MTCM prediction logging
+
+      // Scheduling core
+      void updateRunningVruntime(SubsecondTime now);
+      void rescheduleCore(SubsecondTime time, core_id_t core_id, bool force_reschedule);
+      thread_id_t pickNextThread(core_id_t core_id, SubsecondTime time) const;
+      void unscheduleThread(thread_id_t thread_id, SubsecondTime time);
+
+      // Migration / thermal management
+      void migrateThread(thread_id_t thread_id, core_id_t to_core, SubsecondTime time);
+      void handleLoadBalance(SubsecondTime time);   ///< CFS-internal load balancer  [from file 2]
+      void handleDTM(SubsecondTime time);           ///< Thermal management policy dispatch  [from file 1]
+
+      // Policy initialisation and execution
+      void initDVFSPolicy(const String &logic);
+      void executeDVFSPolicy();
+      void initDramPolicy(const String &logic);
+      void executeDramPolicy();
+      void initDtmPolicy(const String &logic);      ///< [from file 1]
+      void setCoreFrequency(int core_id, int frequency);
+      void setMemBankMode(int bank_id, int mode);
+      void initMigrationPolicy(const String &logic);
+      void executeMigrationPolicy(SubsecondTime time);
+};
+
+#endif // __SCHEDULER_CFS_LITE_RUNTIME_H
```

### [`common/scheduler/scheduler_cfs_lite_runtime.cc`](file:///home/reze/tools/CoMeT/common/scheduler/scheduler_cfs_lite_runtime.cc)

**Changes**: `+1782` / `-0` lines  
**Purpose**: Implementation of dynamic CFS scheduling, parsing CoreMemDTM configuration knobs, and executing DTM decisions.

```diff
diff --git a/common/scheduler/scheduler_cfs_lite_runtime.cc b/common/scheduler/scheduler_cfs_lite_runtime.cc
new file mode 100644
index 00000000..de9e7ebe
--- /dev/null
+++ b/common/scheduler/scheduler_cfs_lite_runtime.cc
@@ -0,0 +1,1782 @@
+#include "scheduler_cfs_lite_runtime.h"
+#include "policies/dtmAdaptive.h"
+#include "policies/nnCoreMemDTM.h"
+#include "config.hpp"
+#include "core_manager.h"
+#include "magic_server.h"
+#include "performance_model.h"
+#include "simulator.h"
+#include "thread.h"
+
+#include <algorithm>
+#include <cmath>
+#include <iostream>
+#include <limits>
+#include <sstream>
+#include <fstream>
+#include <iomanip>
+
+namespace {
+
+static bool shouldRunPolicyByElapsed(SubsecondTime now, SubsecondTime epoch,
+                                     SubsecondTime last_exec) {
+  if (epoch == SubsecondTime::Zero())
+    return false;
+
+  if (last_exec == SubsecondTime::Zero())
+    return true;
+
+  return (now - last_exec) >= epoch;
+}
+
+static String resolveTracePath(const String &path) {
+  if (path.empty() || path[0] == '/')
+    return path;
+
+  return Sim()->getConfig()->formatOutputFileName(path);
+}
+
+} // namespace
+
+// =============================================================================
+// ThreadInfo implementation
+// =============================================================================
+
+SchedulerCFSLiteRuntime::ThreadInfo::ThreadInfo()
+    : m_has_affinity(false), m_explicit_affinity(false),
+      m_core_affinity(Sim()->getConfig()->getApplicationCores(), false),
+      m_core_running(INVALID_CORE_ID), m_priority(0), m_weight(1024.0),
+      m_vruntime(0.0), m_last_scheduled_in(SubsecondTime::Zero()),
+      m_last_scheduled_out(SubsecondTime::Zero()) {}
+
+void SchedulerCFSLiteRuntime::ThreadInfo::clearAffinity() {
+  for (auto it = m_core_affinity.begin(); it != m_core_affinity.end(); ++it)
+    *it = false;
+  m_has_affinity = false;
+}
+
+void SchedulerCFSLiteRuntime::ThreadInfo::addAffinity(core_id_t core_id) {
+  m_core_affinity[core_id] = true;
+  m_has_affinity = true;
+}
+
+void SchedulerCFSLiteRuntime::ThreadInfo::setAffinitySingle(core_id_t core_id) {
+  clearAffinity();
+  addAffinity(core_id);
+}
+
+bool SchedulerCFSLiteRuntime::ThreadInfo::hasAffinity(core_id_t core_id) const {
+  return m_core_affinity[core_id];
+}
+bool SchedulerCFSLiteRuntime::ThreadInfo::hasAffinity() const {
+  return m_has_affinity;
+}
+bool SchedulerCFSLiteRuntime::ThreadInfo::hasExplicitAffinity() const {
+  return m_explicit_affinity;
+}
+void SchedulerCFSLiteRuntime::ThreadInfo::setExplicitAffinity() {
+  m_explicit_affinity = true;
+}
+
+void SchedulerCFSLiteRuntime::ThreadInfo::setCoreRunning(core_id_t core_id) {
+  m_core_running = core_id;
+}
+core_id_t SchedulerCFSLiteRuntime::ThreadInfo::getCoreRunning() const {
+  return m_core_running;
+}
+bool SchedulerCFSLiteRuntime::ThreadInfo::isRunning() const {
+  return m_core_running != INVALID_CORE_ID;
+}
+
+void SchedulerCFSLiteRuntime::ThreadInfo::setPriority(int priority) {
+  m_priority = priority;
+}
+int SchedulerCFSLiteRuntime::ThreadInfo::getPriority() const { return m_priority; }
+void SchedulerCFSLiteRuntime::ThreadInfo::setWeight(double weight) {
+  m_weight = weight;
+}
+double SchedulerCFSLiteRuntime::ThreadInfo::getWeight() const { return m_weight; }
+
+void SchedulerCFSLiteRuntime::ThreadInfo::setVruntime(double vruntime) {
+  m_vruntime = vruntime;
+}
+double SchedulerCFSLiteRuntime::ThreadInfo::getVruntime() const { return m_vruntime; }
+void SchedulerCFSLiteRuntime::ThreadInfo::addVruntime(double delta) {
+  m_vruntime += delta;
+}
+
+void SchedulerCFSLiteRuntime::ThreadInfo::setLastScheduledIn(SubsecondTime time) {
+  m_last_scheduled_in = time;
+}
+void SchedulerCFSLiteRuntime::ThreadInfo::setLastScheduledOut(SubsecondTime time) {
+  m_last_scheduled_out = time;
+}
+SubsecondTime SchedulerCFSLiteRuntime::ThreadInfo::getLastScheduledIn() const {
+  return m_last_scheduled_in;
+}
+SubsecondTime SchedulerCFSLiteRuntime::ThreadInfo::getLastScheduledOut() const {
+  return m_last_scheduled_out;
+}
+
+// =============================================================================
+// SchedulerCFSLiteRuntime constructor / destructor
+// =============================================================================
+
+SchedulerCFSLiteRuntime::SchedulerCFSLiteRuntime(ThreadManager *thread_manager)
+    : SchedulerDynamic(thread_manager),
+      m_target_latency(SubsecondTime::NS(
+          Sim()->getCfg()->getInt("scheduler/cfs_lite_runtime/target_latency"))),
+      m_min_granularity(SubsecondTime::NS(
+          Sim()->getCfg()->getInt("scheduler/cfs_lite_runtime/min_granularity"))),
+      m_priority_mode(
+          Sim()->getCfg()->getString("scheduler/cfs_lite_runtime/priority_mode")),
+      m_default_priority(
+          Sim()->getCfg()->getInt("scheduler/cfs_lite_runtime/default_priority")),
+      m_dtm_enable_migration(
+          Sim()->getCfg()->getBool("scheduler/cfs_lite_runtime/dtm/enable_migration")),
+      m_dtm_enable_yield(
+          Sim()->getCfg()->getBool("scheduler/cfs_lite_runtime/dtm/enable_yield"))
+      // Load-balancer parameters (from file 2)
+      ,
+      m_lb_enable(
+          Sim()->getCfg()->getBool("scheduler/cfs_lite_runtime/load_balance/enable")),
+      m_lb_epoch(SubsecondTime::NS(
+          Sim()->getCfg()->getInt("scheduler/cfs_lite_runtime/load_balance/epoch"))),
+      m_lb_imbalance_threshold((UInt64)std::max<SInt64>(
+          0, Sim()->getCfg()->getInt(
+                 "scheduler/cfs_lite_runtime/load_balance/imbalance_threshold"))),
+      m_lb_max_migrations_per_epoch((UInt64)std::max<SInt64>(
+          0, Sim()->getCfg()->getInt(
+                 "scheduler/cfs_lite_runtime/load_balance/max_migrations_per_epoch"))),
+      m_performance_counters(nullptr), m_dvfs_policy(nullptr),
+      m_dram_policy(nullptr), m_dtm_policy(nullptr),
+      m_dtm_epoch(SubsecondTime::NS(
+          Sim()->getCfg()->getInt("scheduler/cfs_lite_runtime/dtm/epoch"))),
+      m_dvfs_epoch(SubsecondTime::NS(
+          Sim()->getCfg()->getInt("scheduler/cfs_lite_runtime/dvfs/dvfs_epoch"))),
+      m_dram_epoch(SubsecondTime::NS(
+          Sim()->getCfg()->getInt("scheduler/cfs_lite_runtime/dram/dram_epoch"))),
+      m_last_periodic(SubsecondTime::Zero()),
+      m_core_thread_running(Sim()->getConfig()->getApplicationCores(),
+                            INVALID_THREAD_ID),
+      m_slice_left(Sim()->getConfig()->getApplicationCores(), 0.0),
+      m_core_runqueues(Sim()->getConfig()->getApplicationCores()),
+      m_last_lb(SubsecondTime::Zero()), m_last_dtm(SubsecondTime::Zero()),
+      m_last_dvfs_exec(SubsecondTime::Zero()),
+      m_last_dram_exec(SubsecondTime::Zero()), m_debug_logs_enabled(true),
+      m_debug_log_period(SubsecondTime::NS(1000000)),
+      m_last_debug_log(SubsecondTime::Zero())
+      {
+  m_core_mask.resize(Sim()->getConfig()->getApplicationCores());
+  for (core_id_t core_id = 0;
+       core_id < (core_id_t)Sim()->getConfig()->getApplicationCores();
+       core_id++)
+    m_core_mask[core_id] = Sim()->getCfg()->getBoolArray("scheduler/cfs_lite_runtime/core_mask", core_id);
+
+  String priorities_cfg = Sim()->getCfg()->getString("scheduler/cfs_lite_runtime/per_task_priorities");
+  std::stringstream ss(priorities_cfg.c_str());
+  String token;
+  while (std::getline(ss, token, ',')) {
+    m_per_task_priorities.push_back(atoi(token.c_str()));
+  }
+      // Layout Setup: Configure aligned column parameters for post-processing scripts
+  auto setupTraceHeader = [&](std::ofstream &stream, const String &filename) {
+    String file_path = Sim()->getConfig()->formatOutputFileName(filename);
+    stream.open(file_path.c_str(), std::ios::out | std::ios::trunc);
+    if (stream.is_open()) {
+      stream << std::left << std::setw(16) << "time_ns";
+      int num_cores = Sim()->getConfig()->getApplicationCores();
+      for (int i = 0; i < num_cores; ++i) {
+        std::stringstream c_ss;
+        c_ss << "C_" << i;
+        stream << std::right << std::setw(12) << c_ss.str();
+      }
+      stream << "\n";
+    }
+  };
+  // Track baseline counts per core
+  m_last_instruction_count.resize(Sim()->getConfig()->getApplicationCores(), 0);
+
+  // Remove old scheduler_trace.log file logging
+  m_sched_trace.setstate(std::ios::failbit);
+
+  // =============================================================================
+  // Setup scheduler_thread_mapping.trace with per-core thread mapping
+  // =============================================================================
+  String mapping_trace_file = Sim()->getConfig()->formatOutputFileName("scheduler_thread_mapping.trace");
+  m_scheduler_thread_mapping_trace.open(mapping_trace_file.c_str(), std::ios::out | std::ios::trunc);
+  if (!m_scheduler_thread_mapping_trace.is_open()) {
+    std::cerr << "[CFS-Lite-Runtime] Failed to open scheduler_thread_mapping.trace" << std::endl;
+  } else {
+    int num_cores = Sim()->getConfig()->getApplicationCores();
+    m_scheduler_thread_mapping_trace << "time_ns";
+    for (int i = 0; i < num_cores; ++i) {
+      m_scheduler_thread_mapping_trace << "\tC_" << i;
+    }
+    m_scheduler_thread_mapping_trace << "\n";
+  }
+
+  // =============================================================================
+  // Setup scheduler_instruction.trace with instruction count delta at scheduler call time
+  // =============================================================================
+  String instruction_file = Sim()->getConfig()->formatOutputFileName("scheduler_instruction.trace");
+  m_scheduler_instruction_trace.open(instruction_file.c_str(), std::ios::out | std::ios::trunc);
+  if (!m_scheduler_instruction_trace.is_open()) {
+    std::cerr << "[CFS-Lite-Runtime] Failed to open scheduler_instruction.trace" << std::endl;
+  } else {
+    int num_cores = Sim()->getConfig()->getApplicationCores();
+    m_scheduler_instruction_trace << "time_ns";
+    for (int i = 0; i < num_cores; ++i) {
+      m_scheduler_instruction_trace << "\tC_" << i;
+    }
+    m_scheduler_instruction_trace << "\n";
+  }
+
+  // =============================================================================
+  // Setup scheduler_thread_weight.trace with matrix header formatting
+  // =============================================================================
+  String weight_file = Sim()->getConfig()->formatOutputFileName("scheduler_thread_weight.trace");
+  m_scheduler_thread_weight_trace.open(weight_file.c_str(), std::ios::out | std::ios::trunc);
+  if (!m_scheduler_thread_weight_trace.is_open()) {
+    std::cerr << "[CFS-Lite-Runtime] Failed to open scheduler_thread_weight.trace" << std::endl;
+  } else {
+    int num_cores = Sim()->getConfig()->getApplicationCores();
+    m_scheduler_thread_weight_trace << "time_ns";
+    for (int i = 0; i < num_cores; ++i) {
+      if (i < 10)
+        m_scheduler_thread_weight_trace << "\tC_0" << i;
+      else
+        m_scheduler_thread_weight_trace << "\tC_" << i;
+    }
+    m_scheduler_thread_weight_trace << "\n";
+  }
+
+  // Initialize DTM/DVFS policies for cfs_lite_runtime
+  // Initialize DTM/DVFS policies for cfs_lite_runtime
+  const String inst_power_path = resolveTracePath(Sim()->getCfg()->getString(
+      "hotspot/log_files/combined_instpower_trace_file"));
+  const String inst_temp_path = resolveTracePath(Sim()->getCfg()->getString(
+      "hotspot/log_files/combined_insttemperature_trace_file"));
+  const String inst_cpi_path = resolveTracePath("InstantaneousCPIStack.log");
+  const String inst_rvalue_path = resolveTracePath(
+      Sim()->getCfg()->getString("reliability/log_files/instant_trace_file"));
+  const String inst_vdd_path = resolveTracePath("InstantVdd.log");
+  const String inst_delta_vth_path = resolveTracePath(
+      Sim()->getCfg()->getString("reliability/log_files/delta_v_file"));
+
+  m_performance_counters = new PerformanceCounters(
+      inst_power_path.c_str(), inst_temp_path.c_str(), inst_cpi_path.c_str(),
+      inst_rvalue_path.c_str(), inst_vdd_path.c_str(),
+      inst_delta_vth_path.c_str());
+
+  initDVFSPolicy(Sim()->getCfg()->getString("scheduler/cfs_lite_runtime/dvfs/logic"));
+  initDramPolicy(Sim()->getCfg()->getString("scheduler/cfs_lite_runtime/dram/dtm"));
+  initDtmPolicy(Sim()->getCfg()->getString("scheduler/cfs_lite_runtime/dtm/logic"));
+
+  // Register per-core telemetry stats for Python observability and
+  // compute_metrics.py
+  int num_cores = Sim()->getConfig()->getApplicationCores();
+  m_stat_running_thread.resize(num_cores, (UInt64)-1);
+  m_stat_running_weight.resize(num_cores, 0);
+  m_stat_dtm_action.resize(num_cores, 0);
+
+  for (int core = 0; core < num_cores; ++core) {
+    registerStatsMetric("scheduler", core, "running_thread",
+                        &m_stat_running_thread[core]);
+    registerStatsMetric("scheduler", core, "running_weight",
+                        &m_stat_running_weight[core]);
+    registerStatsMetric("scheduler", core, "dtm_action",
+                        &m_stat_dtm_action[core]);
+  }
+
+  std::cout << "[CFS-Lite-Runtime] initialized (cores="
+            << Sim()->getConfig()->getApplicationCores()
+            << ", target_latency_ns="
+            << (unsigned long long)m_target_latency.getNS()
+            << ", min_granularity_ns="
+            << (unsigned long long)m_min_granularity.getNS()
+            << ", priority_mode=" << m_priority_mode
+            << ", lb_enable=" << (m_lb_enable ? "true" : "false")
+            << ", lb_epoch_ns=" << (unsigned long long)m_lb_epoch.getNS()
+            << ", dtm_epoch_ns=" << (unsigned long long)m_dtm_epoch.getNS()
+            << ")" << std::endl;
+}
+
+SchedulerCFSLiteRuntime::~SchedulerCFSLiteRuntime() {
+  if (m_dvfs_policy) delete m_dvfs_policy;
+  if (m_dram_policy) delete m_dram_policy;
+  if (m_dtm_policy) delete m_dtm_policy;
+  if (m_performance_counters) delete m_performance_counters;
+
+  // Guarantee sequential stream buffer flushes before teardown closures
+  if (m_sched_trace.is_open()) m_sched_trace.close();
+  if (m_scheduler_thread_mapping_trace.is_open()) { m_scheduler_thread_mapping_trace.flush(); m_scheduler_thread_mapping_trace.close(); }
+  if (m_scheduler_thread_weight_trace.is_open())  { m_scheduler_thread_weight_trace.flush();  m_scheduler_thread_weight_trace.close(); }
+  if (m_scheduler_instruction_trace.is_open())    { m_scheduler_instruction_trace.flush();    m_scheduler_instruction_trace.close(); }
+  if (m_mtcm_log_trace.is_open()) m_mtcm_log_trace.close();
+}
+
+// =============================================================================
+// Trace File Logging Core Helper
+// =============================================================================
+void SchedulerCFSLiteRuntime::logTraceToFile(SubsecondTime time, const char *event, core_id_t core,
+                                      thread_id_t thread, int current, int next, const char *reason) {
+}
+
+// =============================================================================
+// Unified Scheduler Statistics Trace Dumping (Perfect Synchronized Matrix)
+// =============================================================================
+void SchedulerCFSLiteRuntime::dumpSchedulerStats(SubsecondTime time) {
+  if (!m_scheduler_thread_mapping_trace.is_open() ||
+      !m_scheduler_thread_weight_trace.is_open() ||
+      !m_scheduler_instruction_trace.is_open())
+    return;
+
+  int num_cores = Sim()->getConfig()->getApplicationCores();
+
+  // Step 1: Force exactly matching row timestamp base tags concurrently
+  unsigned long long timestamp_ns = (unsigned long long)time.getNS();
+  m_scheduler_thread_mapping_trace << timestamp_ns;
+  m_scheduler_instruction_trace    << timestamp_ns;
+  m_scheduler_thread_weight_trace   << timestamp_ns;
+
+  // Step 2: Loop side-by-side columns down across all application cores
+  for (int core_id = 0; core_id < num_cores; core_id++) {
+    thread_id_t tid = m_core_thread_running[core_id];
+
+    // ── Mapping ──
+    m_scheduler_thread_mapping_trace << "\t"
+        << (tid == INVALID_THREAD_ID ? -1 : (int)tid);
+
+    // ── Instruction Delta (Matches Barrier style metrics) ──
+    UInt64 delta_icount = 0;
+    Core *core = Sim()->getCoreManager()->getCoreFromID(core_id);
+    if (core && core->getPerformanceModel()) {
+        UInt64 current_icount = core->getPerformanceModel()->getInstructionCount();
+        delta_icount = current_icount - m_last_instruction_count[core_id];
+        m_last_instruction_count[core_id] = current_icount;
+    }
+    m_scheduler_instruction_trace << "\t" << delta_icount;
+
+    // ── Weight ──
+    UInt64 weight = 1024;
+    if (tid != INVALID_THREAD_ID &&
+        tid < (thread_id_t)m_thread_info.size()) {
+        weight = m_thread_info[tid].getWeight();
+        if (!weight)
+            weight = 1024;
+    }
+    m_scheduler_thread_weight_trace << "\t" << weight;
+  }
+
+  // Step 3: Atomic row terminations
+  m_scheduler_thread_mapping_trace << "\n";
+  m_scheduler_instruction_trace     << "\n";
+  m_scheduler_thread_weight_trace    << "\n";
+
+  // Optional Performance Safeguard: Keep explicit flushes down here if tracking
+  // lines mid-run during severe simulator crash testing.
+}
+// =============================================================================
+// Thread-info book-keeping helpers
+// =============================================================================
+
+void SchedulerCFSLiteRuntime::ensureThreadInfoSize(thread_id_t thread_id) {
+  if (m_thread_info.size() <= (size_t)thread_id)
+    m_thread_info.resize(thread_id + 16);
+
+  if (m_thread_home_core.size() <= (size_t)thread_id)
+    m_thread_home_core.resize(thread_id + 16, INVALID_CORE_ID);
+
+  if (m_stat_thread_weight.size() <= (size_t)thread_id)
+    m_stat_thread_weight.resize(thread_id + 16, 0);
+}
+
+core_id_t SchedulerCFSLiteRuntime::pickHomeCoreForThread(thread_id_t thread_id) const {
+  core_id_t best_core = INVALID_CORE_ID;
+  UInt64 best_load = (UInt64)-1;
+
+  for (core_id_t core_id = 0; core_id < (core_id_t)m_core_thread_running.size();
+       ++core_id) {
+    if (!m_thread_info[thread_id].hasAffinity(core_id))
+      continue;
+
+    UInt64 load = (UInt64)m_core_runqueues[core_id].size();
+    if (m_core_thread_running[core_id] != INVALID_THREAD_ID)
+      ++load;
+
+    if (load < best_load) {
+      best_load = load;
+      best_core = core_id;
+    }
+  }
+
+  return best_core;
+}
+
+core_id_t SchedulerCFSLiteRuntime::ensureHomeCore(thread_id_t thread_id) {
+  ensureThreadInfoSize(thread_id);
+
+  core_id_t home = m_thread_home_core[thread_id];
+  if (home != INVALID_CORE_ID &&
+      home < (core_id_t)m_core_thread_running.size() &&
+      m_thread_info[thread_id].hasAffinity(home))
+    return home;
+
+  home = pickHomeCoreForThread(thread_id);
+  m_thread_home_core[thread_id] = home;
+
+  if (home != INVALID_CORE_ID) {
+    std::cout << "[CFS-Lite-Runtime] pin t" << (unsigned long long)thread_id << " -> c"
+              << (unsigned long long)home << std::endl;
+  }
+
+  return home;
+}
+
+// =============================================================================
+// Run-queue helpers
+// =============================================================================
+
+bool SchedulerCFSLiteRuntime::removeThreadFromRunqueue(core_id_t core_id,
+                                                thread_id_t thread_id) {
+  if (core_id == INVALID_CORE_ID ||
+      core_id >= (core_id_t)m_core_runqueues.size())
+    return false;
+
+  std::deque<thread_id_t> &rq = m_core_runqueues[core_id];
+   for (auto it = rq.begin(); it != rq.end(); ++it) {
+    if (*it == thread_id) {
+      rq.erase(it);
+      return true;
+    }
+  }
+
+  return false;
+}
+
+void SchedulerCFSLiteRuntime::enqueueThreadOnHomeCore(thread_id_t thread_id) {
+  core_id_t home = ensureHomeCore(thread_id);
+  if (home == INVALID_CORE_ID)
+    return;
+
+  // Remove first (dedup), then re-append to tail.
+  removeThreadFromRunqueue(home, thread_id);
+  m_core_runqueues[home].push_back(thread_id);
+}
+
+bool SchedulerCFSLiteRuntime::hasRunnablePinnedThread(core_id_t core_id) const {
+  if (core_id >= (core_id_t)m_core_runqueues.size())
+    return false;
+
+  const std::deque<thread_id_t> &rq = m_core_runqueues[core_id];
+  for (auto it = rq.begin(); it != rq.end();
+       ++it) {
+    thread_id_t tid = *it;
+    if (tid >= 0 && tid < (thread_id_t)m_threads_runnable.size() &&
+        m_threads_runnable[tid])
+      return true;
+  }
+
+  return false;
+}
+
+// =============================================================================
+// Load-balance helpers (from file 2)
+// =============================================================================
+
+/**
+ * getCoreLoad
+ * Returns the total number of threads assigned to a core (running + queued).
+ */
+UInt64 SchedulerCFSLiteRuntime::getCoreLoad(core_id_t core_id) const {
+  if (core_id >= (core_id_t)m_core_runqueues.size())
+    return 0;
+
+  UInt64 load = (UInt64)m_core_runqueues[core_id].size();
+  if (core_id < (core_id_t)m_core_thread_running.size() &&
+      m_core_thread_running[core_id] != INVALID_THREAD_ID)
+    ++load;
+
+  return load;
+}
+
+/**
+ * pickMigrationCandidate
+ * From the run-queue of `from_core`, returns the queued (not currently running)
+ * thread with the highest vruntime that is also allowed to run on `to_core`.
+ * Picking the highest-vruntime thread is intentional: it is the one that has
+ * already received the most CPU time and will incur the smallest fairness
+ * disruption if moved to a different queue.
+ */
+thread_id_t SchedulerCFSLiteRuntime::pickMigrationCandidate(core_id_t from_core,
+                                                     core_id_t to_core) const {
+  if (from_core >= (core_id_t)m_core_runqueues.size() ||
+      to_core >= (core_id_t)m_core_thread_running.size())
+    return INVALID_THREAD_ID;
+
+  thread_id_t best = INVALID_THREAD_ID;
+  double best_vruntime = -1.0;
+
+  const std::deque<thread_id_t> &rq = m_core_runqueues[from_core];
+  for (auto it = rq.begin(); it != rq.end();
+       ++it) {
+    thread_id_t tid = *it;
+
+    if (tid < 0 || tid >= (thread_id_t)m_thread_info.size())
+      continue;
+
+    if (tid >= (thread_id_t)m_threads_runnable.size() ||
+        !m_threads_runnable[tid])
+      continue;
+
+    // Do not move a thread that is actively running somewhere.
+    if (m_thread_info[tid].isRunning())
+      continue;
+
+    if (!m_thread_info[tid].hasAffinity(to_core))
+      continue;
+
+    double vruntime = m_thread_info[tid].getVruntime();
+    if (best == INVALID_THREAD_ID || vruntime > best_vruntime) {
+      best = tid;
+      best_vruntime = vruntime;
+    }
+  }
+
+  return best;
+}
+
+// =============================================================================
+// Statistics helpers
+// =============================================================================
+
+UInt64 SchedulerCFSLiteRuntime::countRunnableThreads() const {
+  UInt64 runnable = 0;
+  for (thread_id_t tid = 0; tid < (thread_id_t)m_threads_runnable.size(); ++tid)
+    if (m_threads_runnable[tid])
+      ++runnable;
+  return runnable;
+}
+
+UInt64 SchedulerCFSLiteRuntime::countRunningThreads() const {
+  UInt64 running = 0;
+  for (core_id_t core_id = 0; core_id < (core_id_t)m_core_thread_running.size();
+       ++core_id)
+    if (m_core_thread_running[core_id] != INVALID_THREAD_ID)
+      ++running;
+  return running;
+}
+
+// =============================================================================
+// Debug logging
+// =============================================================================
+
+void SchedulerCFSLiteRuntime::logCoreAssignments(const char *reason,
+                                          SubsecondTime time, bool force) {
+  if (!m_debug_logs_enabled)
+    return;
+
+  if (!force && (time - m_last_debug_log) < m_debug_log_period)
+    return;
+
+  // std::ostringstream oss;
+  // oss << "[CFS-Lite-Runtime] map reason=" << reason << " t=" << time.getNS() << "ns"
+  //     << " runnable=" << countRunnableThreads()
+  //     << " running=" << countRunningThreads() << " mapping:";
+
+  for (core_id_t core_id = 0; core_id < (core_id_t)m_core_thread_running.size();
+       ++core_id) {
+    thread_id_t tid = m_core_thread_running[core_id];
+    // if (tid == INVALID_THREAD_ID)
+    //   oss << " c" << core_id << "=idle";
+    // else
+    //   oss << " c" << core_id << "=t" << tid;
+  }
+
+  // std::cout << oss.str() << std::endl;
+  m_last_debug_log = time;
+}
+
+// =============================================================================
+// Priority / weight helpers
+// =============================================================================
+
+int SchedulerCFSLiteRuntime::getThreadPriority(thread_id_t thread_id) const {
+  if (m_priority_mode == "off")
+    return 0;
+
+  if (m_priority_mode == "per_task") {
+    Thread *th = Sim()->getThreadManager()->getThreadFromID(thread_id);
+    if (th) {
+      app_id_t app_id = th->getAppId();
+      if (!m_per_task_priorities.empty()) {
+        size_t idx = std::min((size_t)app_id, m_per_task_priorities.size() - 1);
+        return m_per_task_priorities[idx];
+      }
+    }
+  }
+  return m_default_priority;
+}
+
+double SchedulerCFSLiteRuntime::priorityToWeight(int priority) const {
+  // CFS-like approximation using nice-like range [-20, 19]
+  int clamped = std::max(-20, std::min(19, priority));
+  return 1024.0 * std::pow(2, -clamped);
+}
+
+// =============================================================================
+// Time-slice computation  (runtime timesteps)
+// =============================================================================
+
+/**
+ * computeTimeSlice
+ * Returns the time-slice for `thread_id` expressed in runtime timesteps
+ * (nanoseconds) so periodic() can compare against elapsed simulation time
+ * directly.
+ *
+ * Formula (same proportional CFS logic as before):
+ *   slice_runtime_ns = target_latency_ns * (thread_weight / total_weight)
+ * clamped to at least min_granularity_ns.
+ */
+double SchedulerCFSLiteRuntime::computeTimeSlice(thread_id_t thread_id) const {
+  double total_weight = 0.0;
+  for (thread_id_t tid = 0; tid < (thread_id_t)m_threads_runnable.size();
+       ++tid) {
+    if (tid < (thread_id_t)m_thread_info.size() && m_threads_runnable[tid])
+      total_weight += m_thread_info[tid].getWeight();
+  }
+
+
+  if (total_weight <= 0.0)
+     return (double)m_target_latency.getNS();
+
+
+  double thread_share = m_target_latency.getNS() *
+                        (m_thread_info[thread_id].getWeight() / total_weight);
+  double slice_ns = std::max((double)m_min_granularity.getNS(), thread_share);
+  return slice_ns;
+}
+
+// =============================================================================
+// Affinity management
+// =============================================================================
+
+void SchedulerCFSLiteRuntime::threadSetInitialAffinity(thread_id_t thread_id) {
+  m_thread_info[thread_id].clearAffinity();
+  for (core_id_t core_id = 0;
+       core_id < (core_id_t)Sim()->getConfig()->getApplicationCores();
+       ++core_id) {
+    if (m_core_mask[core_id])
+      m_thread_info[thread_id].addAffinity(core_id);
+  }
+}
+
+// =============================================================================
+// DVFS policy
+// =============================================================================
+
+void SchedulerCFSLiteRuntime::setCoreFrequency(int core_id, int frequency) {
+  Sim()->getMagicServer()->setFrequency(core_id, frequency);
+}
+
+void SchedulerCFSLiteRuntime::executeDVFSPolicy() {
+  if (!m_dvfs_policy)
+    return;
+
+  int num_cores = Sim()->getConfig()->getApplicationCores();
+  std::vector<int> oldFrequencies;
+  std::vector<bool> activeCores;
+  oldFrequencies.reserve(num_cores);
+  activeCores.reserve(num_cores);
+
+  for (int core = 0; core < num_cores; ++core) {
+    oldFrequencies.push_back(Sim()->getMagicServer()->getFrequency(core));
+    activeCores.push_back(m_core_thread_running[core] != INVALID_THREAD_ID);
+  }
+
+  std::vector<int> frequencies =
+      m_dvfs_policy->getFrequencies(oldFrequencies, activeCores);
+
+  for (int core = 0; core < num_cores; ++core) {
+    setCoreFrequency(core, frequencies[core]);
+  }
+
+  if (m_performance_counters)
+    m_performance_counters->notifyFreqsOfCores(frequencies);
+}
+
+void SchedulerCFSLiteRuntime::initDVFSPolicy(const String &logic) {
+  if (logic == "off") {
+    m_dvfs_policy = NULL;
+    return;
+  }
+  if (logic == "MTCM") {
+    int core_min_freq = (int)(1000 * Sim()->getCfg()->getFloat(
+                                         "perf_model/core/min_frequency") +
+                              0.5);
+    int core_max_freq = (int)(1000 * Sim()->getCfg()->getFloat(
+                                         "perf_model/core/max_frequency") +
+                              0.5);
+    int freq_step = (int)(1000 * Sim()->getCfg()->getFloat(
+                                     "perf_model/core/frequency_step_size") +
+                          0.5);
+
+    NnCoreMemStateManager *nnManager = NnCoreMemStateManager::getInstance();
+    m_dvfs_policy = new DVFSNnCoreMem(
+        m_performance_counters, Sim()->getConfig()->getApplicationCores(),
+        Sim()->getCfg()->getInt("memory/num_banks"), core_min_freq,
+        core_max_freq, freq_step, nnManager);
+    return;
+  }
+  if (logic == "coreMemDTM") {
+    DtmStateManager *dtmManager = DtmStateManager::getInstance();
+
+    std::vector<float> dvfs_temp_margins;
+    std::vector<int> dvfs_frequencies;
+    for (int i = 0;; ++i) {
+      float margin = Sim()->getCfg()->getFloatArray(
+          "scheduler/coreMemDTM/dvfs_temp_margins", i);
+      if (margin < 0)
+        break;
+      dvfs_temp_margins.push_back(margin);
+    }
+    for (int i = 0;; ++i) {
+      float freq_ghz = Sim()->getCfg()->getFloatArray(
+          "scheduler/coreMemDTM/dvfs_frequencies_ghz", i);
+      if (freq_ghz < 0)
+        break;
+      dvfs_frequencies.push_back((int)(freq_ghz * 1000));
+    }
+
+    std::vector<float> sb_temp_thresholds_C;
+    std::vector<int> sb_stall_counts_S;
+    for (int i = 0;; ++i) {
+      float threshold = Sim()->getCfg()->getFloatArray(
+          "scheduler/coreMemDTM/sb_temp_thresholds_c", i);
+      if (threshold < 0)
+        break;
+      sb_temp_thresholds_C.push_back(threshold);
+    }
+    for (int i = 0;; ++i) {
+      int count = Sim()->getCfg()->getIntArray(
+          "scheduler/coreMemDTM/sb_stall_counts_s", i);
+      if (count < 0)
+        break;
+      sb_stall_counts_S.push_back(count);
+    }
+
+    float alpha = Sim()->getCfg()->getFloat("scheduler/coreMemDTM/alpha");
+    float beta = Sim()->getCfg()->getFloat("scheduler/coreMemDTM/beta");
+
+    int core_min_freq = (int)(1000 * Sim()->getCfg()->getFloat(
+                                         "perf_model/core/min_frequency") +
+                              0.5);
+    int core_max_freq = (int)(1000 * Sim()->getCfg()->getFloat(
+                                         "perf_model/core/max_frequency") +
+                              0.5);
+    int freq_step = (int)(1000 * Sim()->getCfg()->getFloat(
+                                     "perf_model/core/frequency_step_size") +
+                          0.5);
+
+    m_dvfs_policy = new DVFSCoreMem(
+        m_performance_counters, Sim()->getConfig()->getApplicationCores(),
+        core_min_freq, core_max_freq, freq_step, dtmManager, dvfs_temp_margins,
+        dvfs_frequencies, sb_temp_thresholds_C, sb_stall_counts_S, alpha, beta);
+  } else {
+    m_dvfs_policy = NULL;
+  }
+}
+
+// =============================================================================
+// DRAM policy
+// =============================================================================
+
+void SchedulerCFSLiteRuntime::setMemBankMode(int bank_id, int mode) {
+  Sim()->m_bank_modes[bank_id] = mode;
+}
+
+void SchedulerCFSLiteRuntime::executeDramPolicy() {
+  if (!m_dram_policy)
+    return;
+
+  int num_banks = Sim()->getCfg()->getInt("memory/num_banks");
+  std::map<int, int> old_bank_modes;
+  for (int i = 0; i < num_banks; ++i) {
+    old_bank_modes[i] = Sim()->m_bank_modes[i];
+  }
+  std::map<int, int> new_bank_modes =
+      m_dram_policy->getNewBankModes(old_bank_modes);
+  for (int i = 0; i < num_banks; ++i) {
+    setMemBankMode(i, new_bank_modes[i]);
+  }
+}
+
+void SchedulerCFSLiteRuntime::initDramPolicy(const String &logic) {
+  if (logic == "off") {
+    m_dram_policy = NULL;
+    return;
+  }
+
+  if (logic == "MTCM") {
+    int core_min_freq = (int)(1000 * Sim()->getCfg()->getFloat(
+                                         "perf_model/core/min_frequency") +
+                              0.5);
+    int core_max_freq = (int)(1000 * Sim()->getCfg()->getFloat(
+                                         "perf_model/core/max_frequency") +
+                              0.5);
+    int freq_step = (int)(1000 * Sim()->getCfg()->getFloat(
+                                     "perf_model/core/frequency_step_size") +
+                          0.5);
+
+    NnCoreMemStateManager *nnManager = NnCoreMemStateManager::getInstance();
+    m_dram_policy = new DramNnCoreMem(
+        m_performance_counters, Sim()->getConfig()->getApplicationCores(),
+        Sim()->getCfg()->getInt("memory/num_banks"), core_min_freq,
+        core_max_freq, freq_step, nnManager);
+    return;
+  }
+
+  if (logic == "coreMemDTM") {
+    DtmStateManager *dtmManager = DtmStateManager::getInstance();
+
+    std::vector<float> temp_thresholds_m;
+    std::vector<int> channel_counts_l;
+    for (int i = 0;; ++i) {
+      float threshold = Sim()->getCfg()->getFloatArray(
+          "scheduler/coreMemDTM/temp_thresholds_m", i);
+      int count = Sim()->getCfg()->getIntArray(
+          "scheduler/coreMemDTM/channel_counts_l", i);
+      if (threshold < 0 || count < 0)
+        break;
+      temp_thresholds_m.push_back(threshold);
+      channel_counts_l.push_back(count);
+    }
+
+    m_dram_policy = new DramCoreMem(
+        m_performance_counters, Sim()->getCfg()->getInt("memory/num_banks"),
+        dtmManager, temp_thresholds_m, channel_counts_l);
+  } else {
+    m_dram_policy = NULL;
+  }
+}
+
+void SchedulerCFSLiteRuntime::initMigrationPolicy(const String &logic) {
+  if (logic == "off") {
+    m_migration_policy = NULL;
+    return;
+  }
+
+  std::vector<int> allowed_cores;
+  for (core_id_t core_id = 0; core_id < (core_id_t)m_core_mask.size();
+       ++core_id) {
+    if (m_core_mask[core_id])
+      allowed_cores.push_back(core_id);
+  }
+
+  if (logic == "random") {
+    m_migration_policy = new MigrationRandom(allowed_cores);
+    return;
+  }
+
+  if (logic == "MTCM") {
+    int core_min_freq = (int)(1000 * Sim()->getCfg()->getFloat(
+                                         "perf_model/core/min_frequency")
+  +
+                              0.5);
+    int core_max_freq = (int)(1000 * Sim()->getCfg()->getFloat(
+                                         "perf_model/core/max_frequency")
+  +
+                              0.5);
+    int freq_step = (int)(1000 * Sim()->getCfg()->getFloat(
+  "perf_model/core/frequency_step_size") +
+                          0.5);
+
+    NnCoreMemStateManager *nnManager =
+  NnCoreMemStateManager::getInstance();
+    m_migration_policy = new MigrationNnCoreMem(
+        m_performance_counters, Sim()->getConfig()->getApplicationCores(),
+        Sim()->getCfg()->getInt("memory/num_banks"), core_min_freq,
+        core_max_freq, freq_step, allowed_cores, nnManager);
+    return;
+  }
+
+  std::cout << "[CFS-Lite-Runtime] [Error]: Unsupported migration logic '" << logic
+            << "'. Supported values: off, random, MTCM" << std::endl;
+  exit(1);
+}
+
+void SchedulerCFSLiteRuntime::executeMigrationPolicy(SubsecondTime time) {
+  if (!m_migration_policy)
+    return;
+
+  const int num_cores = Sim()->getConfig()->getApplicationCores();
+  std::vector<int> task_ids;
+  std::vector<bool> active_cores;
+  task_ids.reserve(num_cores);
+  active_cores.reserve(num_cores);
+
+  for (int core = 0; core < num_cores; ++core) {
+    thread_id_t tid = m_core_thread_running[core];
+    active_cores.push_back(tid != INVALID_THREAD_ID);
+
+    int task_id = -1;
+    if (tid != INVALID_THREAD_ID)
+      task_id =
+          (int)Sim()->getThreadManager()->getThreadFromID(tid)->getAppId();
+    task_ids.push_back(task_id);
+  }
+
+  std::vector<migration> migrations =
+      m_migration_policy->migrate(time, task_ids, active_cores);
+  for (std::vector<migration>::const_iterator it = migrations.begin();
+       it != migrations.end(); ++it) {
+    const migration &m = *it;
+    if (m.fromCore < 0 || m.fromCore >= num_cores || m.toCore < 0 ||
+        m.toCore >= num_cores)
+      continue;
+
+    thread_id_t from_tid = m_core_thread_running[m.fromCore];
+    thread_id_t to_tid = m_core_thread_running[m.toCore];
+    if (from_tid == INVALID_THREAD_ID)
+      continue;
+
+    if (!m.swap && to_tid != INVALID_THREAD_ID)
+      continue;
+
+    cpu_set_t to_mask;
+    CPU_ZERO(&to_mask);
+    CPU_SET(m.toCore, &to_mask);
+    threadSetAffinity(INVALID_THREAD_ID, from_tid, sizeof(cpu_set_t),
+    &to_mask);
+
+    if (m.swap && to_tid != INVALID_THREAD_ID) {
+      cpu_set_t from_mask;
+      CPU_ZERO(&from_mask);
+      CPU_SET(m.fromCore, &from_mask);
+      threadSetAffinity(INVALID_THREAD_ID, to_tid, sizeof(cpu_set_t),
+                        &from_mask);
+    }
+
+    rescheduleCore(time, m.fromCore, true);
+    rescheduleCore(time, m.toCore, true);
+  }
+}
+
+// =============================================================================
+// DTM policy  (from file 1 — full adaptive implementation)
+// =============================================================================
+
+/**
+ * initDtmPolicy
+ * Instantiate the DTM policy named in base.cfg:
+ *   [scheduler/cfs_lite_runtime/dtm]
+ *   logic = off | adaptive
+ *
+ * Supported values:
+ *   off       — no thermal management (default)
+ *   adaptive  — priority-aware adaptive policy (DtmAdaptive)
+ *
+ * To add a new policy:
+ *   1. Implement YourPolicy : public DtmPolicy in policies/.
+ *   2. Add an else-if branch here.
+ *   3. Add a [scheduler/cfs_lite_runtime/dtm/your_name] section to base.cfg.
+ */
+void SchedulerCFSLiteRuntime::initDtmPolicy(const String &logic) {
+  if (logic == "off" || logic == "") {
+    m_dtm_policy = nullptr;
+    return;
+  }
+
+  if (logic == "adaptive") {
+    int num_cores = (int)Sim()->getConfig()->getApplicationCores();
+    int cores_in_x = Sim()->getCfg()->getInt("memory/cores_in_x");
+    int cores_in_y = Sim()->getCfg()->getInt("memory/cores_in_y");
+    int num_banks = Sim()->getCfg()->getInt("memory/num_banks");
+    int num_channels =
+        Sim()->getCfg()->getInt("scheduler/cfs_lite_runtime/dtm/adaptive/num_channels");
+    float core_t_warn = (float)Sim()->getCfg()->getFloat(
+        "scheduler/cfs_lite_runtime/dtm/adaptive/t_warn");
+    float core_t_crit = (float)Sim()->getCfg()->getFloat(
+        "scheduler/cfs_lite_runtime/dtm/adaptive/t_crit");
+    float mem_t_warn = (float)Sim()->getCfg()->getFloat(
+        "scheduler/cfs_lite_runtime/dram/memAdaptive/t_warn");
+    float mem_t_crit = (float)Sim()->getCfg()->getFloat(
+        "scheduler/cfs_lite_runtime/dram/memAdaptive/t_crit");
+
+    int min_freq = Sim()->getCfg()->getInt(
+        "scheduler/cfs_lite_runtime/dtm/adaptive/min_frequency");
+    int dvfs_warn_offset_mhz = Sim()->getCfg()->getInt(
+        "scheduler/cfs_lite_runtime/dtm/adaptive/dvfs_warn_offset_mhz");
+    float dvfs_exp_steepness = (float)Sim()->getCfg()->getFloat(
+        "scheduler/cfs_lite_runtime/dtm/adaptive/dvfs_exp_steepness");
+    int max_freq = (int)(1000 * Sim()->getCfg()->getFloat(
+                                    "perf_model/core/max_frequency") +
+                         0.5);
+    int freq_step = (int)(1000 * Sim()->getCfg()->getFloat(
+                                     "perf_model/core/frequency_step_size") +
+                          0.5);
+    int k_max =
+        Sim()->getCfg()->getInt("scheduler/cfs_lite_runtime/dtm/adaptive/k_max");
+    float slack_scale = (float)Sim()->getCfg()->getFloat(
+        "scheduler/cfs_lite_runtime/dtm/adaptive/slack_scale");
+    float mem_thresh = (float)Sim()->getCfg()->getFloat(
+        "scheduler/cfs_lite_runtime/dtm/adaptive/mem_intensity_threshold");
+    float mpki_thresh = (float)Sim()->getCfg()->getFloat(
+        "scheduler/cfs_lite_runtime/dtm/adaptive/mpki_threshold");
+    int freq_hist = Sim()->getCfg()->getInt(
+        "scheduler/cfs_lite_runtime/dtm/adaptive/freq_history_len");
+
+    m_dtm_policy = new DtmAdaptive(
+        m_performance_counters, num_cores, cores_in_x, cores_in_y, num_banks,
+        num_channels, core_t_warn, core_t_crit, mem_t_warn, mem_t_crit,
+        min_freq, max_freq, freq_step, dvfs_warn_offset_mhz,
+        dvfs_exp_steepness, k_max, slack_scale, mem_thresh, mpki_thresh,
+        freq_hist);
+
+    std::cout << "[CFS-Lite-Runtime] DTM policy: adaptive"
+              << "  core_t_warn=" << core_t_warn
+              << "  core_t_crit=" << core_t_crit
+              << "  mem_t_warn=" << mem_t_warn << "  mem_t_crit=" << mem_t_crit
+              << "  min_freq=" << min_freq << " MHz"
+              << "  dvfs_warn_offset_mhz=" << dvfs_warn_offset_mhz
+              << "  dvfs_exp_steepness=" << dvfs_exp_steepness
+              << "  channels=" << num_channels << "  k_max=" << k_max
+              << "  mpki_threshold=" << mpki_thresh
+              << "  freq_history_len=" << freq_hist << std::endl;
+    return;
+  }
+
+  // else if (logic == "your_new_policy") { ... }
+
+  std::cerr << "[CFS-Lite-Runtime] [Error]: Unknown DTM policy \"" << logic
+            << "\". Supported: off, adaptive." << std::endl;
+  exit(1);
+}
+
+// =============================================================================
+// threadCreate
+// =============================================================================
+
+core_id_t SchedulerCFSLiteRuntime::threadCreate(thread_id_t thread_id) {
+  ensureThreadInfoSize(thread_id);
+
+  if (!m_thread_info[thread_id].hasAffinity())
+    threadSetInitialAffinity(thread_id);
+
+  int priority = getThreadPriority(thread_id);
+  m_thread_info[thread_id].setPriority(priority);
+  m_thread_info[thread_id].setWeight(priorityToWeight(priority));
+
+  // Register a stable per-thread weight stat (keyed by thread_id, not core_id).
+  // This is the source of truth used by barrier_sync_server's weight trace,
+  // avoiding dependence on the volatile m_core_thread_running scheduler state.
+  m_stat_thread_weight[thread_id] =
+      (UInt64)std::llround(m_thread_info[thread_id].getWeight());
+  registerStatsMetric("scheduler_thread", (UInt32)thread_id, "weight",
+                      &m_stat_thread_weight[thread_id]);
+
+  std::cout << "[CFS-Lite-Runtime] threadCreate t" << thread_id
+            << " priority=" << priority
+            << " weight=" << m_thread_info[thread_id].getWeight() << std::endl;
+
+  // Initialize vruntime to current min runnable vruntime to avoid starvation
+  // of newly created threads.
+  double min_vruntime = std::numeric_limits<double>::max();
+  bool found = false;
+  for (thread_id_t tid = 0; tid < (thread_id_t)m_threads_runnable.size() &&
+                            tid < (thread_id_t)m_thread_info.size();
+       ++tid) {
+    if (m_threads_runnable[tid]) {
+      min_vruntime = std::min(min_vruntime, m_thread_info[tid].getVruntime());
+      found = true;
+    }
+  }
+  if (!found)
+    min_vruntime = 0.0;
+  m_thread_info[thread_id].setVruntime(min_vruntime);
+
+  core_id_t home = ensureHomeCore(thread_id);
+  if (home != INVALID_CORE_ID)
+    enqueueThreadOnHomeCore(thread_id);
+
+  SubsecondTime now = Sim()->getClockSkewMinimizationServer()->getGlobalTime();
+  core_id_t assigned_core = INVALID_CORE_ID;
+  if (home != INVALID_CORE_ID &&
+      m_core_thread_running[home] == INVALID_THREAD_ID) {
+    rescheduleCore(now, home, true);
+    if (m_core_thread_running[home] == thread_id)
+      assigned_core = home;
+    std::cout << "[CFS-Lite-Runtime] threadCreate assigned t" << thread_id << " -> c"
+              << home
+              << " slice_runtime=" << (unsigned long long)m_slice_left[home]
+              << std::endl;
+  } else {
+    std::cout << "[CFS-Lite-Runtime] threadCreate queued t" << thread_id
+              << " home_c=" << home << std::endl;
+  }
+
+  logCoreAssignments("thread_create", now, true);
+
+  return assigned_core;
+}
+
+// =============================================================================
+// threadYield
+// =============================================================================
+
+void SchedulerCFSLiteRuntime::threadYield(thread_id_t thread_id) {
+  if (thread_id >= (thread_id_t)m_thread_info.size())
+    return;
+
+  core_id_t core_id = m_thread_info[thread_id].getCoreRunning();
+  if (core_id == INVALID_CORE_ID)
+    return;
+
+  Core *core = Sim()->getCoreManager()->getCoreFromID(core_id);
+  SubsecondTime time = core->getPerformanceModel()->getElapsedTime();
+
+  m_slice_left[core_id] = 0.0;
+  rescheduleCore(time, core_id, true);
+}
+
+// =============================================================================
+// threadSetAffinity / threadGetAffinity
+// =============================================================================
+
+bool SchedulerCFSLiteRuntime::threadSetAffinity(thread_id_t calling_thread_id,
+                                         thread_id_t thread_id,
+                                         size_t cpusetsize,
+                                         const cpu_set_t *mask) {
+  ensureThreadInfoSize(thread_id);
+  m_thread_info[thread_id].setExplicitAffinity();
+
+  if (!mask) {
+    m_thread_info[thread_id].clearAffinity();
+    for (core_id_t core_id = 0;
+         core_id < (core_id_t)Sim()->getConfig()->getApplicationCores();
+         ++core_id) {
+      if (m_core_mask[core_id])
+        m_thread_info[thread_id].addAffinity(core_id);
+    }
+  }
+
+  core_id_t old_home = (thread_id < (thread_id_t)m_thread_home_core.size())
+                           ? m_thread_home_core[thread_id]
+                           : INVALID_CORE_ID;
+  core_id_t new_home = ensureHomeCore(thread_id);
+
+  if (old_home != INVALID_CORE_ID && old_home != new_home)
+    removeThreadFromRunqueue(old_home, thread_id);
+
+  if (new_home != INVALID_CORE_ID)
+    enqueueThreadOnHomeCore(thread_id);
+  else {
+    m_thread_info[thread_id].clearAffinity();
+    for (unsigned int cpu = 0; cpu < 8 * cpusetsize; ++cpu) {
+      if (CPU_ISSET_S(cpu, cpusetsize, mask) &&
+          cpu < Sim()->getConfig()->getApplicationCores() && m_core_mask[cpu])
+        m_thread_info[thread_id].addAffinity(cpu);
+    }
+  }
+
+  if (thread_id >= (thread_id_t)Sim()->getThreadManager()->getNumThreads())
+    return true;
+
+  if (thread_id == calling_thread_id) {
+    threadYield(thread_id);
+  } else if (m_thread_info[thread_id].isRunning() &&
+             !m_thread_info[thread_id].hasAffinity(
+                 m_thread_info[thread_id].getCoreRunning())) {
+    core_id_t core_id = m_thread_info[thread_id].getCoreRunning();
+    m_slice_left[core_id] = 0.0;
+  }
+
+  return true;
+}
+
+bool SchedulerCFSLiteRuntime::threadGetAffinity(thread_id_t thread_id,
+                                         size_t cpusetsize, cpu_set_t *mask) {
+  if (thread_id >= (thread_id_t)m_thread_info.size())
+    return false;
+
+  if (cpusetsize * 8 < Sim()->getConfig()->getApplicationCores())
+    return false;
+
+  CPU_ZERO_S(cpusetsize, mask);
+  for (core_id_t core_id = 0;
+       core_id < (core_id_t)Sim()->getConfig()->getApplicationCores();
+       ++core_id) {
+    if (m_thread_info[thread_id].hasAffinity(core_id) ||
+        !m_thread_info[thread_id].hasExplicitAffinity())
+      CPU_SET_S(core_id, cpusetsize, mask);
+  }
+
+  return true;
+}
+
+// =============================================================================
+// vruntime accounting  (runtime timesteps)
+// =============================================================================
+
+/**
+ * updateRunningVruntime
+ * Advances the vruntime of every currently-running thread by the runtime timesteps it
+ * consumed since the last periodic tick, scaled by NICE_0_WEIGHT / weight so
+ * that higher-priority (heavier) threads accumulate vruntime more slowly.
+
+ */
+void SchedulerCFSLiteRuntime::updateRunningVruntime(SubsecondTime now) {
+  SubsecondTime delta = now - m_last_periodic;
+double delta_runtime_ns = (double)delta.getNS();
+
+
+
+  for (core_id_t core_id = 0; core_id < (core_id_t)m_core_thread_running.size();
+       ++core_id) {
+    thread_id_t tid = m_core_thread_running[core_id];
+    if (tid == INVALID_THREAD_ID || tid >= (thread_id_t)m_thread_info.size())
+      continue;
+
+
+    double weight = m_thread_info[tid].getWeight();
+    if (weight <= 0.0)
+      weight = 1024.0;
+
+    // CFS-like vruntime increment: delta_exec * NICE_0_WEIGHT / weight
+    m_thread_info[tid].addVruntime(delta_runtime_ns * 1024.0 / weight);
+}
+}
+
+// =============================================================================
+// pickNextThread
+// =============================================================================
+
+thread_id_t SchedulerCFSLiteRuntime::pickNextThread(core_id_t core_id,
+                                             SubsecondTime time) const {
+  (void)time;
+
+  thread_id_t best = INVALID_THREAD_ID;
+  double best_vruntime = std::numeric_limits<double>::max();
+
+  if (core_id >= (core_id_t)m_core_runqueues.size())
+    return INVALID_THREAD_ID;
+
+  const std::deque<thread_id_t> &rq = m_core_runqueues[core_id];
+  for (auto it = rq.begin(); it != rq.end();
+       ++it) {
+    thread_id_t tid = *it;
+
+    if (tid >= (thread_id_t)m_thread_info.size())
+      continue;
+
+    if (tid < 0 || tid >= (thread_id_t)m_threads_runnable.size())
+      continue;
+
+    if (!m_threads_runnable[tid])
+      continue;
+
+    if (!m_thread_info[tid].hasAffinity(core_id))
+      continue;
+
+    if (m_thread_info[tid].isRunning() &&
+        m_thread_info[tid].getCoreRunning() != core_id)
+      continue;
+
+    double candidate = m_thread_info[tid].getVruntime();
+    if (candidate < best_vruntime) {
+      best = tid;
+      best_vruntime = candidate;
+    } else if (candidate == best_vruntime && best != INVALID_THREAD_ID) {
+      // Tie-breaker: prefer the thread that has been waiting longer.
+      if (m_thread_info[tid].getLastScheduledOut() <
+          m_thread_info[best].getLastScheduledOut())
+        best = tid;
+    }
+  }
+
+  return best;
+}
+
+
+// =============================================================================
+// unscheduleThread
+// =============================================================================
+
+void SchedulerCFSLiteRuntime::unscheduleThread(thread_id_t thread_id,
+                                        SubsecondTime time) {
+  if (thread_id == INVALID_THREAD_ID ||
+      thread_id >= (thread_id_t)m_thread_info.size())
+    return;
+
+  core_id_t core_id = m_thread_info[thread_id].getCoreRunning();
+  if (core_id == INVALID_CORE_ID)
+    return;
+
+  m_thread_info[thread_id].setCoreRunning(INVALID_CORE_ID);
+  m_thread_info[thread_id].setLastScheduledOut(time);
+  m_core_thread_running[core_id] = INVALID_THREAD_ID;
+
+  if (thread_id < (thread_id_t)m_thread_home_core.size() &&
+      m_thread_home_core[thread_id] == core_id)
+    enqueueThreadOnHomeCore(thread_id);
+
+  moveThread(thread_id, INVALID_CORE_ID, time);
+}
+
+// =============================================================================
+// rescheduleCore  (context-switch logging enabled — from file 2)
+// =============================================================================
+
+void SchedulerCFSLiteRuntime::rescheduleCore(SubsecondTime time, core_id_t core_id,
+                                      bool force_reschedule) {
+  thread_id_t current = m_core_thread_running[core_id];
+
+  if (current != INVALID_THREAD_ID &&
+      Sim()->getThreadManager()->getThreadState(current) == Core::INITIALIZING)
+    return;
+
+  thread_id_t next = pickNextThread(core_id, time);
+
+  // if (current != next) {
+  //   if (next == INVALID_THREAD_ID) {
+  //     std::cout << "[CFS-Lite-Runtime] reschedule c" << core_id << " t"
+  //               << (unsigned long long)current << " -> idle @ "
+  //               << (unsigned long long)time.getNS() << "ns" << std::endl;
+  //   } else if (current == INVALID_THREAD_ID) {
+  //     std::cout << "[CFS-Lite-Runtime] reschedule c" << core_id << " idle -> t"
+  //               << (unsigned long long)next << " @ "
+  //               << (unsigned long long)time.getNS() << "ns" << std::endl;
+  //   } else {
+  //     std::cout << "[CFS-Lite-Runtime] reschedule c" << core_id << " t"
+  //               << (unsigned long long)current << " -> t"
+  //               << (unsigned long long)next << " @ "
+  //               << (unsigned long long)time.getNS() << "ns" << std::endl;
+  //   }
+  // }
+
+  if (!force_reschedule && current != INVALID_THREAD_ID && current == next)
+    return;
+
+  if (current != INVALID_THREAD_ID && current != next) {
+    m_thread_info[current].setCoreRunning(INVALID_CORE_ID);
+    m_thread_info[current].setLastScheduledOut(time +
+                                               SubsecondTime::PS(core_id));
+    if (current < (thread_id_t)m_thread_home_core.size() &&
+        m_thread_home_core[current] == core_id)
+      enqueueThreadOnHomeCore(current);
+    moveThread(current, INVALID_CORE_ID, time);
+  }
+  // Trigger matrix-wide unified dump synchronously
+  dumpSchedulerStats(time);
+  m_core_thread_running[core_id] = next;
+
+  if (next != INVALID_THREAD_ID) {
+    removeThreadFromRunqueue(core_id, next);
+
+    if (m_thread_info[next].isRunning() &&
+        m_thread_info[next].getCoreRunning() != core_id) {
+      core_id_t old_core = m_thread_info[next].getCoreRunning();
+      m_core_thread_running[old_core] = INVALID_THREAD_ID;
+    }
+
+    m_thread_info[next].setCoreRunning(core_id);
+    m_thread_info[next].setLastScheduledIn(time);
+    moveThread(next, core_id, time);
+    m_slice_left[core_id] = computeTimeSlice(next);
+  } else {
+    // Keep idle core ticking with min-granularity so periodic() wakes it up.
+    m_slice_left[core_id] = (double)m_min_granularity.getNS();
+  }
+
+  if (current != next)
+    logCoreAssignments("reschedule", time, true);
+}
+
+// =============================================================================
+// migrateThread
+// =============================================================================
+
+void SchedulerCFSLiteRuntime::migrateThread(thread_id_t thread_id, core_id_t to_core,
+                                     SubsecondTime time) {
+  if (thread_id >= (thread_id_t)m_thread_info.size() ||
+      to_core >= (core_id_t)m_core_thread_running.size())
+    return;
+
+  if (!m_thread_info[thread_id].hasAffinity(to_core))
+    return;
+
+  core_id_t old_home = ensureHomeCore(thread_id);
+  if (old_home != INVALID_CORE_ID)
+    removeThreadFromRunqueue(old_home, thread_id);
+
+  m_thread_home_core[thread_id] = to_core;
+  enqueueThreadOnHomeCore(thread_id);
+
+  std::cout << "[CFS-Lite-Runtime] migrate pin t" << (unsigned long long)thread_id
+            << " c" << (unsigned long long)old_home << " -> c"
+            << (unsigned long long)to_core << std::endl;
+
+  if (m_core_thread_running[to_core] != INVALID_THREAD_ID)
+    return;
+
+  core_id_t from_core = m_thread_info[thread_id].getCoreRunning();
+  if (from_core == INVALID_CORE_ID || from_core == to_core)
+    return;
+
+  m_core_thread_running[from_core] = INVALID_THREAD_ID;
+  m_core_thread_running[to_core] = thread_id;
+  m_thread_info[thread_id].setCoreRunning(to_core);
+
+  moveThread(thread_id, to_core, time);
+  m_slice_left[to_core] = computeTimeSlice(thread_id);
+}
+
+// =============================================================================
+// handleLoadBalance  (from file 2)
+// =============================================================================
+
+/**
+ * handleLoadBalance
+ * Periodically migrates queued threads from the busiest core to the idlest
+ * core when their load gap exceeds m_lb_imbalance_threshold.  At most
+ * m_lb_max_migrations_per_epoch migrations are performed per epoch.
+ */
+void SchedulerCFSLiteRuntime::handleLoadBalance(SubsecondTime time) {
+  if (!m_lb_enable || m_lb_max_migrations_per_epoch == 0)
+    return;
+
+  if (m_lb_epoch != SubsecondTime::Zero() && (time - m_last_lb) < m_lb_epoch)
+    return;
+
+  UInt64 migrations = 0;
+  while (migrations < m_lb_max_migrations_per_epoch) {
+    core_id_t idlest = INVALID_CORE_ID;
+    UInt64 idlest_load = (UInt64)-1;
+
+    for (core_id_t core_id = 0;
+         core_id < (core_id_t)m_core_thread_running.size(); ++core_id) {
+      if (core_id >= (core_id_t)m_core_mask.size() || !m_core_mask[core_id])
+        continue;
+
+      UInt64 load = getCoreLoad(core_id);
+      if (load < idlest_load) {
+        idlest = core_id;
+        idlest_load = load;
+      }
+    }
+
+    if (idlest == INVALID_CORE_ID)
+      break;
+
+    core_id_t busiest = INVALID_CORE_ID;
+    UInt64 busiest_load = 0;
+    thread_id_t candidate = INVALID_THREAD_ID;
+
+    for (core_id_t core_id = 0;
+         core_id < (core_id_t)m_core_thread_running.size(); ++core_id) {
+      if (core_id == idlest)
+        continue;
+
+      if (core_id >= (core_id_t)m_core_mask.size() || !m_core_mask[core_id])
+        continue;
+
+      UInt64 load = getCoreLoad(core_id);
+      if (load <= idlest_load)
+        continue;
+
+      UInt64 gap = load - idlest_load;
+      if (gap < m_lb_imbalance_threshold)
+        continue;
+
+      thread_id_t tid = pickMigrationCandidate(core_id, idlest);
+      if (tid == INVALID_THREAD_ID)
+        continue;
+
+      if (busiest == INVALID_CORE_ID || load > busiest_load) {
+        busiest = core_id;
+        busiest_load = load;
+        candidate = tid;
+      }
+    }
+
+    if (candidate == INVALID_THREAD_ID || busiest == INVALID_CORE_ID)
+      break;
+
+    migrateThread(candidate, idlest, time);
+    ++migrations;
+
+    std::cout << "[CFS-Lite-Runtime][LB] migrate queued t"
+              << (unsigned long long)candidate << " c"
+              << (unsigned long long)busiest << " -> c"
+              << (unsigned long long)idlest
+              << " gap=" << (unsigned long long)(busiest_load - idlest_load)
+              << std::endl;
+
+    if (m_core_thread_running[idlest] == INVALID_THREAD_ID &&
+        hasRunnablePinnedThread(idlest))
+      rescheduleCore(time, idlest, true);
+  }
+
+  if (migrations > 0)
+    logCoreAssignments("load_balance", time, true);
+
+  m_last_lb = time;
+}
+
+void SchedulerCFSLiteRuntime::handleDTM(SubsecondTime time) {
+  if (!m_dtm_enable_migration && !m_dtm_enable_yield)
+    return;
+
+  if (!m_dtm_policy)
+    return;
+
+  // Build a lightweight scheduler-state snapshot for the policy.
+  // Using plain ints so the policy stays decoupled from Sniper internals.
+  int num_cores = (int)m_core_thread_running.size();
+
+  std::vector<int> running(num_cores, -1);
+  for (int c = 0; c < num_cores; ++c) {
+    thread_id_t tid = m_core_thread_running[c];
+    if (tid != INVALID_THREAD_ID)
+      running[c] = (int)tid;
+  }
+
+  // Restrict to currently-running threads only.
+  // Including all ThreadInfo slots (idle/queued/phantom) inflates the sample
+  // with uninitialized entries at the default weight (1024, equiv. priority 0),
+  // which clamps the median toward 1024 regardless of the actual priority mix.
+  // With only running threads the median bisects the *active* workload, making
+  // is_hp / is_lp classification meaningful.
+  std::map<int, double> weights;
+  for (int c = 0; c < num_cores; ++c) {
+    thread_id_t tid = m_core_thread_running[c];
+    if (tid != INVALID_THREAD_ID && tid < (thread_id_t)m_thread_info.size())
+      weights[(int)tid] = m_thread_info[tid].getWeight();
+  }
+
+  std::vector<bool> rq_empty(num_cores, true);
+  for (int c = 0; c < num_cores; ++c)
+    rq_empty[c] = m_core_runqueues[c].empty();
+
+  // Grab current freqs to keep PerfModel in sync if we do any DVFS
+  bool updated_dvfs = false;
+  std::vector<int> new_freqs(num_cores);
+  if (m_performance_counters) {
+    for (int c = 0; c < num_cores; ++c) {
+      new_freqs[c] = m_performance_counters->getFreqOfCore(c);
+    }
+  }
+
+  // Ask the policy for decisions, then execute each one.
+  std::vector<DtmDecision> decisions =
+      m_dtm_policy->getDecisions(running, weights, rq_empty);
+
+  std::fill(m_stat_dtm_action.begin(), m_stat_dtm_action.end(), 0);
+
+  for (const DtmDecision &d : decisions) {
+    switch (d.action) {
+    case DtmAction::DVFS:
+      if (d.core_id >= 0 && d.core_id < num_cores)
+        m_stat_dtm_action[d.core_id] = 1;
+      setCoreFrequency(d.core_id, d.target_freq);
+      if (m_performance_counters) {
+        new_freqs[d.core_id] = d.target_freq;
+        updated_dvfs = true;
+      }
+      break;
+
+    case DtmAction::YIELD:
+      if (m_dtm_enable_yield) {
+        thread_id_t ytid = (thread_id_t)d.thread_id;
+        threadYield(ytid);
+
+        // ── Anti-boomerang: boost vruntime to back of CFS queue ──────
+        // threadYield() does NOT penalise the yielded thread's vruntime.
+        // Without this fix the yielded thread has the lowest vruntime
+        // and CFS immediately re-selects it on the same still-hot core,
+        // making the YIELD action a no-op thermally.
+        // Fix: push the yielded thread to max(all runnable vruntimes) +
+        // one min-granularity penalty so CFS is forced to pick a cooler
+        // thread first.
+        if (ytid < (thread_id_t)m_thread_info.size()) {
+          double max_vrt = m_thread_info[ytid].getVruntime();
+          for (thread_id_t t = 0; t < (thread_id_t)m_thread_info.size(); ++t) {
+            if (t < (thread_id_t)m_threads_runnable.size() &&
+                m_threads_runnable[t])
+              max_vrt = std::max(max_vrt, m_thread_info[t].getVruntime());
+          }
+          double penalty =
+              (double)m_min_granularity.getNS() *
+              (1024.0 / std::max(1.0, m_thread_info[ytid].getWeight()));
+          m_thread_info[ytid].setVruntime(max_vrt + penalty);
+        }
+      }
+      break;
+
+    case DtmAction::MIGRATE:
+      if (d.core_id >= 0 && d.core_id < num_cores)
+        m_stat_dtm_action[d.core_id] = 3;
+      if (m_dtm_enable_migration)
+        migrateThread((thread_id_t)d.thread_id, (core_id_t)d.target_core, time);
+      break;
+
+    case DtmAction::DRAM_MODE:
+      // Throttle or recover a DRAM bank's power mode.
+      // mode 0 = normal latency (~15 ns), mode 1 = low-power (~600 ns).
+      // High latency creates back-pressure limiting effective bandwidth.
+      setMemBankMode(d.bank_id, d.bank_mode);
+      break;
+
+    case DtmAction::NONE:
+    default:
+      break;
+    }
+  }
+
+  // Sync back to perf counters so getCurrentFreq() returns the new value
+  if (updated_dvfs && m_performance_counters) {
+    m_performance_counters->notifyFreqsOfCores(new_freqs);
+  }
+}
+
+// =============================================================================
+// periodic
+// =============================================================================
+
+/**
+ * periodic
+ * Called at regular simulation ticks.  Order of operations:
+ *   1. Advance vruntime for all running threads.
+ *   2. Run load balancer (queued-thread migration between cores).
+ *   3. Run DTM (thermal-driven yield / DVFS / DRAM mode changes).
+ *   4. Check each core's time-slice (in cycles); reschedule if expired.
+ *   5. Execute DVFS / DRAM epoch-based policies.
+ *   6. Emit a debug log line.
+ */
+void SchedulerCFSLiteRuntime::periodic(SubsecondTime time) {
+  updateRunningVruntime(time);
+
+  // Independent queued-thread load balancing for CFS-Lite.
+  handleLoadBalance(time);
+
+  if ((m_dtm_policy != NULL) &&
+      shouldRunPolicyByElapsed(time, m_dtm_epoch, m_last_dtm)) {
+    handleDTM(time);
+    m_last_dtm = time;
+  }
+
+  SubsecondTime delta = time - m_last_periodic;
+  double delta_runtime_ns = (double)delta.getNS();
+
+  for (core_id_t core_id = 0; core_id < (core_id_t)m_core_thread_running.size();
+       ++core_id) {
+
+    if (m_core_thread_running[core_id] == INVALID_THREAD_ID) {
+      if (hasRunnablePinnedThread(core_id))
+        rescheduleCore(time, core_id, true);
+      continue;
+    }
+
+   if (delta_runtime_ns >= m_slice_left[core_id]) {
+      rescheduleCore(time, core_id, true);
+    } else {
+      m_slice_left[core_id] -= delta_runtime_ns;
+    }
+  }
+
+  // Update ground-truth stats for Python observability
+  for (core_id_t core_id = 0; core_id < (core_id_t)m_core_thread_running.size();
+       ++core_id) {
+    thread_id_t tid = m_core_thread_running[core_id];
+    if (tid == INVALID_THREAD_ID) {
+      m_stat_running_thread[core_id] = (UInt64)-1;
+      m_stat_running_weight[core_id] = 0;
+    } else {
+      m_stat_running_thread[core_id] = (UInt64)tid;
+      m_stat_running_weight[core_id] =
+          (UInt64)std::llround(m_thread_info[tid].getWeight());
+    }
+  }
+
+  // Execute DTM/DVFS if active
+  if ((m_dvfs_policy != NULL) &&
+      shouldRunPolicyByElapsed(time, m_dvfs_epoch, m_last_dvfs_exec)) {
+    executeDVFSPolicy();
+    m_last_dvfs_exec = time;
+  }
+
+  if ((m_dram_policy != NULL) &&
+      shouldRunPolicyByElapsed(time, m_dram_epoch, m_last_dram_exec)) {
+    executeDramPolicy();
+    m_last_dram_exec = time;
+  }
+
+  logCoreAssignments("periodic", time, false);
+
+  m_last_periodic = time;
+}
+
+// =============================================================================
+// Thread lifecycle hooks
+// =============================================================================
+
+void SchedulerCFSLiteRuntime::threadStart(thread_id_t thread_id, SubsecondTime time) {
+  if (thread_id >= (thread_id_t)m_thread_info.size())
+    return;
+
+  enqueueThreadOnHomeCore(thread_id);
+
+  core_id_t home = ensureHomeCore(thread_id);
+  if (home != INVALID_CORE_ID &&
+      m_core_thread_running[home] == INVALID_THREAD_ID)
+    rescheduleCore(time, home, true);
+}
+
+void SchedulerCFSLiteRuntime::threadStall(thread_id_t thread_id,
+                                   ThreadManager::stall_type_t reason,
+                                   SubsecondTime time) {
+  if (reason == ThreadManager::STALL_UNSCHEDULED)
+    return;
+
+  if (thread_id < (thread_id_t)m_thread_info.size() &&
+      m_thread_info[thread_id].isRunning()) {
+    core_id_t core_id = m_thread_info[thread_id].getCoreRunning();
+    unscheduleThread(thread_id, time);
+    rescheduleCore(time, core_id, true);
+  }
+}
+
+void SchedulerCFSLiteRuntime::threadResume(thread_id_t thread_id,
+                                    thread_id_t thread_by, SubsecondTime time) {
+  (void)thread_by;
+  if (thread_id >= (thread_id_t)m_thread_info.size())
+    return;
+
+  enqueueThreadOnHomeCore(thread_id);
+
+  core_id_t home = ensureHomeCore(thread_id);
+  if (home != INVALID_CORE_ID &&
+      m_core_thread_running[home] == INVALID_THREAD_ID)
+    rescheduleCore(time, home, true);
+}
+
+void SchedulerCFSLiteRuntime::threadExit(thread_id_t thread_id, SubsecondTime time) {
+  if (thread_id >= (thread_id_t)m_thread_info.size())
+    return;
+
+  if (thread_id < (thread_id_t)m_thread_home_core.size()) {
+    core_id_t home = m_thread_home_core[thread_id];
+    if (home != INVALID_CORE_ID)
+      removeThreadFromRunqueue(home, thread_id);
+    m_thread_home_core[thread_id] = INVALID_CORE_ID;
+  }
+
+  core_id_t core_id = m_thread_info[thread_id].getCoreRunning();
+  if (core_id != INVALID_CORE_ID) {
+    unscheduleThread(thread_id, time);
+    rescheduleCore(time, core_id, true);
+  }
+
+  logCoreAssignments("thread_exit", time, true);
+}
```

---

## 7. Simulator Configuration Profiles

Configuration files declaring the parameters, thresholds, margins, and operational modes for CoreMemDTM and CFS-Lite.

### [`config/base.cfg`](file:///home/reze/tools/CoMeT/config/base.cfg)

**Changes**: `+180` / `-26` lines  
**Purpose**: Base configuration setting default quantum, core frequency step sizes, scheduler mode, and the full [scheduler/coreMemDTM] section.

```diff
diff --git a/config/base.cfg b/config/base.cfg
index 3329022a..8b79cf24 100644
--- a/config/base.cfg
+++ b/config/base.cfg
@@ -53,14 +53,14 @@ scheme = barrier
 report = false
 
 [clock_skew_minimization/barrier]
-quantum = 100                         # Synchronize after every quantum (ns)
+quantum = 1000000                      # Synchronize after every quantum (ms) - changed from 100ns to 1ms
 
 # This section describes parameters for the core model
 [perf_model/core]
 frequency = 1              # Base frequency in Ghz
 min_frequency = 1.0        # Minimum supported frequency
 max_frequency = 4.0        # Maximum supported frequency
-frequency_step_size = 0.1  # supported frequency granularity
+frequency_step_size = 0.2  # supported frequency granularity
 type = oneipc              # Valid models are oneipc, interval, rob
 logical_cpus = 1           # Number of SMT threads per core
 
@@ -237,7 +237,7 @@ controllers_interleaving = 0              # If num_controllers == -1, place a DR
 controller_positions = ""
 direct_access = false                     # Access DRAM controller directly from last-level cache (only when there is a single LLC)
 
-[perf_model/dram/lowpower]                       
+[perf_model/dram/lowpower]
 lpm_dynamic_power = 0.1                    # as a fraction of normal power mode.
 lpm_leakage_power = 0.01                    # as a fraction of normal power mode.
 
@@ -257,15 +257,6 @@ enable_cacti = true # Enable CACTI cache model, default is true
 file_name = "cacti-customized" # Default file
 #file_name = "3DDRAM_customized" # cfg:custom_cacti_config
 
-[perf_model/dram/xyz_latency]
-enabled = "true"
-channel_weight = 0.10
-TSV_weight = 0.50
-bank_weight = 0.25
-locality_weight = 0.15
-sensitivity = 0.30
-
-
 [perf_model/nuca]
 enabled = false
 
@@ -350,17 +341,156 @@ trace_prefix = ""             # Disable trace file prefixes (for trace and respo
 num_runs = 1                  # Add 1 for warmup, etc
 
 [scheduler]
-type = pinned  # default
-type = open  # cfg:open
+#type = pinned  # default
+#type = open  # cfg:open
 #type = pinned  # cfg:pinned
+type = cfs_lite  # cfg:cfs_lite
+#type = cfs_lite_runtime  # cfg:cfs_lite_runtime
+
+
+
+[scheduler/MTCM]
+thermal_limit_c = 80.0
+activation_temp_c = 77.0
+prediction_start_temp_c = 77.0
+prediction_guard_band_c = 0.5
+dvfs_step_mhz = 200
+emergency_throttle_steps = 3
+num_clusters = 8
+migration_max_per_epoch = 1
+migration_allow_swap = true
+fallback_measured_throttle = true
+hbm_lpm_banks = 4
+nn_p_gain_threshold = 0.0
+log_enabled = true
+log_every_n_decisions = 1
+
+[scheduler/cfs_lite]
+target_latency = 1000000     # CFS-like target latency (ns)
+min_granularity = 200000     # CFS-like minimum timeslice (ns)
+core_mask = 1                # Mask of cores on which threads can be scheduled
+priority_mode = per_task     # off | default | per_task
+default_priority = 0         # Nice-like priority in range [-20, 19], lower means higher weight
+per_task_priorities = "1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1"
+
+[scheduler/cfs_lite/load_balance]
+enable = true
+epoch = 1000000
+imbalance_threshold = 2
+max_migrations_per_epoch = 2
+
+[scheduler/cfs_lite/dtm]
+logic            = adaptive     # DTM policy: off | adaptive
+enable_migration = true         # Allow DTM to request thread migration
+enable_yield     = true         # Allow DTM to request cooperative yield
+epoch            = 1000000      # Epoch (ns) at which adaptive DTM policy is invoked
+
+[scheduler/cfs_lite/dvfs]
+logic = off
+dvfs_epoch = 1000000
+
+[scheduler/cfs_lite/dtm/adaptive]  # Tuning knobs — only used when logic=adaptive
+t_warn                  = 77.0  # Core/bank warning temperature (°C)
+t_crit                  = 80.0   # Emergency full-throttle temperature (°C)
+min_frequency           = 1000   # Minimum core frequency the DTM will set (MHz)
+dvfs_warn_offset_mhz    = 400    # At t_warn, target freq = max_frequency - this constant (MHz)
+dvfs_exp_steepness      = 1.1    # Exponential steepness for warn-to-critical DVFS curve (>0 steeper near critical)
+num_channels            = 16     # Number of memory channels for Phase 2 MemDTM
+k_max                   = 2      # Max banks per channel placed in LTM per epoch
+slack_scale             = 5.0    # Exponential curve steepness (°C); smaller = steeper
+mem_intensity_threshold = 0.6    # Core util < this → channel is memory-intensive
+mpki_threshold          = 15.0   # DRAM misses per kilo-instruction above which core is memory-bound
+freq_history_len        = 5      # Number of past DTM epochs of freq readings used for thrashing detection
+
+
+[scheduler/cfs_lite/dram]
+dtm              = memAdaptive          # Memory-side DRAM DTM policy: off | coreMemDTM | memAdaptive
+dram_epoch       = 1000000     # Epoch (ns) at which dram policy is invoked
+
+[scheduler/cfs_lite/dram/memAdaptive]  # Only used when dtm=memAdaptive
+num_channels           = 1      # Number of memory channels
+t_warn                 = 77.0   # Channel warning temperature (°C)
+t_crit                 = 80.0   # Channel critical temperature: all banks → LPM (°C)
+k_max                  = 2      # Max banks throttled per channel per epoch
+slack_scale            = 3.0    # Exponential curve scale (°C); smaller = steeper
+mem_intensity_threshold = 0.6   # Util threshold below which channel is memory-intensive
+
+
+
+[scheduler/cfs_lite_runtime]
+target_latency = 1000000     # CFS-like target latency (ns)
+min_granularity = 200000     # CFS-like minimum timeslice (ns)
+core_mask = 1                # Mask of cores on which threads can be scheduled
+priority_mode = per_task     # off | default | per_task
+default_priority = 0         # Nice-like priority in range [-20, 19], lower means higher weight
+per_task_priorities = "1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1,-1"
+
+[scheduler/cfs_lite_runtime/load_balance]
+enable = false
+epoch = 1000000
+imbalance_threshold = 2
+max_migrations_per_epoch = 2
+
+[scheduler/cfs_lite_runtime/dtm]
+logic            = off     # DTM policy: off | adaptive
+enable_migration = false         # Allow DTM to request thread migration
+enable_yield     = false         # Allow DTM to request cooperative yield
+epoch            = 1000000      # Epoch (ns) at which adaptive DTM policy is invoked
+
+[scheduler/cfs_lite_runtime/dvfs]
+logic = off
+dvfs_epoch = 1000000
+
+[scheduler/cfs_lite_runtime/dtm/adaptive]  # Tuning knobs — only used when logic=adaptive
+t_warn                  = 77.0   # Core/bank warning temperature (°C)
+t_crit                  = 80.0   # Emergency full-throttle temperature (°C)
+min_frequency           = 1000   # Minimum core frequency the DTM will set (MHz)
+dvfs_warn_offset_mhz    = 400    # At t_warn, target freq = max_frequency - this constant (MHz)
+dvfs_exp_steepness      = 1.1    # Exponential steepness for warn-to-critical DVFS curve (>0 steeper near critical)
+num_channels            = 16     # Number of memory channels for Phase 2 MemDTM
+k_max                   = 4      # Max banks per channel placed in LTM per epoch
+slack_scale             = 5.0    # Exponential curve steepness (°C); smaller = steeper
+mem_intensity_threshold = 0.6    # Core util < this → channel is memory-intensive
+mpki_threshold          = 15.0   # DRAM misses per kilo-instruction above which core is memory-bound
+freq_history_len        = 5      # Number of past DTM epochs of freq readings used for thrashing detection
+
+
+[scheduler/cfs_lite_runtime/dram]
+dtm              = off          # Memory-side DRAM DTM policy: off | coreMemDTM | memAdaptive
+dram_epoch       = 1000000     # Epoch (ns) at which dram policy is invoked
+
+[scheduler/cfs_lite_runtime/dram/memAdaptive]  # Only used when dtm=memAdaptive
+num_channels           = 1      # Number of memory channels
+t_warn                 = 72.0   # Channel warning temperature (°C)
+t_crit                 = 75.0   # Channel critical temperature: all banks → LPM (°C)
+k_max                  = 4      # Max banks throttled per channel per epoch
+slack_scale            = 3.0    # Exponential curve scale (°C); smaller = steeper
+mem_intensity_threshold = 0.6   # Util threshold below which channel is memory-intensive
+
+
+
+[scheduler/open_simple]
+quantum = 1000000         # Scheduler quantum in nanoseconds
+core_mask = 1             # Mask of cores on which threads can be scheduled
+interleaving = 1          # Initial thread pinning order interleaving
+
+[scheduler/open_simple/dvfs]
+logic = coreMemDTM        # Supported values: off, coreMemDTM
+dvfs_epoch = 1000000
+
+[scheduler/open_simple/dram]
+dtm = coreMemDTM          # Supported values: off, coreMemDTM
+dram_epoch = 1000000
+
+
 
 [scheduler/open]
 logic = first_unused #Set the scheduling algorithm used. Currently supported: first_unused.
-epoch = 10000000    #Set the scheduling epoch in ns; granularity at which open scheduler is called.
-queuePolicy = FIFO    #Set the queuing policy. Currently support: FIFO.
+epoch = 10000000        #Set the scheduling epoch in ns; granularity at which open scheduler is called.
+queuePolicy = FIFO      #Set the queuing policy. Currently support: FIFO.
 distribution = poisson #Set the arrival distribution of open workload. Currently supported: uniform, poisson, explicit
 distributionSeed = 815 #Set the seed for the random distribution (for repeatability). Use 0 to generate a seed. Only used with 'poisson'
-arrivalRate = 1    #Set the rate at which tasks arrive together (number of tasks that arrive together).
+arrivalRate = 1 #Set the rate at which tasks arrive together (number of tasks that arrive together).
 arrivalInterval = 10000000 #Set the (expected) interval between two arrivals in nano seconds. Only used with 'uniform', 'poisson'
 explicitArrivalTimes=0,0,0,0  # Only used with 'explicit'
 core_mask = 1             # Mask of cores on which threads can be scheduled (default: 1, all cores)
@@ -372,7 +502,7 @@ epoch = 1000000
 
 [scheduler/open/dvfs]
 logic = off  # set the DVFS algorithm used. Possible algorithms: off (no DVFS), constFreq
-logic = constFreq  # cfg:constFreq
+#logic = constFreq  # cfg:constFreq
 #logic = ondemand  # cfg:ondemand
 dvfs_epoch = 1000000
 
@@ -380,7 +510,7 @@ dvfs_epoch = 1000000
 dtm = off  # set the memory dtm algorithm used. Possible algorithms: off (no dram policy), lowpower. Dram policy requires open scheduler and constant dram perf model
 dram_epoch = 1000000
 
-[scheduler/open/dram/dtm] 
+[scheduler/open/dram/dtm]
 dtm_critical_temperature = 68
 dtm_recovered_temperature = 65
 bank_mode_trace_file = bank_mode.trace # name of the file to store the dram bank power modes
@@ -392,17 +522,40 @@ full_bank_mode_trace_file = full_bank_mode.trace # name of the file to store the
 #active_core_freq = 1.0  # cfg:1.0GHz
 #active_core_freq = 2.0  # cfg:2.0GHz
 #active_core_freq = 3.0  # cfg:3.0GHz
-active_core_freq = 4.0  # cfg:4.0GHz
+#active_core_freq = 4.0  # cfg:4.0GHz
 #idle_core_freq = 1.0  # cfg:1.0GHz
 #idle_core_freq = 2.0  # cfg:2.0GHz
 #idle_core_freq = 3.0  # cfg:3.0GHz
-idle_core_freq = 4.0  # cfg:4.0GHz
+#idle_core_freq = 4.0  # cfg:4.0GHz
 
 [scheduler/open/dvfs/ondemand]
 up_threshold = 0.7
 down_threshold = 0.3
 dtm_cricital_temperature = 80
-dtm_recovered_temperature = 78
+dtm_recovered_temperature = 7
+
+[scheduler/coreMemDTM]
+# Coarse-Grained DVFS: Defines frequency based on temp margin from T_P
+dvfs_temp_margins = 4.0, 1.5, 1.0, -1
+dvfs_frequencies_ghz = 3.6, 3.0, 2.4, 1.8, -1
+# Fine-Grained Stall Balancing: Defines how many cores (S) to stall
+# based on thermal slack (theta_C)
+sb_temp_thresholds_c = 2.0, 1.0, -1
+sb_stall_counts_s = 1, 2, 3, -1
+# Parameters for localized hotspot check
+alpha = 1    # Temp difference (T_max - T_avg) to trigger reduction
+beta = 1    # Number of stalls to reduce if hotspot is localized
+# Window for coarse DTM
+k_interval = 10         # ***********ABSENT IN THE PAPER***********
+# Memory DTM: Defines how many channels (L) to put in LPM
+# based on peak memory temperature (theta_M)
+temp_thresholds_m = 2.0, 1.0, 0.5, 0.0, -1
+channel_counts_l = 1, 2, 5, 16, -1
+core_temp_limit = 80.0  # Core temperature limit (T_P)
+core_dtm_threshold = 77.0  # Core temperature threshold to trigger DVFS (T_C)
+mem_temp_limit = 80.0   # Memory temperature limit (T_M)
+mem_dtm_threshold = 77.0   # Memory temperature threshold to trigger memory DTM (T_M)
+log_file_name = coreMemDTM_log_generic.csv
 
 
 [scheduler/pinned]
@@ -439,9 +592,9 @@ enabled = false
 
 [core_power]
 fpu = false      #Floating point unit
-rbb = false    # Result Broadcast Bus
-ren = false    # Renaming Unit
-mmu = false     # Memory Management Unit
+rbb = false     # Result Broadcast Bus
+ren = false     # Renaming Unit
+mmu = false     # Memory Management Unit
 other = false    # Others
 iw = false       # Instruction window
 fpiw = false     # FP Instr. window
@@ -461,7 +614,7 @@ ic = false       # Instr. cache
 l2 = false       # L2 cache
 l3 = false
 
-tp = true    # Total Power
+tp = true       # Total Power
 
 [core_thermal]
 enabled = true
@@ -503,3 +656,4 @@ rvalue_trace_file = rvalue_core.trace
 full_rvalue_trace_file = full_rvalue_core.trace
 state_file = rlb_state_core.trace
 delta_v_file = delta_v_core.trace
+
```

### [`config/cfs_lite_runtime.cfg`](file:///home/reze/tools/CoMeT/config/cfs_lite_runtime.cfg)

**Changes**: `+43` / `-0` lines  
**Purpose**: Standalone runtime configuration for running with SchedulerCFSLiteRuntime and thermal management enabled.

```diff
diff --git a/config/cfs_lite_runtime.cfg b/config/cfs_lite_runtime.cfg
new file mode 100755
index 00000000..eadd4802
--- /dev/null
+++ b/config/cfs_lite_runtime.cfg
@@ -0,0 +1,43 @@
+[scheduler]
+type = cfs_lite_runtime
+
+[scheduler/cfs_lite_runtime]
+target_latency = 1000000
+min_granularity = 200000
+core_mask = 1
+priority_mode = per_task
+default_priority = 0
+per_task_priorities = -5,0,5,10
+
+[scheduler/cfs_lite_runtime/dtm]
+enable_migration = false
+enable_yield = false
+
+[scheduler/cfs_lite_runtime/migration]
+logic = off
+epoch = 10000000
+
+[scheduler/cfs_lite_runtime/load_balance]
+enable = true
+epoch = 1000000
+imbalance_threshold = 2
+max_migrations_per_epoch = 1
+
+[scheduler/MTCM]
+thermal_limit_c = 80.0
+activation_temp_c = 78.0
+prediction_guard_band_c = 0.5
+dvfs_step_mhz = 200
+num_clusters = 8
+migration_max_per_epoch = 1
+migration_allow_swap = true
+fallback_measured_throttle = true
+hbm_lpm_banks = 4
+nn_p_gain_threshold = 0.0
+log_enabled = true
+log_every_n_decisions = 1
+
+nn_cores_bundle = /srv/local_btp/CoMeT-ps/ml_outputs/lightweight_thermal/NN_cores_bundle.json
+nn_hbm_bundle = /srv/local_btp/CoMeT-ps/ml_outputs/lightweight_thermal/NN_hbm_bundle.json
+nn_p_bundle = /srv/local_btp/CoMeT-ps/ml_outputs/lightweight_migration_combo_v2_trained/NN_p_bundle.json
+nn_m_bundle = /srv/local_btp/CoMeT-ps/ml_outputs/lightweight_migration_combo_v2_trained/NN_m_bundle.json
```

---

## How to Apply or Review the Unified Patch

The raw unified patch file containing all 15 files is stored at:
```bash
/home/reze/tools/CoMeT/corememdtm_implementation.diff
```

### Useful Commands:
- **View statistical summary**:
  ```bash
  git apply --stat corememdtm_implementation.diff
  ```
- **Check if patch applies cleanly to a clean clone**:
  ```bash
  git apply --check corememdtm_implementation.diff
  ```
- **Inspect specific file diffs interactively**:
  ```bash
  git diff upstream/main -- common/scheduler/policies/coreMemDTM.cc
  ```
