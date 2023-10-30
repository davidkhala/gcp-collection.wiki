# [Interconnect with OCI](https://services.google.com/fh/files/misc/google-cloud-oci-guide.pdf)
- depends on Equinix Fabric connection, through Equinix Network Edge service
- To achieve latencies as low as 2 milliseconds, you need to select metro areas where Google Cloud and OCI are co-located
- You do not need to use a NAT device or VPN tunnel to reach internal IP addresses.
![image](https://user-images.githubusercontent.com/7227589/211560694-89a7ae95-4dd6-45c0-ab29-fe6bc53e7b3c.png)
- Setup connect redundancy
  - Equinix can automatically create redundant virtual routing devices
  - configure redundant Partner Interconnects in GCP
  - configure redundant FastConnect circuits in OCI
![image](https://user-images.githubusercontent.com/7227589/211561842-16adacc3-15f2-440d-941c-443d9aa0a3e8.png)

Data migration from OCI
- There is no native GoldenGate adapter for Cloud Spanner
  - Workaround: use Confluent as buffer. In this configuration, we used OGG 21c to extract data from ADW and the OGG Big Data Adapter, and we used Kafka Connect to connect to Cloud Spanner.

# Multi-cloud monitoring 
- based on tools suite: Prometheus, OpenTelemetry, and Grafana
- create a unified dashboard that monitors components across clouds.

# Reference
[anthos-hybrid](https://cloud.google.com/anthos/docs/architecture/anthos-hybrid-environment)



