# MCP Gateway

**Repo:** `eos-mcp` · **Status:** core component

The standard interface between AI agents and the tools, sensors and services of the device. EoS adopts the Model Context Protocol (MCP) as the contract for how intelligence talks to the rest of the system.

## Role

* Expose device capabilities (sensors, actuators, files, services) as MCP tools
* Mediate every agent–tool interaction so the Policy Broker can see and gate it
* Provide a uniform, versioned surface that survives model and vendor changes

## Key facts

* MCP is the standard tool/agent interface across the EoS stack
* Pairs with the Policy & Capability Broker — the Gateway presents tools, the Broker authorizes their use
