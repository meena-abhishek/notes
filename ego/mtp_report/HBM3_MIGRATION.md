# HBM3 SID UMA Migration Notes (2.5D 16-core)

## Scope
- Baseline config: `config/gainestown_2_5D_16core.cfg`
- Migration mode: SID-aware HBM-like mapping with UMA access
- Current target: 2 stacks (`num_sids=2`), 8 channels per SID (`channels_per_sid=8`)

## Capacity Invariance
- Keep memory capacity constant before/after migration.
- Formula used by simulator/CACTI path:
  - Total size (Gb) = (`num_banks` * `bank_size`) / 1024
- Current values:
  - `num_banks = 128`
  - `bank_size = 64` (Mb)
  - Size = 8 Gb (unchanged)

## SID/Channel/Bank Decode
Implemented in `common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.cc`.

Address slicing:
- `bank_in_channel` from `bank_offset_in_pa`
- `channel_in_sid` from computed `channel_offset`
- `sid` from `sid_offset_in_pa`

Composed bank ID:
- `bank = sid * (channels_per_sid * banks_per_channel) + channel_in_sid * banks_per_channel + bank_in_channel`

For current geometry:
- `banks_per_channel = 128 / 16 = 8`
- SID0 covers bank IDs `0..63`
- SID1 covers bank IDs `64..127`

## Physical Layer Interpretation (2.5D HotSpot)
- `banks_in_z = 8`, each memory layer contains `4x4 = 16` banks.
- Layer grouping follows bank ID order:
  - SID0: lower four memory layers (`mem_bank_1..mem_bank_4`)
  - SID1: upper four memory layers (`mem_bank_5..mem_bank_8`)

## Files Changed
- `config/gainestown_2_5D_16core.cfg`
- `common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.cc`
- `scripts/memTherm_core.py`
- `config/hotspot/2_5D_16core/commandline.txt`
- `config/hotspot/2_5D_16core/stack.lcf`

## Backup and Rollback
Backup created at:
- `backup/hbm3_migration_20260327_174101`

Rollback commands (from repo root):
```bash
cp backup/hbm3_migration_20260327_174101/config/gainestown_2_5D_16core.cfg config/
cp backup/hbm3_migration_20260327_174101/common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/dram_trace_collect.cc common/core/memory_subsystem/pr_l1_pr_l2_dram_directory_msi/
cp backup/hbm3_migration_20260327_174101/scripts/memTherm_core.py scripts/
```

## Quick Validation (Docker)
Use bounded startup/sanity run (not full completion):
```bash
docker exec hungry_darwin bash -lc 'cd /srv/local_btp/CoMeT-ps/test/parsec-splash/misc && timeout 180 ./execute 9'
```
