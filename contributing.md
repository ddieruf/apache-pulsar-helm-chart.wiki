# Contributing to the project

If you see an issue or have suggestions of how we can make the chart better please open an issue and suggest.

## Adding new components

When developing new components for the chart, please make sure to have provisions for each of the below features. In the root folder of the project you will find a "template" folder. You can copy that into "charts/apache-pulsar/charts" and rename it as your component. To help get started a few shortcuts have been placed in that template chart, that you can do a global replacement on.

| Shortcut                       | Replacement                                                                          |
|--------------------------------|--------------------------------------------------------------------------------------|
| %%CHART_NAME%%                 | The name of the chart. Allowed chars are 0-9a-z and dash(-) . Keep it lowercase.     |
| %%CHART_NODE_NAME%%            | A camelCase name of the chart. Alphanumeric only.                                    |
| %%PROJECT_DOCUMENTATION_URL%%  | The url to the src project for the component (assuming it's open source).            |
| %%IMAGE_NAME%%                 | The URL of the image in the form: `my-image-repo/my-image-name`                      |
| %%IMAGE_TAG%%                  | The image tag.                                                                       |
| %%SERVICE_PORT_UNSECURE_NAME%% | The unsecure port name, ie: `http`.                                                  |
| %%SERVICE_PORT_UNSECURE_PORT%% | The unsecure port number, ie: `8080`.                                                |
| %%SERVICE_PORT_SECURE_NAME%%   | The secure port name, ie: `https`.                                                   |
| %%SERVICE_PORT_SECURE_PORT%%   | The unsecure port number, ie: `8081`.                                                |
| %%CONTAINER_COMMAND%%          | The startup command for the component, ie: `/pulsar/bin/pulsar bookie`               |
| %%PERSISTENCE_MOUNT_PATH%%     | If the component persists data, the mount path used. Ie: `/pulsar/data/my-component` |
| %%LOG_PERSISTENCE_MOUNT_PATH%% | If the component persists logs, the mount path used. Ie: `/pulsar/logs/my-component` |

### metrics offload

The `serviceMonitor` that points to a web or metrics port in the component's `service`. Service monitor works great with headless services. [Here](https://github.com/prometheus-operator/prometheus-operator/blob/main/Documentation/user-guides/getting-started.md) is an example that uses a service monitor.

Include the .xxx area in values.yaml.

### observability dashboard

Additional dashboard(s) in "charts/apache-pulsar/files/dashboards". The json follows [Grafana's spec](https://grafana.com/docs/grafana/latest/dashboards/build-dashboards/view-dashboard-json-model/). Here is a [guide to creating your first dashboard](https://grafana.com/docs/grafana/latest/getting-started/build-first-dashboard/).

Include the .xxx area in values.yaml.

### secure communications (TLS)

There are quite a few object involved in achieving secure communications. The first is the certificate request. 

Include the .xxx area in values.yaml.

### at the edge or internal component


### configurations

Include the .config area in values.yaml.

### service (headless)

Include the .service area in values.yaml.

### probes

Include the .livenessProbe area in values.yaml.
Include the .readinessProbe area in values.yaml.
Include the .startupProbe area in values.yaml.

### deployment or statefulset