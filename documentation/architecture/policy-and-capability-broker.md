# Policy & Capability Broker

Layer 8 — the critical security boundary. Every AI action passes through it; there is no ambient authority.

## Responsibilities

* Capability checking and permission enforcement
* Approval workflows for sensitive actions
* Resource quotas and rate limits
* Full audit logging
* Sandboxing of tool execution
* Rejection of malformed or unauthorized requests

## Permission levels

| Level | Name            | Examples                                                    | Requirement             |
| ----- | --------------- | ----------------------------------------------------------- | ----------------------- |
| 1     | Read-only       | Read sensors, query health, search allowed files            | Default for AI tools    |
| 2     | Limited changes | Adjust non-critical settings, write to sandbox              | Explicit capability     |
| 3     | Sensitive       | Install software, change security settings, erase data      | Human/operator approval |
| 4     | Forbidden to AI | Direct kernel memory, unrestricted firmware, disable safety | Never granted to AI     |

Capabilities are explicit and every decision is logged. Design inspired by seL4 capability concepts.
