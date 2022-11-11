Pulsar creates its own version of Zookeeper but follows the general principles of Zookeeper administration. There are noticeably less config values
to choose from because Pulsar can make assumptions from its own configuration.

## Configuring metadata store

You can configure the metadata store's K8s deployment and the store itself. The following example could be used in values.yaml to rename the store from the default "metadata-store", turn on log persistence, and increase tick time.

```yaml
metadataStore:
  # these are K8s configs
  name: "meta_data_store"
  logPersistence:
    enabled: true
    
  # these are metadata service configs
  config:
    tickTime: 2005
```

Refer to the [metadata store's readme](https://github.com/ddieruf/apache-pulsar-helm-chart/blob/main/charts/apache-pulsar/charts/metadata-store) for a complete list of values.

## Startup Flow

As the helm chart starts a pulsar based Zookeeper instance there is work done to get its configuration ready. One of the jobs of this chart is to make configuration straight forward and do the work of converting the desired values into a format that Pulsar Zookeeper understands. The chart also manages things like converting multiple replicas into a quorum of servers, and exposing the option for some members of that quorum to not have persistent disks attached (more on that below).

## Configuration

Given the version tag of Pulsar container being used in this chart, the labels and values within the `metadataStore.config` area should follow Pulsar's options. Refer to [Pulsar's Zookeeper documentation](https://pulsar.apache.org/docs/reference-configuration#zookeeper) for more.

> *Note* this chart does not assume any default values in `.config`. They are left blank. By doing this, default values of Pulsar Zookeeper are allowed.

## Headless service

Zookeeper recommends deploying each instance as [headless](https://kubernetes.io/docs/concepts/services-networking/service/#headless-services). Because all that's needed in the cluster are DNS records, there is no external access/routing needed. This chart follows that pattern.

## Non persistent instances

In a highly available Pulsar cluster (multiple component instances spanning multiple zones), a single Zookeeper instance becomes a failure point. Naturally one would start multiple instances to overcome this. But as a metadata store, each Zookeeper instance has its own disk and holds its own values. To create a compliance between Zookeeper wanting quorum and Pulsar brokers always working with the same configurations, the chart offers an option to run Zookeeper with no attached volumes. Instead, using a local folder that will follow the lifecycle of its instance. Because the chart will always try to distribute a component's instances across multiple hosts in the K8s cluster, you can simply choose a number of each type.

```yaml
metadataStore:
  replicas: 1
  nonPersistentReplicas: 2
```