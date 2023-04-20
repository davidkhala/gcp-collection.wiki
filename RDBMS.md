# Cloud SQL
Fully managed relational database service for MySQL, PostgreSQL, and SQL Server
- Compete with AWS RDS
# HA, DR, BACKUP
- [HA](https://cloud.google.com/sql/docs/mysql/configure-ha)


# AlloyDB
- a global database, powered by **Private services access connection** and default VPC network peering, is visible to all resource inside network
- To access AlloyDB from Compute Instance, you need to opt in **Identity and API access / Access scopes** -> **allow full access to all cloud APIs**
## Connect
by cli: 
```
sudo apt-get install -y postgresql-client
psql -h <cluster-ip> -U postgres
```