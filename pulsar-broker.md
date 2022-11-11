Pulsar creates its own version of Zookeeper but follows the general principles of Zookeeper administration. There are noticeably less config values
to choose from because Pulsar can make assumptions from its own configuration.

## Configuring the broker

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
