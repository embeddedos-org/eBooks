# Policy & Capability Broker

**Repo:** `eos-policy` · **Layer 8** · **Status:** core component

The security heart of EoS. Every AI-proposed action is checked here against explicit capabilities before it can touch the Control Domain. There is no ambient authority: if the broker does not grant a capability, the action does not happen.

## Role

* Enforce the four permission levels (Read-only → Forbidden-to-AI)
* Run approval workflows for sensitive (Level 3) actions
* Apply quotas and rate limits to tools and agents
* Log every decision for audit and evidence
* Sandbox tool execution and reject malformed requests

## Key facts

* Independent of both the Control and Intelligence domains
* Capability model inspired by seL4
* Feeds the evidence/audit layer used by LTS

See [Policy & Capability Broker](../architecture/policy-and-capability-broker.md) in the Architecture section for the permission-level table.
