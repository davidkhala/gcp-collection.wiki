# Anthos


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