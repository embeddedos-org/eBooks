# Architecture

EoS uses a clean layered model with a hard security boundary between the **Intelligence Domain** and the **Control Domain**.

{% hint style="info" %}
**Golden rule:** The model proposes. The Policy Broker decides. The deterministic controller acts. The AI / World Model never has direct authority over actuators or privileged system state.
{% endhint %}

## The layered model

| Layer | Name                           | What lives here                                                        |
| ----- | ------------------------------ | ---------------------------------------------------------------------- |
| 12    | Applications & Domain Packages | Robotics · Health Research · Industrial · Media · Education            |
| 11    | Experience & Intent            | AI assistant UI · voice · dashboards · EoS Studio · Intent Canvas      |
| 10    | Media Framework                | GStreamer · PipeWire · V4L2/libcamera · ALSA · DRM/KMS                 |
| 9     | AI Control Plane               | Agent runtime · planner · World Model · model router · MCP             |
| 8     | **Policy & Capability Broker** | Permissions · approvals · quotas · audit · sandboxing                  |
| 7     | OS Services & APIs             | Files · networking (MQTT) · devices · updates · logging · evidence     |
| 6     | Libraries & Runtimes           | libc · language runtimes · stable versioned OS APIs                    |
| 5     | Kernel                         | Scheduling · memory · IPC · isolation (Zephyr LTS / Yocto LTS)         |
| 4     | Drivers & HAL                  | Kernel + user-mode drivers · sensor fusion · accelerator abstraction   |
| 3     | Firmware                       | Board support · device firmware · secure element                       |
| 2     | Bootloader (eBoot)             | Verified boot · A/B slots · recovery · signed images                   |
| 1     | Physical Hardware              | CPU/MCU · RAM · flash · NPU/GPU · sensors · actuators · secure element |

See the sub-pages for **domain separation**, **profiles & hardware**, the **Policy & Capability Broker**, and the **open-source foundations**.
