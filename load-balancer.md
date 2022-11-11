# Creating a Load Balancer

The Proxy's K8s service defaults to a type of "LoadBalancer". This requires that an existing load balancer service be pre-configured before deploying the chart. The load balancer should have provisions for the http(s) port and the pulsar(+ssl) ports. The default port values are:

```yaml
global:
  secureClusterEdge: false
proxy:
  service:
    ports:
      http: 8080
      pulsar: 6650
```
```yaml
global:
  secureClusterEdge: true
proxy:
  service:
    ports:
      https: 8081
      pulsarSsl: 6651
```

Either consult your chosen cloud's documentation to create a load balancer and properly route to the K8s cluster, or use Bitnami's chart to deploy a [MetalLB load balancer](https://metallb.universe.tf/) in a bare-metal cluster.

```yaml
helm repo add my-repo https://charts.bitnami.com/bitnami
helm install my-release my-repo/metallb
```

Then gather the IP's your router will be offering to the Load Balancer for use (the example below uses 192.168.10.1 thru 192.168.10.5) and deploy the pool configuration.

```yaml
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: my-ip-pool
  namespace: metallb-system
spec:
  addresses:
  - 192.168.10.1-192.168.10.5
```

Then "advertise" the load balancing service to the cluster

```yaml
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: example
  namespace: metallb-system
spec:
  ipAddressPools:
  - my-ip-pool
```

Optionally you can configure the Proxy's service to use a specific IP pool. The default is to choose from all available pools.

```yaml
proxy:
  service:
    annotations:
      metallb.universe.tf/address-pool: my-ip-pool
```