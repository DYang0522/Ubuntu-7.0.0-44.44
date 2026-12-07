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
- `smu7_get_thermal_temperature_range()` has a V1-only table access for its V1 thermal-temperature path.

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


## 6. Deeper V0-to-SMU upload trace: the second voltage-path blocker

The V0-to-ODN initialization adapter is conceptually straightforward, but the firmware upload path exposes a second, more important gap.

### V0 dependency lookup already exists

Source: `drivers/gpu/drm/amd/pm/powerplay/smumgr/ci_smumgr.c`

`ci_get_dependency_volt_by_clk()` walks a legacy V0 dependency table and returns the voltage for the first entry whose `clk >= requested_clock`, falling back to the last entry. The V0 record is:

- `clk`
- `v`

The ordinary CI graphics-level builder calls this helper with `hwmgr->dyn_state.vddc_dependency_on_sclk`; the memory-level builder uses `hwmgr->dyn_state.vddc_dependency_on_mclk`.

This is useful for constructing initial ODN defaults: for every *deduplicated* golden DPM clock, use the same clock-based lookup semantics as the existing CI code. Do not copy dependency records by raw array index, because the legacy dependency table may have a different count/order relationship from the deduplicated DPM table.

### Critical finding: ODN voltage edits do not currently reach CI's SMU7 level builder

The commit path in `smu7_populate_and_upload_sclk_mclk_dpm_levels()` copies edited ODN **clock** values and enabled flags into `data->dpm_table`, then calls the SMU manager callbacks:

- `smum_populate_all_graphic_levels()`
- `smum_populate_all_memory_levels()`

For Hawaii/CI, those callbacks are `ci_populate_all_graphic_levels()` and `ci_populate_all_memory_levels()` in `ci_smumgr.c`.

But the CI per-level builders currently obtain `MinVddc` exclusively from the original V0 tables in `hwmgr->dyn_state`:

- `ci_populate_single_graphic_level()` uses `vddc_dependency_on_sclk`.
- `ci_populate_single_memory_level()` uses `vddc_dependency_on_mclk`.

They do not read `data->odn_dpm_table` or its edited `vddc` values. Consequently, simply adding V0 support to `smu7_odn_initial_default_setting()` and `smu7_check_dpm_table_updated()` would expose editable ODN voltage values in software, but the CI upload callback would regenerate the SMU graphics/memory level's `MinVddc` from the unchanged V0 table. The user voltage edit would therefore be lost before the updated level is copied to SMC RAM.

### Correct direction for the next patch

A real V0 ODN implementation needs both sides:

1. **ODN initialization and compare:** construct the ODN SCLK/MCLK levels and dependency records from V0 tables using clock-based lookup, and compare the ODN dependency values against V0-derived defaults rather than dereferencing a V1 `hwmgr->pptable`.
2. **CI SMC level population:** when `hwmgr->od_enabled` is true and an ODN table is valid, populate each SCLK/MCLK level's `MinVddc` from the matching ODN entry (by stable level index or exact matched clock), not from the unmodified V0 dependency table. Keep VDDCI and MVDD lookups on their existing V0 tables; ODN's current interface only edits VDDC.
3. Preserve the existing voltage serialization: CI converts host-side `MinVddc` using `VOLTAGE_SCALE` before writing the SMU level structure. The ODN input voltage is held in mV, so the adapter must not scale it twice.
4. Keep clock and voltage changes paired: a changed ODN clock must use the voltage attached to that same ODN level, not the voltage selected from the original VBIOS dependency table by the new clock.
5. Check the SMC voltage-table path separately. `ci_init_smc_table()` uploads the VBIOS-derived VDDC voltage/SMIO table and selects GPIO/SVID2 control according to the detected VBIOS voltage-control mode. Per-level `MinVddc` is a requested minimum, while the actual voltage control mechanism is configured elsewhere. ODN support must not assume that every board exposes a writable voltage regulator path.

### Safety and scope

This source trace proves that the existing CI callback would ignore an ODN-edited VDDC value unless it is changed. It does **not** yet prove that every R9 290X board can safely program a requested voltage. The board's VBIOS voltage-control mode, voltage table, regulator interface and actual SMU firmware behavior still need validation. No patch has been applied to the driver or tested on hardware.


## 7. Confirmed commit sequence and board voltage-control selection

The ODN commit is not a direct one-shot register write. `smu7_set_power_state_tasks()` performs this sequence:

1. Find the requested DPM clocks.
2. Freeze SCLK/MCLK DPM levels.
3. Call `smu7_populate_and_upload_sclk_mclk_dpm_levels()`.
4. Update AVFS handling. If the ODN change includes VDDC, `smu7_update_avfs()` disables AVFS rather than letting it fight the edited voltage table.
5. Regenerate the DPM enable mask and SCLK threshold.
6. Unfreeze SCLK/MCLK DPM and upload the enable mask.

The SCLK/MCLK level structures are copied to the CI SMC RAM by `ci_populate_all_graphic_levels()` and `ci_populate_all_memory_levels()`. This confirms that the proposed ODN-aware VDDC handling belongs in the CI per-level population path: that is where the final `MinVddc` values are built before being copied to SMC RAM.

### Voltage-control mode is selected from the board's ATOMBIOS data

In `smu7_hwmgr.c`, the backend initialization checks the VBIOS using `atomctrl_is_voltage_controlled_by_gpio_v3()`:

- `VOLTAGE_OBJ_SVID2` selects `SMU7_VOLTAGE_CONTROL_BY_SVID2`.
- `VOLTAGE_OBJ_GPIO_LUT` selects `SMU7_VOLTAGE_CONTROL_BY_GPIO`.

Then `ci_init_smc_table()` builds the SMC voltage tables. For GPIO control, the per-voltage entries get SMIO indices and masks; for SVID2, the SMIO index is zero and the SVI2/VR configuration is enabled accordingly.

This establishes that the driver already has two distinct hardware voltage-control paths for CI. It does not establish which path the HIS IceQ X² Turbo board's VBIOS selects, nor that the VBIOS voltage range is safe for user-defined OverDrive. The exact board's ATOMBIOS voltage objects and voltage table must be checked before enabling write access.

### Current implementation conclusion

The source now shows two independent tasks that a working Hawaii ODN implementation must solve:

- **Data-model adaptation:** build/compare ODN records from the V0 dependency tables instead of treating `hwmgr->pptable` as V1.
- **Runtime propagation:** ensure edited ODN VDDC values are used to populate each CI SMC graphics/memory level's `MinVddc`, while retaining the original V0 tables for VDDCI/MVDD and other legacy requirements.

The SMC voltage table and VBIOS-selected regulator interface remain a separate validation layer. No kernel changes have been applied or tested.
