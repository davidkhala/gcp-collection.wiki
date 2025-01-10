Design by Google research
- [Bigtable: A Distributed Storage System for Structured Data](https://research.google.com/archive/bigtable.html)
- Shared design with HBase

## Key features
- key-value store with consistent, single-digit millisecond latency
- sparse table, support billions of rows and thousands of columns
- Ensure high availability with multi-primary replication in up to 8 regions
- integration with big data tools like 
  - [Hadoop](https://github.com/davidkhala/hadoop)
  - GCP services: [Dataflow](https://cloud.google.com/dataflow), and [Dataproc](https://cloud.google.com/dataproc)
  - Support [HBase API](https://cloud.google.com/bigtable/docs/hbase-bigtable) standard
- eventual consistency  
- Scalability
  - horizontal scale: adding Bigtable nodes without any downtime to increase QPS (queries per second)
  - autoscale
