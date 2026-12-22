# Model Weights

**Repo:** `eos-weights` · **Status:** core component

Management and distribution of the AI model weights used across EoS profiles — from tiny on-MCU models to larger edge and server models.

## Role

* Version, store and distribute model weights
* Match models to profiles (Micro / Edge / Server / Distributed)
* Track provenance so deployed models are accounted for in evidence

## Key facts

* Local-first: preferred runtimes are Ollama + llama.cpp (edge/server) and LiteRT / TF Lite Micro (edge/MCU)
* Weight provenance feeds the LTS & Evidence layer
