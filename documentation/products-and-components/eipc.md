# eIPC

**Repo:** `eIPC` · **Status:** core component

The inter-process and inter-domain communication layer. eIPC carries messages between the Control Domain, the Intelligence Domain and services — across cores and, in the Distributed profile, across nodes.

## Role

* Typed, versioned messaging between components
* Cross-core and cross-node transport
* Low-latency local eventing (Eclipse Mosquitto / MQTT for local events)

## Key facts

* Keeps the domain boundary explicit — messages cross it only as data, never as direct control
