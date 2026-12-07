# New Normalized Comparison Graphs

This folder contains the two clean, publication-ready graphs requested by the user, evaluating the three HBM2 thermal management strategies (`dvfs`, `no_dtm`, `dvfs_lpm`):

1. **[`normalized_execution_time.png`](file:///home/isagi/tools/new_graphs/normalized_execution_time.png)**:
   - Grouped bar chart comparing Normalized Simulated Execution Time (ms) across all 4 workloads (`rad`, `sra`, `wa`, `str`) plus the Average (Mean).
   - Workloads are normalized by retired instruction count ($T_{\text{norm}} = T_{\text{sim}} \times \frac{I_{\text{ref}}}{I_{\text{actual}}}$) to eliminate multi-application restart harness skew in `str`.
   - Each bar displays the exact execution time in milliseconds and the relative speedup factor compared to baseline `dvfs`.

2. **[`temp_vs_time_clean.png`](file:///home/isagi/tools/new_graphs/temp_vs_time_clean.png)**:
   - 4-panel grid ($2 \times 2$) comparing HBM2 Peak Memory Temperature (°C) vs. Simulated Time (ms) across all benchmarks.
   - Applies a 7-step rolling moving average to eliminate raw 1-ms HotSpot simulation jitter while preserving thermal dynamics.
   - Shows clean curves for `dvfs` (dashed charcoal), `no_dtm` (dotted red), and `dvfs_lpm` (solid emerald green), along with the $T_M = 75.0^\circ\text{C}$ safe memory limit and completion markers (`●`).
