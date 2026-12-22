# EoSim

**Repo:** `EoSim` · **Status:** simulation & evidence

The simulation environment for EoS. EoSim runs EoS images without physical hardware so behavior can be tested, reproduced and used as evidence in CI.

## Role

* Simulate targets with Renode (MCU/embedded) and QEMU (richer systems)
* Reproduce builds in CI without hardware in the loop
* Generate evidence artifacts for the LTS layer

## Key facts

* Renode + QEMU
* First-class part of the CI and evidence story
