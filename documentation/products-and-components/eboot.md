# eBoot

**Repo:** `eBoot` · **Status:** official bootloader

The verified boot component for EoS. eBoot establishes the chain of trust before any domain starts.

## Role

* Verified boot with Ed25519 signatures
* A/B slots for safe, recoverable updates
* Hand off to the correct kernel per profile

## Key facts

* Ed25519 signing · A/B update scheme
* First link in the evidence chain — boot integrity is recorded for LTS
