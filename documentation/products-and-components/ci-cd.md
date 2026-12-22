# CI/CD

**Repo:** `eos-ci` · **Status:** infrastructure

The continuous-integration and delivery pipelines that build, simulate and verify EoS across profiles and silicon, producing the artifacts the evidence layer records.

## Role

* Build every profile reproducibly with `ebuild`
* Run verification in EoSim (Renode + QEMU)
* Produce SBOMs and evidence artifacts on every change

## Key facts

* Hardware-in-the-loop optional — simulation-first by design
* The automation spine behind LTS & Evidence
