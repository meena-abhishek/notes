

  The multi-level Dynamic Voltage and Frequency Scaling (DVFS) mechanism has been implemented for MemDTM within the coreMemDTM
  policy. All changes strictly adhered to the constraint of preserving previous code (keeping previous versions in comments without
  deleting anything) and only introducing necessary parameters.

  A comprehensive markdown report has been written to MEMDTM_DVFS_IMPLEMENTATION.md.
  ──────
  ### 1. Voltage / Frequency (V/F) Levels & Trigger Temperatures

  In CoMeT (derived from scripts/energystats.py:21-32 and scripts/memTherm_core.py:779-792), operating voltage V scales with
  frequency f according to:

                 ⎛ f  ⎞
    V(f) = 0.6 + ⎜────⎟ × 0.8 V
                 ⎜f   ⎟
                 ⎝ max⎠

  (where f_{max} = 4000 MHz, f_{min} = 1000 MHz, and T_M = mem_temp_limit = 80.0°C)

   Operating State     │ … │ Memory Trigger … │ Thermal… │ Core Frequency (f) │ Core V… │ Throttling Action
  ─────────────────────┼───┼──────────────────┼──────────┼────────────────────┼─────────┼──────────────────────────────────────────
   Normal / Baseline   │ — │ T_{mem} < 78.0°C │ > 2.0°C  │ 4.0 GHz (4000 MHz) │ 1.40 V  │ Unthrottled baseline frequency
   MemDTM DVFS Level 1 │ 1 │ T_{mem} ≥ 78.0°C │ ≤ 2.0°C  │ 3.0 GHz (3000 MHz) │ 1.20 V  │ Moderate throttling: -1.0 GHz, -0.20 V
   MemDTM DVFS Level 2 │ 2 │ T_{mem} ≥ 79.0°C │ ≤ 1.0°C  │ 2.0 GHz (2000 MHz) │ 1.00 V  │ Aggressive throttling: -2.0 GHz, -0.40 V
   MemDTM DVFS Level 3 │ 3 │ T_{mem} ≥ 80.0°C │ ≤ 0.0°C  │ 1.0 GHz (1000 MHz) │ 0.80 V  │ Critical floor clamp to f_{min}: -3.0
                       │   │                  │          │                    │         │ GHz, -0.60 V

  │ Trigger Condition: Activated when m_dtmManager->getLastDecision() == MEMORY (coordinated arbitration determined that the memory
  │ subsystem has less thermal slack than the compute cores) or when T_{mem_max} ≥ T_M (emergency memory limit breached).
  ──────
  ### 2. Configuration Parameters Added

  Added under [scheduler/coreMemDTM] in config/base.cfg:550-560 and test/thermal_example/sim.cfg:635-640:

    # Memory DTM DVFS: Defines core frequency scaling levels when applying memDTM
    # based on peak memory temperature margin from mem_temp_limit (T_M = 80.0 C)
    # Level 1: T_mem >= 78.0 C (margin 2.0 C below T_M) -> 3.0 GHz, 1.20 V
    # Level 2: T_mem >= 79.0 C (margin 1.0 C below T_M) -> 2.0 GHz, 1.00 V
    # Level 3: T_mem >= 80.0 C (margin 0.0 C below T_M) -> 1.0 GHz, 0.80 V
    mem_dvfs_temp_margins = 2.0, 1.0, 0.0, -1
    mem_dvfs_frequencies_ghz = 3.0, 2.0, 1.0, -1
  ──────
  ### 3. Summary of Code Changes Across Appropriate Files

  1. **common/scheduler/policies/coreMemDTM.h:24-95**:
      • Preserved original 12-argument DVFSCoreMem constructor for backward compatibility.
      • Declared extended constructor supporting mem_dvfs_temp_margins and mem_dvfs_frequencies.
      • Added private members m_mem_dvfs_temp_margins, m_mem_dvfs_frequencies, and member method get_mem_dvfs_frequency.
  2. **common/scheduler/policies/coreMemDTM.cc**:
      • DtmStateManager::makeCoordinatedDecision: Kept previous disabled code in comments; active coordinated arbitration between
      core slack and memory slack to allow lastAction = MEMORY.
      • Constructors: Provided delegating 12-argument constructor and 14-argument constructor with defaults.
      • DVFSCoreMem::getFrequencies: Gathers peak memory temperature T_{mem_max} and applies MemDTM DVFS when lastDecision ==
      MEMORY || T_mem_max >= memTempLimit, capping core frequencies with min(fᵢ, f_{mem_target}). Previous code preserved in
      comments.
      • DVFSCoreMem::get_mem_dvfs_frequency: Evaluates T_{mem_max} against T_M - marginᵢ and returns the appropriate level
      frequency.
      • DramCoreMem::getNewBankModes: Kept previous code in comments; active Round-Robin Low Power Mode (LPM) channel throttling.
  3. **common/scheduler/scheduler_open_simple.cc:215-270**:
      • Kept previous new DVFSCoreMem(...) invocation commented.
      • Parses mem_dvfs_temp_margins and mem_dvfs_frequencies_ghz from configuration and passes them to DVFSCoreMem.
  4. **common/scheduler/scheduler_cfs_lite_runtime.cc:780-825**:
      • Kept previous new DVFSCoreMem(...) invocation commented.
      • Parses mem_dvfs_temp_margins and mem_dvfs_frequencies_ghz from configuration and passes them to DVFSCoreMem.
  5. **config/base.cfg:550-560 & test/thermal_example/sim.cfg:635-640**:
      • Configured mem_dvfs_temp_margins and mem_dvfs_frequencies_ghz. All pre-existing parameters preserved intact.

  ──────
  ### 4. Build and Verification

  The entire codebase was compiled with make -j4. Both lib/libcarbon_sim.a and lib/sniper compiled and linked cleanly with exit
  code 0.