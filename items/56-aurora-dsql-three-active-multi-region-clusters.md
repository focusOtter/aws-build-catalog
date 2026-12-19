# Amazon Aurora DSQL three-active multi-Region cluster peering

## What it is

**Available in all AWS Regions where Aurora DSQL supports multi-Region clusters.** Aurora DSQL multi-Region clusters can now use three peer Regions instead of two peer Regions plus a witness Region. Each peer Region has its own endpoint and a full copy of the data, and applications in all three Regions read and write one strongly consistent logical database. A three-active cluster has no witness Region; you choose the topology when creating the cluster.

## Why it fits our stack

Prototype a multi-Region Next.js customer portal whose CDK-managed regional APIs connect to the nearest Aurora DSQL endpoint. Users in three AWS Regions can read and write the same strongly consistent database without sending every write back to one home Region or maintaining a custom replication layer.

## Gotchas

- **Topology is fixed at creation:** A cluster keeps its two-peer-plus-witness or three-peer topology for its entire lifecycle; plan a new cluster rather than converting in place.
- **Peering is a three-cluster setup:** Create one cluster in each of three distinct supported Regions with multi-Region properties enabled and no witness Region, then update every cluster with all three cluster ARNs before the topology becomes active.

## Official sources

- [AWS What's New: Amazon Aurora DSQL now supports three-active multi-Region cluster peering](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-three-active-multi-region-cluster-peering/)
- [Multi-Region cluster topologies](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/multi-region-topologies.html)
- [Creating and peering multi-Region clusters with the AWS CLI](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/multi-region-aws-cli.html)
