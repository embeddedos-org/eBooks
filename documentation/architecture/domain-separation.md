# Domain separation

The most important design decision in EoS is the hard separation between two domains, mediated by the Policy & Capability Broker.

## Control Domain

* Deterministic and real-time capable
* Owns actuators and safety-critical decisions
* Implemented with Zephyr LTS (Micro/Edge) or carefully configured Linux (Yocto LTS)

## Intelligence Domain

* AI, World Models, planning, perception
* May be non-deterministic
* **Proposes actions only**
* Runs in user space / containers / separate cores where possible

## Policy & Capability Broker (Layer 8)

* Independent of both domains
* Enforces capabilities, quotas, approvals and audit
* The AI cannot bypass it
