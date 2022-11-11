# Component Metrics

The chart has provisions for Prometheus formatted metrics collection and Grafana dashboards for observability.

## Quick get started

If you want a simple monitoring namespace in your K8s cluster that is ready to discover Pulsar serviceMonitors and dashboards, here's the helm command. Don't be alarmed by the use of `helm upgrade`. It will install the namespace and the chart if nothing exists. 

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

helm upgrade \
  prometheus \
  prometheus-community/kube-prometheus-stack \
  --version 35.3.1 \
  --values https://gist.githubusercontent.com/ddieruf/48cbdc6e72fa3cb1ec1e56d468952d5c/raw/208596975edc347f75f86d71a9786f52732ccff1/prometheus-values.yaml \
  --namespace monitoring \
  --create-namespace \
  --install
```

## Metrics

Enabling metrics means include special endpoints and deploying Prometheus ServiceMonitors for each component.
An easy way to get started is with [kube-prometheus-stack](https://github.com/prometheus-community/helm-charts/blob/main/charts/kube-prometheus-stack/README.md). Within you will find provisions for eaching other namespaces in a Kubernetes cluster for service monitors.

Each component has a [ServiceMonitor]()

Deploying prometheus directly

```yaml
apiVersion: monitoring.coreos.com/v1
kind: Prometheus
metadata:
  name: prometheus
spec:
  ...
  serviceMonitorNamespaceSelector:
    matchExpressions:
      - key: kubernetes.io/metadata.name
        operator: In
        values:
          - <REPLACE_WITH-the-pulsar-cluster-namespace>
          - ...
  serviceMonitorSelector:
    matchLabels:
      service_monitor: "1"
```

Deploying Prometheus using [prometheus-community/kube-prometheus-stack](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack) helm

```yaml
prometheusSpec:
  ...
  ruleSelectorNilUsesHelmValues: true
  serviceMonitorSelectorNilUsesHelmValues: false
```

## Dashboards

With metrics enabled you can optionally load per-configured Grafana dashboards as confimaps into the namepsace. Grafana has a special way of discovering new dashboards loaded using the label "grafana_dashboard". Along with the rest of your Grafana helm values, include the following to enable discovering.

```yaml
grafana:
  sidecar:
    dashboards:
      enabled: true
      label: "grafana_dashboard"
      searchNamespace: <REPLACE_WITH-pulsar-cluster-namespace> # or set this to "ALL"
      folderAnnotation: "grafana_dashboard_folder"
    ...
```