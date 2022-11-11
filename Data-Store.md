Pulsar creates it's own version of Bookkeeper bookies but follows the general principles of Bookkeeper administration. There are noticeably less config values to choose from because Pulsar can make assumptions from it's own configuration.

## Configuring data store

You can configure the data store's K8s deployment and the store itself. The following example could be used in values.yaml to rename the store from the default "data-store", combine disks into one, and increase the check interval.

```yaml
dataStore:
  # these are K8s configs
  name: "a_data_store"
  persistence:
    enabled: true
    oneDisk:
      enabled: true
  
  # these are data store service configs
  config:
    diskCheckInterval: 10005
```

Refer to the [data store's readme](https://github.com/ddieruf/apache-pulsar-helm-chart/blob/main/charts/apache-pulsar/charts/data-store) for a complete list of values.

## Configuration

Given the version tag of Pulsar container being used in this chart, the labels and values within the `.config` area should follow Pulsar's options. You'll notice only a few of the possible configuration values are set. These are very specific things to running a Pulsar cluster in Kubernetes the rest is left to Pulsar defaults.

The list of possible configuration values is long. Include them as you see fit. Refer to [Pulsar's Bookkeeper documentation](https://pulsar.apache.org/docs/reference-configuration#bookkeeper) for all possibilities and the default values.

## Headless service

Bookkeeper recommends deploying each bookie service as [headless](https://kubernetes.io/docs/concepts/services-networking/service/#headless-services). Because all that's needed in the cluster are DNS records, there is no external access/routing needed. This chart follows that pattern.

## Disks

You are most likely using Pulsar for its guaranteed delivery and persistent store. The data store facilities that. Its disk(s) are at the heart of those options. First, the chart offers an overall `.persistence.enabled` option. If set to `false` no cluster data will survive an instance restart or reschedule. That option is really just for development purposes. The default is `true`.

There are 2 main areas of data - "journals" and "ledgers". Both of which area a part of persisting messages. The chart offers an option to combine these areas into a single disk, as `.persistence.oneDisk.enabled`. The default is `false` but if set to `true`, the journals and ledgers will be stored on a single disk in separate folders. There is no real advantage to this option, it's just a convenience to have them as one. Or could make a development environment a little less complicated.

The default is to give journals and ledgers their own disk. While this does add a some complication to the statefulset, it offers the most flexibility when choosing sizing and storage class.

To facilitate data durability, this chart offers an option to create a storage class for each data type automatically. When persistence is enabled, and both `storageClass` and `existingClaim` are left blank on any data type, a new `storageClass` object will be created in the namespace. The storageClass objects are specific to the chosen storage strategy. If the `oneDisk` option is enabled but neither `.persistence.oneDisk.storageClass` or `.persistence.oneDisk.existingClaim` are provided, the cluster will not start properly.

## Bookie Cluster

This chart assumes a metadata store has already been created. The chart looks at the metadata store configuration and sets the `metadatastore` connection string appropriately. With this, each Bookie instance is given the ability to retrieve its configuration from metadata store.