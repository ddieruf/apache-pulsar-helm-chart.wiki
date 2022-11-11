First, find which stage failed. List the jobs and note the one(s) without completions.

```bash
kubectl -n pulsar get jobs -l app.kubernetes.io/component=life-cycle
```

In the below example, notice `[Stage 1]` has `1/1` completions so everything appears to be fine with the meta data store. But `[Stage 2]` has `0/1` completions. Which means something failed during the data store stage.

```text
NAME                                  COMPLETIONS   DURATION   AGE
data-store-statefulset-running        0/1           22m        22m
data-store-running                    0/1           22m        22m
metadata-store-running               0/1           22m        22m
metadata-store-statefulset-running   1/1           4m45s      22m
```

Now that we know which stage is at fault, we'll work backward to find the offending object. Look at everything that is a part of that stage. In the above case we would be looking for anything that is a part of the "data-store" component.

```bash
kubectl -n pulsar get all -l app.kubernetes.io/component=data-store
```

In the below output notice `data-store-statefulset-0` status is "PodInitializing". Which means the initContainer never completed. In this case the initContainer is waiting for XXXX to complete. So we need to go backward to the object before that.

```text

```

Now that we know the object lets look at its logs.

```bash
kubectl -n pulsar logs metadata-store-initialize-cluster-metadata-qspm9
```

And now we see that the XXXX pod can't complete because it can't reach the metadata-store. Which means there is a mis-configured yyyyy.

```bash
2022-10-12T10:21:17,397+0000 [main-SendThread(metadata-store-statefulset-1.metadata-store-headless.pulsar.svc.cluster.local:2182)] INFO  org.apache.zookeeper.ClientCnxn - Opening socket connection to server metadata-store-statefulset-1.metadata-store-headless.pulsar.svc.cluster.local/10.42.1.196:218
2.
2022-10-12T10:21:17,397+0000 [main-SendThread(metadata-store-statefulset-1.metadata-store-headless.pulsar.svc.cluster.local:2182)] INFO  org.apache.zookeeper.ClientCnxn - SASL config status: Will not attempt to authenticate using SASL (unknown error)
2022-10-12T10:21:17,398+0000 [main-SendThread(metadata-store-statefulset-1.metadata-store-headless.pulsar.svc.cluster.local:2182)] INFO  org.apache.zookeeper.ClientCnxn - Socket connection established, initiating session, client: /10.42.0.173:56730, server: metadata-store-statefulset-1.metadata-stor
e-headless.pulsar.svc.cluster.local/10.42.1.196:2182
2022-10-12T10:21:17,402+0000 [main-SendThread(metadata-store-statefulset-1.metadata-store-headless.pulsar.svc.cluster.local:2182)] WARN  org.apache.zookeeper.ClientCnxn - An exception was thrown while closing send thread for session 0x0.
org.apache.zookeeper.ClientCnxn$EndOfStreamException: Unable to read additional data from server sessionid 0x0, likely server has closed socket
        at org.apache.zookeeper.ClientCnxnSocketNIO.doIO(ClientCnxnSocketNIO.java:77) ~[org.apache.zookeeper-zookeeper-3.8.0.jar:3.8.0]
        at org.apache.zookeeper.ClientCnxnSocketNIO.doTransport(ClientCnxnSocketNIO.java:350) ~[org.apache.zookeeper-zookeeper-3.8.0.jar:3.8.0]
        at org.apache.zookeeper.ClientCnxn$SendThread.run(ClientCnxn.java:1282) ~[org.apache.zookeeper-zookeeper-3.8.0.jar:3.8.0]
2022-10-12T10:21:17,509+0000 [main] INFO  org.apache.zookeeper.ZooKeeper - Session: 0x0 closed
2022-10-12T10:21:17,509+0000 [main-EventThread] INFO  org.apache.zookeeper.ClientCnxn - EventThread shut down for session: 0x0
Exception in thread "main" org.apache.pulsar.metadata.api.MetadataStoreException: org.apache.zookeeper.KeeperException$ConnectionLossException: KeeperErrorCode = ConnectionLoss
        at org.apache.pulsar.metadata.impl.ZKMetadataStore.<init>(ZKMetadataStore.java:112)
        at org.apache.pulsar.metadata.impl.MetadataStoreFactoryImpl.newInstance(MetadataStoreFactoryImpl.java:56)
        at org.apache.pulsar.metadata.impl.MetadataStoreFactoryImpl.createExtended(MetadataStoreFactoryImpl.java:36)
        at org.apache.pulsar.metadata.api.extended.MetadataStoreExtended.create(MetadataStoreExtended.java:40)
        at org.apache.pulsar.PulsarClusterMetadataSetup.initMetadataStore(PulsarClusterMetadataSetup.java:380)
        at org.apache.pulsar.PulsarClusterMetadataSetup.main(PulsarClusterMetadataSetup.java:238)
Caused by: org.apache.zookeeper.KeeperException$ConnectionLossException: KeeperErrorCode = ConnectionLoss
        at org.apache.zookeeper.KeeperException.create(KeeperException.java:102)
        at org.apache.bookkeeper.zookeeper.ZooKeeperWatcherBase.waitForConnection(ZooKeeperWatcherBase.java:159)
        at org.apache.pulsar.metadata.impl.PulsarZooKeeperClient$Builder.build(PulsarZooKeeperClient.java:259)
        at org.apache.pulsar.metadata.impl.ZKMetadataStore.<init>(ZKMetadataStore.java:104)
```

Make the necessary changes in configuration and do a dry run to confirm values are going to deploy correctly. The below command writes all rendered yaml to output.yaml.

```bash
helm install --dry-run --debug -n "pulsar" "pulsar" xxxxxx >> output.yaml
```

With the yaml and configuration validated, remove the namespace all-together and re-install (it's immutable).

```bash
kubectl delete namespace pulsar
helm upgrade -i -n "pulsar" -f ./my-values.yaml --create-namespace pulsar xxxxxx
```