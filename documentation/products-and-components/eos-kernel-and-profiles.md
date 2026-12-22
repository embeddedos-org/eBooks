# EoS Kernel & Profiles

**Repos:** `eos`, `eos-profiles` · **Status:** core component

The kernel integration and the profile system that maps the EoS architecture onto real hardware classes. EoS does not ship one monolithic kernel — it composes a real-time kernel and a rich Linux kernel and selects per profile.

## Profiles

| Profile     | Target           | Primary kernel        |
| ----------- | ---------------- | --------------------- |
| Micro       | MCU              | Zephyr LTS            |
| Edge        | SBC / robot      | Hybrid Zephyr + Yocto |
| Server      | x86 / Arm server | Yocto LTS / Linux     |
| Distributed | Multi-node       | Hybrid                |

## Key facts

* Real-time control on Zephyr LTS; rich workloads on Yocto Project LTS
* Profiles keep one architecture portable across silicon tiers

See [Profiles & hardware](../architecture/profiles-and-hardware.md) for the multi-chipset strategy.
