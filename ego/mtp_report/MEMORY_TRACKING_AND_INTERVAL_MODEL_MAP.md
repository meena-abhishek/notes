# Precise Source-Level Map: Memory Access Tracking & Interval Performance Model

This document provides a precise, source-level architectural mapping of **Memory Access Tracking** and the **Core Pipeline / Interval Performance Model** in the CoMeT / Sniper simulator codebase. All paths, class names, function names, and mechanisms are verified directly against the source tree under `common/system/`, `common/core/`, `common/performance_model/`, and `pin/`.

---

## 1. Memory Access Tracking

### 1.1 Files and Functions Implementing `MemoryTracker`

The memory tracker associates dynamically allocated memory ranges with the application call stack at allocation time, tags cache lines with the allocating site, and tracks cache hits, misses, and cross-site evictions throughout the cache hierarchy.

#### Core Header: `common/system/memory_tracker.h`
* **Class `MemoryTracker`**:
  * `MemoryTracker()`: Constructor; registers callbacks with `Config::setCacheEfficiencyCallbacks`.
  * `~MemoryTracker()`: Destructor; formats and writes the comprehensive allocation profile to `sim.memorytracker`.
  * `void logMalloc(thread_id_t thread_id, UInt64 eip, UInt64 address, UInt64 size)`: Records an allocation, maps the byte range to an `AllocationSite`, and associates it with the active call stack.
  * `void logFree(thread_id_t thread_id, UInt64 eip, UInt64 address)`: Placeholder hook for deallocations.
  * `UInt64 ce_get_owner(core_id_t core_id, UInt64 address)`: Looks up which `AllocationSite*` owns a given memory address (cache block).
  * `void ce_notify_access(UInt64 owner, Core::mem_op_t mem_op_type, HitWhere::where_t hit_where)`: Increments load/store and hit/miss counters for the given `AllocationSite*`.
  * `void ce_notify_evict(bool on_roi_end, UInt64 owner, UInt64 evictor, CacheBlockInfo::BitsUsedType bits_used, UInt32 bits_total)`: Records cross-site evictions (`evicted_by` counter).
  * Static Callback Shims:
    * `static UInt64 __ce_get_owner(UInt64 user, core_id_t core_id, UInt64 address)`
    * `static void __ce_notify_access(UInt64 user, UInt64 owner, Core::mem_op_t mem_op_type, HitWhere::where_t hit_where)`
    * `static void __ce_notify_evict(UInt64 user, bool on_roi_end, UInt64 owner, UInt64 evictor, CacheBlockInfo::BitsUsedType bits_used, UInt32 bits_total)`

* **Internal Structures in `MemoryTracker`**:
  * `struct AllocationSite`:
    * `UInt64 num_allocations`: Count of allocations from this call site.
    * `UInt64 total_size`: Total bytes allocated.
    * `UInt64 total_loads, total_stores`: Total access operations.
    * `std::vector<UInt64> hit_where_load, hit_where_store`: Counters indexed by `HitWhere::where_t` (e.g., L1I, L1D, L2, L3, DRAM).
    * `std::unordered_map<AllocationSite*, UInt64> evicted_by`: Count of times lines from this site were evicted by another site.
  * `struct Allocation`:
    * `UInt64 size`: Allocated chunk size rounded to cache lines.
    * `AllocationSite *site`: Owning site pointer.
  * `typedef std::map<UInt64, Allocation> Allocations`: Keyed by upper boundary address of the allocation for $O(\log N)$ interval lookup via `upper_bound`.
  * `typedef std::unordered_map<CallStack, AllocationSite*> AllocationSites`: Maps unique call stacks to `AllocationSite` records.

* **Inner Class `MemoryTracker::RoutineTracer`** (inherits from `::RoutineTracer`):
  * `RoutineTracer()`: Instantiates and registers `MemoryTracker` via `Sim()->setMemoryTracker(new MemoryTracker())`.
  * `~RoutineTracer()`: Destroys `MemoryTracker` via `delete Sim()->getMemoryTracker()`.
  * `void addRoutine(IntPtr eip, const char *name, const char *imgname, IntPtr offset, int column, int line, const char *filename)`
  * `bool hasRoutine(IntPtr eip)`
  * `const Routine* getRoutineInfo(IntPtr eip)`
  * `RoutineTracerThread* getThreadHandler(Thread *thread)`

* **Inner Class `MemoryTracker::RoutineTracerThread`** (inherits from `::RoutineTracerThread`):
  * `void functionEnter(IntPtr eip, IntPtr callEip)`: Pushes return address (`callEip`) onto `m_callsite_stack`.
  * `void functionExit(IntPtr eip)`: Pops address from `m_callsite_stack`.
  * `const CallStack& getCallsiteStack() const`: Returns call stack of the active thread.

#### Core Source: `common/system/memory_tracker.cc`
* Implements the logic for all methods declared in `memory_tracker.h`.
* `MemoryTracker::MemoryTracker()` registers callback thunks with `Sim()->getConfig()->setCacheEfficiencyCallbacks(...)`.
* `MemoryTracker::~MemoryTracker()` iterates over `m_allocation_sites` and serializes statistics to file `sim.memorytracker`.

#### Callback & Hook Registration Infrastructure:
* `common/system/cache_efficiency_tracker.h`: Defines types `CallbackGetOwner`, `CallbackNotifyAccess`, `CallbackNotifyEvict`, and struct `CacheEfficiencyTracker::Callbacks`.
* `common/misc/config.h` & `common/misc/config.cc`: Holds global `m_cache_efficiency_callbacks` and method `Config::setCacheEfficiencyCallbacks(...)`.
* `common/system/routine_tracer.h` & `common/system/routine_tracer.cc`:
  * `RoutineTracer::create()` factory checks config option `routine_tracer/type == "memory_tracker"` and instantiates `new MemoryTracker::RoutineTracer()`.
* `common/system/simulator.h` & `common/system/simulator.cc`:
  * Member `MemoryTracker *m_memory_tracker;`
  * Methods `Simulator::getMemoryTracker()` and `Simulator::setMemoryTracker()`.

---

### 1.2 Where `malloc` and `free` Are Intercepted

Dynamic heap allocation and deallocation are intercepted at the Pin instrumentation layer before the application executes the body of `malloc` or `free`.

#### Files Involved:
* `pin/lite/routine_replace.h`
* `pin/lite/routine_replace.cc`
* `pin/local_storage.h`
* `pin/trace_rtn.cc`

#### Interception Mechanism:
1. **Routine Discovery & Hook Insertion**:
   * File: `pin/lite/routine_replace.cc`, function `routineCallback(RTN rtn, void* v)` (lines 81–99).
   * Pin inspects every routine symbol name loaded into the process:
     ```cpp
     if (Sim()->getMemoryTracker())
     {
        if (rtn_name == "malloc" || rtn_name == "_int_malloc")
        {
           int size_pos = 0;
           if (rtn_name == "_int_malloc") size_pos = 1;

           RTN_Open(rtn);
           RTN_InsertCall(rtn, IPOINT_BEFORE, AFUNPTR(mallocBefore),
                          IARG_THREAD_ID, IARG_RETURN_IP,
                          IARG_FUNCARG_ENTRYPOINT_VALUE, size_pos, IARG_END);
           RTN_InsertCall(rtn, IPOINT_AFTER, AFUNPTR(mallocAfter),
                          IARG_THREAD_ID, IARG_FUNCRET_EXITPOINT_VALUE, IARG_END);
           RTN_Close(rtn);
        }
        if (rtn_name == "free")
        {
           RTN_Open(rtn);
           RTN_InsertCall(rtn, IPOINT_BEFORE, AFUNPTR(freeBefore),
                          IARG_THREAD_ID, IARG_RETURN_IP,
                          IARG_FUNCARG_ENTRYPOINT_VALUE, 0, IARG_END);
           RTN_Close(rtn);
        }
     }
     ```

2. **Entry Trampoline (`mallocBefore`)**:
   * File: `pin/lite/routine_replace.cc`, lines 357–361:
     ```cpp
     void mallocBefore(THREADID thread_id, ADDRINT eip, ADDRINT size)
     {
        localStore[thread_id].malloc.eip = localStore[thread_id].lastCallSite;
        localStore[thread_id].malloc.size = size;
     }
     ```
   * Stores the caller return address and requested byte size in thread-local storage (`localStore[thread_id]`).

3. **Exit Trampoline (`mallocAfter`)**:
   * File: `pin/lite/routine_replace.cc`, lines 363–370:
     ```cpp
     void mallocAfter(THREADID thread_id, ADDRINT address)
     {
        if (localStore[thread_id].malloc.size)
        {
           Sim()->getMemoryTracker()->logMalloc(
               localStore[thread_id].thread->getId(),
               localStore[thread_id].malloc.eip,
               address,
               localStore[thread_id].malloc.size);
           localStore[thread_id].malloc.size = 0;
        }
     }
     ```
   * Delivers the allocated virtual address together with the caller EIP and size into `MemoryTracker::logMalloc`.

4. **Deallocation Trampoline (`freeBefore`)**:
   * File: `pin/lite/routine_replace.cc`, lines 372–375:
     ```cpp
     void freeBefore(THREADID thread_id, ADDRINT eip, ADDRINT address)
     {
        Sim()->getMemoryTracker()->logFree(
            localStore[thread_id].thread->getId(), eip, address);
     }
     ```

5. **Call Stack Tracking**:
   * `pin/trace_rtn.cc` instruments function entries and exits (`addRtnTracer`).
   * Calls into `RoutineTracerThread::routineEnter` / `routineExit` (`common/system/routine_tracer.cc`), maintaining `m_callsite_stack`.
   * When `MemoryTracker::logMalloc` runs, it queries `tracer->getCallsiteStack()` (`common/system/memory_tracker.cc`, lines 70–71) to uniquely identify the allocation site.

---

### 1.3 Where Cache Hits, Misses, and Evictions Are Counted & Attributed

All hardware cache attribution is managed in the parametric cache controller:
* `common/core/memory_subsystem/parametric_dram_directory_msi/cache_cntlr.h`
* `common/core/memory_subsystem/parametric_dram_directory_msi/cache_cntlr.cc`
* `common/core/memory_subsystem/cache/cache_block_info.h`

Every cache block holds a 64-bit metadata tag `m_owner` representing the pointer to its owning `AllocationSite` (`cache_block_info->setOwner(...)` / `getOwner()`).

#### 1. Attribution at Line Allocation / Cache Fill (Ownership Binding)
* Function: `CacheCntlr::insertCacheBlock(IntPtr address, CacheState::cstate_t cstate, Byte* data_buf, core_id_t requester, ShmemPerfModel::Thread_t thread_num)`
* Location: `common/core/memory_subsystem/parametric_dram_directory_msi/cache_cntlr.cc`, lines 1381–1382:
  ```cpp
  if (Sim()->getConfig()->hasCacheEfficiencyCallbacks())
     cache_block_info->setOwner(
         Sim()->getConfig()->getCacheEfficiencyCallbacks().call_get_owner(requester, address));
  ```
* Flow:
  1. `call_get_owner` invokes `MemoryTracker::__ce_get_owner` -> `MemoryTracker::ce_get_owner(core_id, address)`.
  2. `MemoryTracker::ce_get_owner` executes `m_allocations.upper_bound(address)`.
  3. If `address` falls inside an active allocation boundary, it returns `(UInt64)owner` (the `AllocationSite*`).
  4. The pointer value is stored directly into the `CacheBlockInfo` metadata of the cache line.

#### 2. Attribution at Cache Access (Hits & Misses)
* Function: `CacheCntlr::processMemOpFromCore(Core::lock_signal_t lock_signal, Core::mem_op_t mem_op_type, IntPtr ca_address, UInt32 offset, Byte* data_buf, UInt32 data_length, bool modeled, bool count)`
* Location: `common/core/memory_subsystem/parametric_dram_directory_msi/cache_cntlr.cc`, lines 599–600:
  ```cpp
  if (Sim()->getConfig()->getCacheEfficiencyCallbacks().notify_access_func)
     Sim()->getConfig()->getCacheEfficiencyCallbacks().call_notify_access(
         cache_block_info->getOwner(), mem_op_type, hit_where);
  ```
* Flow:
  1. `hit_where` evaluates where the line was resolved (`HitWhere::L1_ICACHE`, `HitWhere::L1_DCACHE`, `HitWhere::L2_CACHE`, `HitWhere::DRAM_CACHE`, `HitWhere::DRAM_LOCAL`, etc.).
  2. `call_notify_access` invokes `MemoryTracker::__ce_notify_access` -> `MemoryTracker::ce_notify_access(owner, mem_op_type, hit_where)`.
  3. In `MemoryTracker::ce_notify_access` (`common/system/memory_tracker.cc`, lines 147–163):
     ```cpp
     if (owner)
     {
        AllocationSite *site = (AllocationSite*)owner;
        if (mem_op_type == Core::WRITE)
        {
           site->total_stores++;
           site->hit_where_store[hit_where]++;
        }
        else
        {
           site->total_loads++;
           site->hit_where_load[hit_where]++;
        }
     }
     ```
  * Every access, whether an L1 hit, L2 hit, or DRAM miss, increments the exact level counter in `hit_where_load` or `hit_where_store` for that allocation site.

#### 3. Attribution at Eviction (Cross-Site Interference)
* **Runtime Dynamic Evictions (LLC Level)**:
  * Function: `CacheCntlr::insertCacheBlock(...)`
  * Location: `common/core/memory_subsystem/parametric_dram_directory_msi/cache_cntlr.cc`, lines 1393–1400:
    ```cpp
    if (!m_next_cache_cntlr && !evict_block_info.hasOption(CacheBlockInfo::WARMUP) &&
        Sim()->getConfig()->hasCacheEfficiencyCallbacks())
    {
       Sim()->getConfig()->getCacheEfficiencyCallbacks().call_notify_evict(
           false,
           evict_block_info.getOwner(),
           cache_block_info->getOwner(),
           evict_block_info.getUsage(),
           getCacheBlockSize() >> CacheBlockInfo::BitsUsedOffset);
    }
    ```
  * Flow:
    1. Triggers at the Last-Level Cache (when `!m_next_cache_cntlr`).
    2. Identifies the evicted line's owner (`evict_block_info.getOwner()`) and the newly incoming line's owner (`cache_block_info->getOwner()`).
    3. In `MemoryTracker::ce_notify_evict` (`common/system/memory_tracker.cc`, lines 165–175):
       ```cpp
       AllocationSite *site = (AllocationSite*)owner;
       AllocationSite *evictor_site = (AllocationSite*)evictor;
       site->evicted_by[evictor_site]++;
       ```
    * Records how many times lines allocated by `evictor_site` displaced lines allocated by `site`.

* **End of ROI Cache Walk**:
  * Function: `CacheCntlr::walkUsageBits()` (`cache_cntlr.cc`, lines 1072–1087).
  * Registered as `HOOK_ROI_END` hook in `CacheCntlr::CacheCntlr` (`cache_cntlr.cc`, line 150).
  * Iterates across all sets and ways of the LLC at ROI end, calling `call_notify_evict(true, block_info->getOwner(), 0, ...)` with `on_roi_end = true` to log final residency.

---

### 1.4 Exact Call Chain: Load/Store Instruction to Counter Increment

Depending on configuration (`perf_model/core/interval_timer/issue_memops_at_dispatch`), memory operations are initiated either at decode time or at dispatch/overlap time. In both cases, the call chain converges at `Core::accessMemory`:

```
1. Instruction Execution Loop:
   PerformanceModel::iterate()                                                [common/performance_model/performance_model.cc:294]
   └── MicroOpPerformanceModel::handleInstruction(DynamicInstruction *dynins) [common/performance_model/performance_models/micro_op_performance_model.cc:153]

2. Memory Operation Dispatching:
   [Option A: issue_memops_at_dispatch == false (immediate fetch issue)]
   dynins->accessMemory(Core *core)                                           [common/performance_model/dynamic_instruction.cc:42]
   └── Core::accessMemory(...)                                                [common/core/core.cc:462]

   [Option B: issue_memops_at_dispatch == true (issued in interval window)]
   IntervalPerformanceModel::simulate(insts)                                  [common/performance_model/performance_models/interval_performance_model.cc:24]
   └── IntervalTimer::simulate(insts)                                         [common/performance_model/performance_models/interval_performance_model/interval_timer.cc:180]
       └── IntervalTimer::dispatchWindow()                                    [common/performance_model/performance_models/interval_performance_model/interval_timer.cc:225]
           ├── IntervalTimer::dispatchInstruction(micro_op, ...)              [common/performance_model/performance_models/interval_performance_model/interval_timer.cc:356]
           │   └── IntervalTimer::issueMemOp(micro_op)                        [common/performance_model/performance_models/interval_performance_model/interval_timer.cc:331]
           │       └── Core::accessMemory(...)                                [common/core/core.cc:462]
           └── [Or during Long-Latency Load Window Block:]
               IntervalTimer::blockWindow()                                   [common/performance_model/performance_models/interval_performance_model/interval_timer.cc:583]
               └── IntervalTimer::issueMemOp(micro_op)                        [common/performance_model/performance_models/interval_performance_model/interval_timer.cc:678]
                   └── Core::accessMemory(...)                                [common/core/core.cc:462]

3. Memory Subsystem Routing:
   Core::accessMemory(...)                                                    [common/core/core.cc:462]
   └── Core::initiateMemoryAccess(MemComponent::L1_DCACHE, ...)               [common/core/core.cc:280]
       └── MemoryManager::coreInitiateMemoryAccess(...)                       [common/core/memory_subsystem/parametric_dram_directory_msi/memory_manager.cc:418]

4. Cache Controller Lookup & Tagging:
   CacheCntlr::processMemOpFromCore(...)                                      [common/core/memory_subsystem/parametric_dram_directory_msi/cache_cntlr.cc:317]
   ├── [On Cache Miss / Fill:]
   │   CacheCntlr::insertCacheBlock(...)                                      [common/core/memory_subsystem/parametric_dram_directory_msi/cache_cntlr.cc:1363]
   │   ├── CacheEfficiencyTracker::Callbacks::call_get_owner(...)            [common/system/cache_efficiency_tracker.h:20]
   │   │   └── MemoryTracker::__ce_get_owner(...)                             [common/system/memory_tracker.h:94]
   │   │       └── MemoryTracker::ce_get_owner(core_id, address)              [common/system/memory_tracker.cc:127]
   │   │           └── Returns (UInt64)AllocationSite* (cached in CacheBlockInfo::m_owner)
   │   └── [On Eviction at LLC:]
   │       CacheEfficiencyTracker::Callbacks::call_notify_evict(...)          [common/system/cache_efficiency_tracker.h:23]
   │       └── MemoryTracker::__ce_notify_evict(...)                          [common/system/memory_tracker.h:98]
   │           └── MemoryTracker::ce_notify_evict(...)                        [common/system/memory_tracker.cc:165]
   │               └── site->evicted_by[evictor_site]++                       [common/system/memory_tracker.cc:173]
   │
5. Cache Access & Hit/Miss Attribution Callback:
   CacheCntlr::processMemOpFromCore (line 600)
   └── CacheEfficiencyTracker::Callbacks::call_notify_access(...)             [common/system/cache_efficiency_tracker.h:21]
       └── MemoryTracker::__ce_notify_access(...)                             [common/system/memory_tracker.h:96]
           └── MemoryTracker::ce_notify_access(owner, mem_op_type, hit_where) [common/system/memory_tracker.cc:147]
               ├── If WRITE:
               │   ├── site->total_stores++                                   [common/system/memory_tracker.cc:154]
               │   └── site->hit_where_store[hit_where]++                     [common/system/memory_tracker.cc:155]
               └── If READ / READ_EX:
                   ├── site->total_loads++                                    [common/system/memory_tracker.cc:159]
                   └── site->hit_where_load[hit_where]++                      [common/system/memory_tracker.cc:160]
```

---

## 2. Core Pipeline & Interval Performance Model

### 2.1 Files Implementing the Interval Performance Model

The interval performance model abstracts superscalar out-of-order execution into discrete analytical intervals bounded by disruptive miss/stall events.

#### Core Model Classes:
* **`common/performance_model/performance_models/interval_performance_model.h`**
* **`common/performance_model/performance_models/interval_performance_model.cc`**
  * Class `IntervalPerformanceModel`: Inherits from `MicroOpPerformanceModel`. Connects the core simulator loop to `IntervalTimer`.

* **`common/performance_model/performance_models/interval_performance_model/interval_timer.h`**
* **`common/performance_model/performance_models/interval_performance_model/interval_timer.cc`**
  * Class `IntervalTimer`: Core analytical execution engine. Simulates the instruction window, calculates variable dispatch rate, models execution port contention, calculates critical path, detects disruptive interval events, and evaluates Memory-Level Parallelism (MLP) via `blockWindow()`.

* **`common/performance_model/performance_models/interval_performance_model/windows.h`**
* **`common/performance_model/performance_models/interval_performance_model/windows.cc`**
  * Class `Windows`: Maintains the circular double-sized instruction window (`m_double_window`). Tracks current window entries (active ROB) and old window entries (dispatched/committed instructions that define the critical path).
  * Struct `Windows::WindowEntry`: Wraps a `DynamicMicroOp*` with timestamps (`dispatchTime`, `execTime`, `fetchTime`), dependency flags (`dependent`, `overlapFlags`), and critical path contributions (`cpContr`).
  * Class `Windows::Iterator`: Circular window iterator.

* **`common/performance_model/performance_models/interval_performance_model/interval_contention.h`**
* **`common/performance_model/performance_models/interval_performance_model/interval_contention_nehalem.h` & `.cc`**
* **`common/performance_model/performance_models/interval_performance_model/interval_contention_boom_v1.h` & `.cc`**
  * Class `IntervalContention`: Models micro-op execution port binding and port contention (e.g., Intel Nehalem or RISC-V BOOM execution units).

#### Foundation Pipeline & Micro-op Classes:
* **`common/performance_model/performance_models/micro_op_performance_model.h` & `.cc`**
  * Base class `MicroOpPerformanceModel`: Fetches, decodes, and expands macro-instructions into micro-ops; models L1-I cache misses and branch predictor queries; manages per-thread micro-op allocation and squashing.
* **`common/performance_model/performance_model.h` & `.cc`**
  * Base class `PerformanceModel`: Manages simulation time (`m_elapsed_time`), instruction queuing (`m_instruction_queue`), clock skew synchronization, and fast-forward switching.
* **`common/performance_model/dynamic_instruction.h` & `.cc`**
  * Class `DynamicInstruction`: Dynamic instance of an instruction from trace/frontend with branch results and memory operands.
* **`common/performance_model/performance_models/micro_op/dynamic_micro_op.h` & `.cc`**
  * Class `DynamicMicroOp`: Dynamic micro-operation holding address, latency, branch status, cache hit locations, and producer dependencies.
* **`common/performance_model/performance_models/micro_op/micro_op.h` & `.cc`**
  * Class `MicroOp`: Static micro-op template defining type (load, store, execute, branch), registers, and execution ports.
* **`common/performance_model/performance_models/micro_op/register_dependencies.h` & `.cc`**
  * Class `RegisterDependencies`: Tracks producer-consumer register dependencies using scoreboards.
* **`common/performance_model/performance_models/micro_op/memory_dependencies.h` & `.cc`**
  * Class `MemoryDependencies`: Tracks load-after-store and store-after-store dependencies using memory addresses.
* **`common/performance_model/performance_models/core_model/core_model.h` & `.cc`**
  * Class `CoreModel`: Architectural parameter database (dispatch width, window size, bypass latencies, long latency cutoff).

---

### 2.2 Main Pipeline Stages and Function Mapping

In the interval model, superscalar out-of-order execution is structured into five distinct phases:

```
┌──────────────────────────────────────────────────────────────────────────────────────────────────┐
│ 1. FETCH & DECODE                                                                                │
│    MicroOpPerformanceModel::handleInstruction()                                                  │
│    ├── Core::readInstructionMemory() -> L1-I cache lookup & latency assignment                  │
│    ├── DynamicInstruction::getBranchCost() -> Branch predictor evaluation                       │
│    └── CoreModel::createDynamicMicroOp() -> Static MicroOp to DynamicMicroOp expansion           │
└──────────────────────────────────────────────────┬───────────────────────────────────────────────┘
                                                   │
┌──────────────────────────────────────────────────▼───────────────────────────────────────────────┐
│ 2. RENAME & WINDOW ALLOCATION (ROB Enqueue)                                                      │
│    IntervalPerformanceModel::simulate() -> IntervalTimer::simulate()                             │
│    └── Windows::add(DynamicMicroOp*)                                                             │
│        ├── RegisterDependencies::addInstruction() -> RAW register dependency linking             │
│        └── MemoryDependencies::addInstruction()   -> RAW memory address dependency linking       │
└──────────────────────────────────────────────────┬───────────────────────────────────────────────┘
                                                   │
┌──────────────────────────────────────────────────▼───────────────────────────────────────────────┐
│ 3. DISPATCH & ISSUE RATE CALCULATION                                                             │
│    IntervalTimer::dispatchWindow()                                                               │
│    ├── IntervalTimer::calculateCurrentDispatchRate()                                             │
│    │   └── IPC = OldWindowLength / EffectiveCriticalPathLength + Remainder                       │
│    └── Iterates up to MIN(dispatch_width, dispatch_rate) micro-ops per cycle                     │
└──────────────────────────────────────────────────┬───────────────────────────────────────────────┘
                                                   │
┌──────────────────────────────────────────────────▼───────────────────────────────────────────────┐
│ 4. EXECUTE & MEMORY ACCESS                                                                       │
│    IntervalTimer::dispatchInstruction()                                                          │
│    ├── IntervalTimer::issueMemOp() -> Core::accessMemory() (if not pre-issued at fetch)          │
│    ├── IntervalTimer::getMaxProducerExecTime() -> Data dependency resolution                     │
│    └── ContentionModel::getCompletionTime() -> Execution port / functional unit contention       │
└──────────────────────────────────────────────────┬───────────────────────────────────────────────┘
                                                   │
┌──────────────────────────────────────────────────▼───────────────────────────────────────────────┐
│ 5. CRITICAL PATH & INTERVAL BOUNDARY COMMIT                                                      │
│    IntervalTimer::updateCriticalPath()                                                           │
│    ├── If Normal / Short-Latency: Windows::updateCriticalPathTail() (Smooth progress)            │
│    └── If Disruptive Event:                                                                      │
│        ├── I-Cache Miss       -> Stalls dispatch by icache_latency; clears old window            │
│        ├── Branch Mispredict  -> Stalls by branch penalty + resolution latency; clears old window│
│        ├── Serializing/Fence  -> Flushes pipeline and waits for drain                            │
│        └── Long-Latency Load  -> IntervalTimer::blockWindow()                                    │
│                                  ├── Freezes ROB commit                                          │
│                                  ├── Scans window for independent loads (MLP pre-issuing)        │
│                                  └── Adds full miss latency to CPI stack                         │
└──────────────────────────────────────────────────────────────────────────────────────────────────┘
```

#### Detailed Stage Breakdown:

| Pipeline Phase | Primary Classes | Primary Functions | Description |
| :--- | :--- | :--- | :--- |
| **1. Fetch & Decode** | `MicroOpPerformanceModel`, `Core` | `MicroOpPerformanceModel::handleInstruction`<br>`Core::readInstructionMemory` | Reads instructions from trace queue. Queries L1-I cache; annotates first micro-op with I-cache latency. Queries branch predictor. Deconstructs instruction into `DynamicMicroOp`s. |
| **2. Rename & Window Enqueue** | `Windows`, `RegisterDependencies`, `MemoryDependencies` | `Windows::add`<br>`RegisterDependencies::addInstruction`<br>`MemoryDependencies::addInstruction` | Assigns sequence number. Resolves data dependencies against active producers in window. Places micro-op in circular `m_double_window`. |
| **3. Dispatch & Rate Control** | `IntervalTimer`, `Windows` | `IntervalTimer::simulate`<br>`IntervalTimer::dispatchWindow`<br>`IntervalTimer::calculateCurrentDispatchRate` | Enforces window fullness. Calculates dynamic IPC based on critical path of previous window: $IPC = \frac{W_{old}}{CP_{eff}}$. Dispatches micro-ops up to calculated rate. |
| **4. Execute & Memory** | `IntervalTimer`, `Core`, `IntervalContention` | `IntervalTimer::dispatchInstruction`<br>`IntervalTimer::issueMemOp`<br>`IntervalTimer::getMaxProducerExecTime` | Evaluates producer completion time. Issues memory operations (`Core::accessMemory`). Models execution port and bypass latencies. Assigns `execTime`. |
| **5. Critical Path & Commit** | `IntervalTimer`, `Windows` | `IntervalTimer::updateCriticalPath`<br>`Windows::updateCriticalPathTail`<br>`Windows::clearOldWindow`<br>`IntervalTimer::blockWindow` | Evaluates if operation extends the critical path or blocks the window. Handles disruptive interval events (branch mispredicts, I-cache misses, long latency misses). Retires micro-ops from window. |

---

### 2.3 How a Memory Operation Flows Through the Interval Model

A memory instruction undergoes a specialized lifecycle through the interval model:

#### 1. Generation & Micro-Op Specialization
* The macro-instruction is parsed by `InstructionDecoder` into one or more memory micro-ops (`m_current_uops`).
* Micro-ops have flags `isLoad()` or `isStore()`, memory target address `Memory::Access`, and access byte size.

#### 2. Issuing Strategy (Configuration Branch)
The point at which memory access is issued to the memory hierarchy depends on `perf_model/core/interval_timer/issue_memops_at_dispatch`:
* **Mode 1: Issue at Fetch (`issue_memops_at_dispatch == false`)**:
  * Called in `MicroOpPerformanceModel::handleInstruction` via `dynins->accessMemory(getCore())`.
  * `Core::accessMemory` executes immediately, traversing L1, L2, L3, and DRAM.
  * Returned latency and `HitWhere` are recorded directly in `DynamicMicroOp::m_exec_latency` and `m_dcache_hit_where`.
  * When the micro-op enters the interval timer, its latency is already known.
* **Mode 2: Issue at Dispatch (`issue_memops_at_dispatch == true`)**:
  * Memory access is **not** performed during fetch/decode.
  * In `MicroOpPerformanceModel::handleInstruction`, `dcache_hit_where` remains `HitWhere::UNKNOWN`.
  * Memory access is deferred until the micro-op is dispatched (`IntervalTimer::dispatchInstruction` -> `IntervalTimer::issueMemOp`), or until it is issued ahead of time by `IntervalTimer::blockWindow()`.

#### 3. Enqueue & Dependency Resolution in Window
* In `Windows::add(DynamicMicroOp* microOp)`:
  * For loads: `MemoryDependencies` checks if an earlier uncommitted store in the window matches the memory address. If so, a store-to-load dependency is established.
  * Address dependency mask `m_mem_dep_mask` (cache-line granularity) is applied.

#### 4. Execution & Latency Evaluation in Dispatch
* In `IntervalTimer::dispatchInstruction(micro_op, continue_dispatching)`:
  1. `issueMemOp(micro_op)` is invoked (if latency was not already resolved at fetch).
  2. Input operand readiness is evaluated:
     `max_producer_exec_time = getMaxProducerExecTime(micro_op);`
  3. Dispatch cycle is computed:
     `dispatch_cycle = std::max(max_producer_exec_time, m_windows->getCriticalPathHead());`

#### 5. Short Latency Hit vs. Long Latency Miss (ROB Stall & MLP)
Execution branches based on whether the load latency exceeds the ROB window threshold:
* **Case A: Short-Latency Load (L1 / L2 Hit)**:
  * Load latency does not exceed `cutoff` (`m_core_model->getLongLatencyCutoff()`).
  * Port contention is evaluated: `m_loadstore_contention.getCompletionTime(sched_cycle, dcache_latency)`.
  * `micro_op.setExecTime(...)` is updated.
  * `updateCriticalPath(micro_op, latency)` advances the critical path tail smoothly:
    `m_windows->updateCriticalPathTail(micro_op);`
  * Execution continues without blocking the window.

* **Case B: Long-Latency Load (LLC / DRAM Miss)**:
  * The latency exceeds the ROB cutoff. In physical hardware, the load reaches the head of the ROB, cannot commit, and causes the ROB to fill up and block dispatch.
  * In the interval model:
    1. Execution cycle is aligned to critical path tail:
       `micro_op.setExecTime(m_windows->getCriticalPathTail());`
    2. Old window is cleared up to miss completion:
       `m_windows->clearOldWindow(micro_op.getExecTime() + long_latency_load_latency);`
    3. **Window Blocking & MLP Discovery (`IntervalTimer::blockWindow()`)**:
       * `IntervalTimer::blockWindow()` scans forward across all remaining instructions in the active ROB window (`m_windows->getWindowIterator()`).
       * Instructions data-dependent on the missing load are marked `DATA_DEP` (`micro_op.setDataDependent()`).
       * Independent loads (`!micro_op.isDependent()`) that do not have prior memory barriers are discovered.
       * For these independent loads, `blockWindow()` immediately issues the memory request via `issueMemOp(micro_op)`!
       * This accurately simulates **Memory-Level Parallelism (MLP)**: multiple DRAM misses outstanding simultaneously while the ROB is stalled!
       * Micro-ops that overlap with the miss are tagged (`DCACHE_OVERLAP`, `ICACHE_OVERLAP`, `BPRED_OVERLAP`).
    4. CPI counters are updated:
       `m_cpiLongLatency += long_latency_load_latency * micro_op.getPeriod();`
       `m_cpiDataCache[hit_where] += long_latency_load_latency * micro_op.getPeriod();`

#### 6. Retirement & Drain
* The critical path head advances beyond the miss event.
* As future instructions are dispatched, older entries are drained from `m_double_window` via `Windows::dispatchInstruction()` and `Windows::clearOldWindow()`.

---

## 3. Comprehensive File and Symbol Reference

| Subsystem | File Path | Important Classes | Key Functions / Responsibilities |
| :--- | :--- | :--- | :--- |
| **Tracker** | `common/system/memory_tracker.h` | `MemoryTracker`<br>`MemoryTracker::RoutineTracer`<br>`MemoryTracker::RoutineTracerThread` | Manages allocation ranges, call stacks, ownership lookup, access and eviction notifications. |
| **Tracker** | `common/system/memory_tracker.cc` | `MemoryTracker` | Implements `logMalloc`, `logFree`, `ce_get_owner`, `ce_notify_access`, `ce_notify_evict`, and `sim.memorytracker` dumper. |
| **Tracker** | `common/system/cache_efficiency_tracker.h` | `CacheEfficiencyTracker::Callbacks` | Defines function pointer contracts `CallbackGetOwner`, `CallbackNotifyAccess`, `CallbackNotifyEvict`. |
| **Tracker** | `common/system/routine_tracer.h`<br>`common/system/routine_tracer.cc` | `RoutineTracer`<br>`RoutineTracerThread` | Base call-stack tracer, ROI enter/exit hooks, symbol resolution, and tracer factory. |
| **Pin Interceptor**| `pin/lite/routine_replace.h`<br>`pin/lite/routine_replace.cc` | Pin Instrumentation Probes | `routineCallback`, `mallocBefore`, `mallocAfter`, `freeBefore`. Intercepts heap calls via Pin RTN hooks. |
| **Pin Interceptor**| `pin/trace_rtn.h`<br>`pin/trace_rtn.cc` | Routine Profiler | `addRtnTracer`: Instruments function calls and returns to maintain the active call stack. |
| **Memory / Cache** | `common/core/core.h`<br>`common/core/core.cc` | `Core` | `accessMemory`, `initiateMemoryAccess`, `readInstructionMemory`: Entry points into memory subsystem from pipeline. |
| **Memory / Cache** | `common/core/memory_subsystem/parametric_dram_directory_msi/memory_manager.h`<br>`.../memory_manager.cc` | `MemoryManager` | `coreInitiateMemoryAccess`: Routes CPU core memory operations to appropriate cache controller. |
| **Memory / Cache** | `common/core/memory_subsystem/parametric_dram_directory_msi/cache_cntlr.h`<br>`.../cache_cntlr.cc` | `CacheCntlr` | `processMemOpFromCore`: Cache tag lookup, hit/miss detection, calls `notify_access_func`.<br>`insertCacheBlock`: Inserts line, calls `call_get_owner` and `call_notify_evict`.<br>`walkUsageBits`: ROI end cache residency walker. |
| **Memory / Cache** | `common/core/memory_subsystem/cache/cache_block_info.h` | `CacheBlockInfo` | Stores cache block tags, coherency state, usage bitmask, and 64-bit `m_owner` pointer. |
| **Interval Model** | `common/performance_model/performance_models/interval_performance_model.h`<br>`.../interval_performance_model.cc` | `IntervalPerformanceModel` | Top-level interval model wrapper connecting `MicroOpPerformanceModel` to `IntervalTimer`. |
| **Interval Model** | `common/performance_model/performance_models/interval_performance_model/interval_timer.h`<br>`.../interval_timer.cc` | `IntervalTimer` | Analytical interval engine: `simulate`, `dispatchWindow`, `dispatchInstruction`, `issueMemOp`, `blockWindow`, `updateCriticalPath`. |
| **Interval Model** | `common/performance_model/performance_models/interval_performance_model/windows.h`<br>`.../windows.cc` | `Windows`<br>`Windows::WindowEntry`<br>`Windows::Iterator` | Double-sized instruction window (`m_double_window`), critical path head/tail tracking, window blocking flags. |
| **Interval Model** | `common/performance_model/performance_models/interval_performance_model/interval_contention.h` | `IntervalContention` | Models functional unit port contention for superscalar issue ports. |
| **Micro-op Base** | `common/performance_model/performance_models/micro_op_performance_model.h`<br>`.../micro_op_performance_model.cc` | `MicroOpPerformanceModel` | `handleInstruction`: Instruction fetch/decode, I-cache lookup, branch evaluation, uop expansion, uop squashing. |
| **Micro-op Base** | `common/performance_model/performance_model.h`<br>`.../performance_model.cc` | `PerformanceModel` | Base performance model: `iterate`, `queueInstruction`, `synchronize`, clock skew management. |
| **Micro-op Base** | `common/performance_model/dynamic_instruction.h`<br>`.../dynamic_instruction.cc` | `DynamicInstruction` | `accessMemory`: Issues memory accesses for macro-instructions when configured for fetch-time issue. |
| **Micro-op Base** | `common/performance_model/performance_models/micro_op/dynamic_micro_op.h`<br>`.../dynamic_micro_op.cc` | `DynamicMicroOp` | Holds per-uop dynamic execution state: latency, hit location, address, dependency links. |
| **Micro-op Base** | `common/performance_model/performance_models/micro_op/register_dependencies.h`<br>`.../register_dependencies.cc` | `RegisterDependencies` | Scoreboard tracking RAW register dependencies across micro-ops in the active window. |
| **Micro-op Base** | `common/performance_model/performance_models/micro_op/memory_dependencies.h`<br>`.../memory_dependencies.cc` | `MemoryDependencies` | Address table tracking store-to-load forwarding and memory ordering dependencies. |
| **Core Architecture**| `common/performance_model/performance_models/core_model/core_model.h`<br>`.../core_model.cc` | `CoreModel` | Architectural specifications: dispatch width, window size, execution latencies, long latency load cutoff. |

---

## 4. Visual Stage and Data-Flow Diagrams

### 4.1 Instruction → Memory Access → Tracker Interaction

```mermaid
sequenceDiagram
    autonumber
    participant Pin as Pin Tool (routine_replace)
    participant Core as Core / MemoryManager
    participant IT as IntervalTimer / Windows
    participant CC as CacheCntlr (L1D / LLC)
    participant MT as MemoryTracker

    Note over Pin,MT: Phase 1: Allocation Interception & Setup
    Pin->>Pin: Intercept malloc(size) at IPOINT_BEFORE (mallocBefore)
    Pin->>Pin: Intercept malloc return at IPOINT_AFTER (mallocAfter)
    Pin->>MT: logMalloc(thread_id, eip, addr, size)
    MT->>MT: Capture CallStack via RoutineTracerThread
    MT->>MT: Record range [lower, upper) -> AllocationSite in m_allocations

    Note over Core,MT: Phase 2: Instruction Memory Access Flow
    IT->>Core: accessMemory(Core::READ, addr, size)
    Core->>Core: initiateMemoryAccess(MemComponent::L1_DCACHE)
    Core->>CC: processMemOpFromCore(L1_DCACHE, addr)

    alt Cache Miss (Line Insertion)
        CC->>CC: insertCacheBlock(addr)
        CC->>MT: call_get_owner(requester, addr) [ce_get_owner]
        MT->>MT: Lookup addr in m_allocations map
        MT-->>CC: Return (UInt64)AllocationSite*
        CC->>CC: cache_block_info->setOwner(owner)
        opt LLC Eviction Occurs
            CC->>MT: call_notify_evict(false, evict_owner, new_owner) [ce_notify_evict]
            MT->>MT: evict_site->evicted_by[new_site]++
        end
    end

    Note over CC,MT: Phase 3: Access Counting & Attribution
    CC->>CC: Determine hit_where (L1D, L2, L3, DRAM)
    CC->>MT: call_notify_access(owner, mem_op_type, hit_where) [ce_notify_access]
    alt Write Operation
        MT->>MT: site->total_stores++
        MT->>MT: site->hit_where_store[hit_where]++
    else Read Operation
        MT->>MT: site->total_loads++
        MT->>MT: site->hit_where_load[hit_where]++
    end
```

### 4.2 Memory Operation Flow Through the Interval Model

```mermaid
flowchart TD
    subgraph Decode ["1. Decode & Fetch Phase"]
        A["DynamicInstruction from Queue"] --> B["MicroOpPerformanceModel::handleInstruction"]
        B --> C["Core::readInstructionMemory (L1-I Cache)"]
        B --> D{"issue_memops_at_dispatch?"}
        D -- "false" --> E["dynins->accessMemory() <br> (Issue memory access immediately)"]
        D -- "true" --> F["Decline immediate issue <br> (Set hit_where = UNKNOWN)"]
    end

    subgraph WindowAlloc ["2. Window Allocation Phase"]
        E --> G["Windows::add(microOp)"]
        F --> G
        G --> H["Resolve Register & Memory Dependencies"]
        H --> I["Enqueue into m_double_window"]
    end

    subgraph Dispatch ["3. Dispatch & Issue Phase"]
        I --> J["IntervalTimer::simulate()"]
        J --> K["IntervalTimer::dispatchWindow()"]
        K --> L["calculateCurrentDispatchRate() <br> IPC = W_old / CP_eff"]
        L --> M["IntervalTimer::dispatchInstruction()"]
        M --> N{"Is Memory Op & <br> hit_where == UNKNOWN?"}
        N -- "Yes" --> O["IntervalTimer::issueMemOp() <br> -> Core::accessMemory()"]
        N -- "No" --> P["Use Pre-computed Latency"]
    end

    subgraph CriticalPath ["4. Execution & ROB Block Analysis"]
        O --> Q{"Is Load & <br> Latency > LLL Cutoff?"}
        P --> Q
        Q -- "No (L1/L2 Hit)" --> R["Model Port Contention <br> micro_op.setExecTime()"]
        R --> S["Windows::updateCriticalPathTail() <br> (Normal dispatch continues)"]
        Q -- "Yes (LLC/DRAM Miss)" --> T["IntervalTimer::blockWindow() <br> (Freeze ROB Commit)"]
        T --> U["Scan Window for Independent Loads"]
        U --> V["Pre-issue Independent Loads <br> issueMemOp() (Model MLP)"]
        T --> W["Clear Old Window & <br> Add Miss Latency to CPI Stack"]
    end
```
