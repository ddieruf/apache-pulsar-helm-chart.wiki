# Cluster Life Cycle Stages

| Stage                 | Object(s)                            | Pre-req to start                              |
|-----------------------|--------------------------------------|-----------------------------------------------|
| Stage 1: Storage      |                                      |                                               |
|                       | Metadata store statefulset           | (none)                                        |
|                       | Initialize cluster data job          | All metadata pods running (readiness probe)   |
|                       | Data store statefulset               | Initialize cluster data job complete          |
| Stage 2: Messaging    |                                      |                                               |
|                       | Broker statefulset                   | Stage 1 complete                              |
|                       | Create tenants/namespaces/topics job | Broker pods running (readiness probe)         |
|                       | Proxy deployment                     | Create tenants/namespaces/topics job complete |
| Installation complete |                                      |                                               |
|                       | Post install cleanup job             | All stages complete                           |