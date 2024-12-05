[Account console](https://accounts.gcp.databricks.com)


## Provision
- Workspace name cannot be `databricks`. It is a reserved
- Personal Compute Cluster create/start time: 25 minutes
- Not available in Hongkong region `asia-east2`
  - Asia available region: `asia-northeast1` Tokyo, `asia-south1` Mumbai, `asia-southeast1` Singapore. 


## Compute
- No serverless compute for notebook

## Price
k8s cluster is hidden price
- Each Databricks workspace declares at least one GKE cluster.
- Delete cluster in GCP console manually will not help. Databricks will then recreate a new one.
- You have to delete the Databricks workspace to get rid of the cluster

