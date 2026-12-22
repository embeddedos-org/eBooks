# AI Control Plane

**Repo:** `eAI` · **Layer 9 (Intelligence Domain)** · **Status:** core component

The reasoning and planning layer. The AI Control Plane hosts models and agents that perceive the world and **propose** actions — it never actuates directly. Proposals go to the Policy & Capability Broker for approval.

## Role

* Run local inference (Ollama + llama.cpp preferred; LiteRT / TF Lite Micro on edge/MCU)
* Host planning and agent loops
* Consume the World Model for situational awareness
* Emit action proposals, never raw actuator commands

## Key facts

* May be non-deterministic — isolated from the real-time Control Domain
* Runs in user space / containers / separate cores where possible
* All outbound tool use flows through the MCP Gateway
