
[global, regional, zonal resources](https://cloud.google.com/compute/docs/regions-zones/global-regional-zonal-resources)
# App Engine
- [Deploy React.js](https://www.codingdeft.com/posts/react-deploy-google-cloud-app-engine/)
# [Machine series](https://cloud.google.com/compute/docs/general-purpose-machines)
https://jaychapel.medium.com/google-cloud-machine-types-comparison-e3df3f155cbd
## C series (C2): Compute optimized
C2 machine types run on a newer platform, is more powerful for compute-intensive workloads
- 4GB RAM per vcpu
## E series (E2)
- micro-services
- virtual desktop
- dev environment

## N series (N2, N2D, Tau T2D, N1)
Usecases: Cache, Media/streaming
### N1
[standard](https://cloud.google.com/compute/docs/general-purpose-machines#n1-standard)
- quota: no limite
### N2
- quota: 8 vCPUs per region


### Tau T2A
- Embedded systems development
- CI/CD on Arm Development
- Video and image encoding/transcoding
- Android development
# VM Backup
Use service **Machine images** 
- Price: $0.07 GB per month (asia-east2)
# persist disk

- [disk-types](https://cloud.google.com/compute/docs/disks#disk-types): `hyperdisk-extreme`, `local-ssd`, `pd-balanced`, `pd-extreme`, `pd-ssd`, `pd-standard`
- 