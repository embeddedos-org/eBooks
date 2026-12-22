# Profiles & hardware

EoS is not locked to one silicon vendor. A profile system maps the same architecture onto different hardware classes.

## Profiles

| Profile     | Target hardware              | Primary kernel        | Focus                                 |
| ----------- | ---------------------------- | --------------------- | ------------------------------------- |
| Micro       | MCU (Cortex-M, small RISC-V) | Zephyr LTS            | Deterministic control, tiny footprint |
| Edge        | SBC / gateway / robot        | Hybrid Zephyr + Yocto | Full Physical AI stack                |
| Server      | x86 / Arm servers            | Yocto LTS / Linux     | Fleet, multi-tenant, training         |
| Distributed | Multi-node research          | Hybrid                | Research & large-scale experiments    |

## Multi-chipset strategy

| Tier   | SoC families                                        | Kernel path        |
| ------ | --------------------------------------------------- | ------------------ |
| Tier 1 | NXP i.MX, STM32, Raspberry Pi / Broadcom, TI Sitara | Yocto + Zephyr     |
| Tier 2 | Rockchip, Amlogic, Qualcomm                         | Yocto + vendor BSP |
| Tier 3 | NVIDIA Jetson, RISC-V                               | Hybrid             |
| Micro  | Cortex-M, small RISC-V                              | Zephyr LTS only    |

Support stays clean through HAL/BSP separation, machine configuration files (Yocto) plus Zephyr board definitions, and a common media abstraction over V4L2 / ALSA / DRM.
