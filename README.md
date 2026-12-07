# Ubuntu 7.0.0-44.44 — AMDGPU PowerPlay source slice

This repository is a focused, unmodified source snapshot for investigating AMDGPU PowerPlay / SMU7 support for AMD Hawaii (R9 290X).

## Exact source revision

- Ubuntu series: **Resolute**
- Ubuntu kernel tag: **Ubuntu-7.0.0-44.44**
- Annotated tag object: `3a2a0241367fe13d00fde02a272e55cb5556e651`
- Tagged commit: `70d93713221b617bdb0f55289ffb52b99f2038cf`
- Tag signature: verified by GitHub as valid; tagger is Mehmet Basaran (`mehmet.basaran@canonical.com`).
- Launchpad source repository: https://git.launchpad.net/~ubuntu-kernel/ubuntu/+source/linux/+git/resolute
- GitHub mirror used to retrieve the signed tag and source files: https://github.com/CriticalShift/linux-ubuntu-resolute/tree/Ubuntu-7.0.0-44.44

The source files in this repository were copied verbatim from that exact tag. No driver modifications are included.

## Scope

This is **not the complete Linux kernel source tree**. It contains the AMDGPU PowerPlay files needed to inspect:

- CIK / Hawaii hardware-manager initialization and the `od_enabled` decision;
- SMU7 OverDrive (ODN) table setup, clock/voltage editing and commit paths;
- PowerPlay V0/V1 table parsing and ATOMBIOS voltage-control helpers;
- CI / SMU7 messaging and firmware interaction;
- creation and gating of the `pp_od_clk_voltage` sysfs interface.

The full kernel tree and all other files remain available from the Launchpad tag above.

## Layout

The original kernel directory structure is preserved under `drivers/gpu/drm/amd/pm/`.

## Next step

Use this source snapshot as the baseline for code review. Any proposed patch should be kept separate from the verbatim baseline and should be tested before it is used on hardware.
