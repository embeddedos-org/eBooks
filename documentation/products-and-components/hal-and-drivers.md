# HAL & Drivers

**Repo:** `eos-hal` · **Status:** core component

The hardware abstraction layer and board support that keep EoS portable across silicon vendors. The HAL is what lets the same architecture target NXP, STM32, Raspberry Pi, TI, Rockchip, Qualcomm, NVIDIA Jetson and RISC-V without rewriting the stack.

## Role

* Abstract SoC and board differences behind a stable interface
* Provide BSPs: Yocto machine configs and Zephyr board definitions
* Offer a common media abstraction over V4L2 / ALSA / DRM

## Key facts

* HAL/BSP separation is how multi-chipset support stays clean
* Tiered SoC support (see [Profiles & hardware](../architecture/profiles-and-hardware.md))
