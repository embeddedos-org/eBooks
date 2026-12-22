# Open-source foundations

EoS composes proven open-source projects and owns the composition, policy, contracts, evidence and longevity layers.

| Need                   | Adopted project              | Role in EoS                           |
| ---------------------- | ---------------------------- | ------------------------------------- |
| Real-time kernel       | Zephyr LTS                   | Primary for Micro and real-time Edge  |
| Rich embedded Linux    | Yocto Project LTS            | Edge and Server profiles              |
| MQTT broker            | Eclipse Mosquitto            | Local eventing, low-latency messaging |
| Local LLM runtime      | Ollama + llama.cpp           | Preferred local model path            |
| Edge / MCU inference   | LiteRT / TF Lite Micro       | Tiny and edge inference               |
| Tool & agent interface | Model Context Protocol (MCP) | Standard for tools and agents         |
| Verified boot          | eBoot (Ed25519, A/B)         | Official bootloader                   |
| Build system           | ebuild                       | Unified YAML build + SBOM             |
| Simulation             | EoSim (Renode + QEMU)        | Evidence and CI                       |
| Media                  | GStreamer + PipeWire         | First-class media stack               |

**Design rule:** heavy lifting is delegated to the best existing open-source projects; EoS adds the policy, contracts, evidence and multi-year support.
