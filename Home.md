# Welcome to the apache-pulsar-helm-chart wiki!

This chart can install an Apache Pulsar cluster. It contains the core components that make up a cluster along with a huge list of configurations.

Use this installation method if your infrastructure is built on Kubernetes and you're familiar with deploying [Helm charts](https://helm.io). The default values in the chart are mostly for proof-of-concept deployments only. There are some additional values you will need to set for a resilient, production grade cluster. This is an opinionated chart for deploying an Apache Pulsar cluster. It is dependent on [DataStax's Luna project](https://github.com/datastax/pulsar) which contributes to the upstream [Pulsar project](https://pulsar.apache.org).

The chart follows Helm's recommended patterns of using sub-charts as discrete parts of an overall chart. The chart also takes -heavy- influence from [Bitnami's common library](https://github.com/bitnami/charts/tree/master/bitnami/common) and template structures.

This Apache Pulsar helm chart is made up of many sub charts that represent each cluster component. The sub charts are not meant to be installed separately.

## Chart Goals

- Expose every possible configuration value for each supported component
- Prove every component is in an expected state before deploying the next component
- Make the right way the easy way - best practices by default
- Create a simple experience for someone getting started with Apache Pulsar and also offer deep customization for someone going to production

## Chart Design

Each component of the cluster is a sub-chart. Where all the specifics are held about that component. Think of each sub-chart as a domain of knowledge. The overall (parent) chart manages the orchestration of how a Pulsar cluster is configured and the choreography of its deployment. Some values apply to the overall cluster and some values apply only to an individual component. It's a goal of this chart to establish those boundaries.

> Note it is beyond the scope of this chart to guarantee a Pulsar cluster's stability once deployed. Helm is about deploying and upgrading, not long term management. Use observability to manage your cluster long term.

## Components Supported

| Supported                  | To Do (in no particular order) |
|----------------------------|--------------------------------|
| Meta Data Store            | Zoo Navigator                  |
| Data Store                 | Pulsar SQL                     |
| Pulsar Broker              | Auto Recovery                  |
| Pulsar Proxy               | DS Bastion                     |
|                            | DS Admin Console               |
|                            | DS Burnell                     |
|                            | DS Beam                        |
|                            | Pulsar Websocket               |
|                            | Pulsar Function Workers        |
|                            | Pulsar Manager                 |

## Feature Set Supported

| Supported                         | To Do                                         |
|-----------------------------------|-----------------------------------------------|
| Chart Unit testing                | Integration testing (ie: cluster validations) |
| Manage Inter-chart configurations | Authentications                               |
| Generate parameters readme        | Authorizations                                |
| Cluster Lifecycle                 | Transactions                                  |
| Observability (metrics)           | Load testing with OMB                         |
| Inter-component TLS (encryption)  |                                               |
| Component certificates            |                                               |
| External Load Balancers           |                                               |
| Edge TLS (encryption)             |                                               |
| Preload tenant/namespace/topics   |                                               |