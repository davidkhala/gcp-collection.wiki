# Anthos
## [On Bare Metal](https://cloud.google.com/anthos/clusters/docs/bare-metal/latest/concepts/about-bare-metal)
it includes
- Anthos VM Runtime
- lightweight secure connections to Google APIs
- On-prem admin control plane software: you must install some admin and control plane software in addition to the GKE software. The software that runs in your data center is downloaded as part of the installation and upgrade processes.
# GKE
## GKE Standard
Regional cluster (recommended)
- The cluster nodes, including master node, are spread across 3 GCP zones
- During a zonal outage, the Kubernetes control plane and a subset of your nodes will still be available. 
- Remain accessible during upgrades

Zonal cluster
- nodes in single zone.
- prune to zone outage

## Backup For GKE