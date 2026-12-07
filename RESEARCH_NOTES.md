# R9 290X / Hawaii: source findings for Ubuntu 7.0.0-44.44

Baseline: the exact Ubuntu tag `Ubuntu-7.0.0-44.44` in the upstream Resolute kernel repository. These notes describe the unmodified source snapshot in this repository; they are not a patch and do not claim hardware validation.

## 1. Why `pp_od_clk_voltage` is absent

Source: `drivers/gpu/drm/amd/pm/powerplay/hwmgr/hwmgr.c`

In `hwmgr_early_init()`, the `AMDGPU_FAMILY_CI` branch selects:

- `hwmgr->pp_table_version = PP_TABLE_V0`
- `hwmgr->od_enabled = false`
- then calls `smu7_init_function_pointers()`

This is the explicit CIK/Hawaii OverDrive disable in this code path. Changing `amdgpu.ppfeaturemask` does not change this assignment.

## 2. ODN currently assumes the V1 PowerPlay software table

Source: `drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_hwmgr.c`

`smu7_init_function_pointers()` selects:

- `pptable_funcs` for `PP_TABLE_V0`
- `pptable_v1_0_funcs` for `PP_TABLE_V1`

The V0 parser is `processpptables.c:pp_tables_initialize()`. It constructs the legacy dependency data in `hwmgr->dyn_state`; it does not allocate `hwmgr->pptable` as a `phm_ppt_v1_information`.

The V1 parser is `process_pptables_v1_0.c:pp_tables_v1_0_initialize()`. It explicitly allocates `hwmgr->pptable = kzalloc_obj(struct phm_ppt_v1_information)` and fills the V1 software table.

However, these SMU7 ODN helpers directly expect that V1 software table:

- `smu7_setup_voltage_range_from_vbios()`
- `smu7_odn_initial_default_setting()`
- `smu7_check_dpm_table_updated()`
- `smu7_check_clk_voltage_valid()` has a V1-only table access for its V1 thermal-temperature path.

The ODN initializer accesses `table_info->vdd_dep_on_sclk` and `vdd_dep_on_mclk`, then expects V1 records with `vddc` fields. The legacy V0 dependency records in `hwmgr.h` instead contain `clk` and `v`, and live in `hwmgr->dyn_state`.

Therefore, merely changing `od_enabled = false` to `true` is not a valid fix. The CIK/V0 path has not supplied the V1 table the ODN code expects. The setup path also does not robustly propagate every ODN table initialization error to the caller.

## 3. Why the existing `pp_sclk_od` and `pp_mclk_od` files can still exist

Source: `drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_hwmgr.c`, functions `smu7_set_sclk_od()` and `smu7_set_mclk_od()`.

These are separate legacy offset callbacks. They cap the requested offset at 20% and modify the highest performance level in `hwmgr->request_ps`. They do not expose per-DPM-level voltage editing.

That is separate from the ODN `odn_edit_dpm_table` callback, which edits SCLK/MCLK levels and the corresponding voltage dependency data. This explains how the kernel can expose `pp_sclk_od` and `pp_mclk_od` while omitting `pp_od_clk_voltage`.

## 4. What a Hawaii/V0 implementation would need

A proper implementation would need more than turning the flag on:

1. Build the ODN working tables from the V0 dependency data in `hwmgr->dyn_state`, converting legacy `clk`/`v` records to the ODN representation explicitly.
2. Initialize valid voltage limits using the actual Hawaii VBIOS/ATOM voltage-control path; check SVI2 versus GPIO/LUT control and reject unsupported or incomplete cases.
3. Replace V1-only table comparisons in the ODN update/commit path with V0-aware comparisons.
4. Verify the SMU7 firmware table update messages, entry counts, voltage bounds, restore-default path, and error rollback.
5. Gate support by the exact ASIC/subsystem conditions actually validated, rather than enabling all CIK devices.

The card's specific voltage regulator topology and VBIOS still need validation. The generic SMU7 code containing ODN routines does not by itself prove that every Hawaii board can safely use every voltage-edit operation.

## 5. Existing V0 support is real, but is not the same as ODN

The same `smu7_hwmgr.c` includes explicit `PP_TABLE_V0` paths for ordinary clock dependency queries and for base DPM initialization. Thus, V0 is not generally unsupported by SMU7. The gap is specifically that the ODN code path expects the V1 software dependency-table representation and currently has no V0 adapter.

## Relevant files in this repository

- `drivers/gpu/drm/amd/pm/powerplay/hwmgr/hwmgr.c`
- `drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_hwmgr.c`
- `drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_hwmgr.h`
- `drivers/gpu/drm/amd/pm/powerplay/hwmgr/processpptables.c`
- `drivers/gpu/drm/amd/pm/powerplay/hwmgr/process_pptables_v1_0.c`
- `drivers/gpu/drm/amd/pm/powerplay/inc/hwmgr.h`
- `drivers/gpu/drm/amd/pm/powerplay/smumgr/ci_smumgr.c`
- `drivers/gpu/drm/amd/pm/amdgpu_pm.c`

All listed source files are copied verbatim from the tagged upstream snapshot. This repository's source baseline has not been modified.
