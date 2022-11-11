# About the chart

Production-grade Apache Pulsar clusters have a huge amount of configurations. Quite a few are very low level and until you know exactly how the cluster will be consumed, the defaults are just fine. But how can you make the distinction between safe defaults and needed customization? This chart attempts to approach a cluster's deployment in a different way from [today's official pulsar helm](https://pulsar.apache.org/docs/helm-overview). There are a few notable differences

## 1 Life Cycle Management

When installing or upgrading a helm chart, the return code from the helm command should reflect if the cluster is -actually- working. With Pulsar, this is an easy thing to know (produce and consume successfully) but a very difficult thing to debug due to so many components. Instead of trying to install a full cluster and then testing for success, this chart approaches deployment in a component-by-component way. It uses a combination of probes and the [k8s-wait-for](https://github.com/groundnuty/k8s-wait-for) project to create a lifecycle flow. To complete a given lifecycle stage, probes on the components must pass. The startup, liveness, and readiness probes get progressively stricter about what "healthy" is for the component. Then either the next stage is started or the deployment stops and returns a non-zero result. Leaving all objects created in-tact for debugging.

[Read more about life cycle stages](./life-cycle-stages.md)

## 2 Secure Communications

In general the two most popular choices made when deploying Pulsar are weather to require secure (TLS) communications at the edge (proxy, broker, administration, beam, etc) and weather to require secure (TLS) communications between components within the cluster. Pulsar has provisions for both but adapting certificates to each component's nuances gets complicated quickly. Where should the lime be drawn between internal cluster authorities and use of default trust stores? This chart makes a clear distinction by requiring an existing certificate issuer - there are no provisions to create an internal authority. But this introduces different complexities around know exactly what each component needs to request a certificate be created. So each component has a certificate request template pre-configured, with a global issuer. An example of this is subject alternate names. Each component in this chart defines a certificate request object with SAN's already configured.

Two key disciplines in this chart are immutability and bare minimum configurations. Trust stores are a good example of bare minimum configuration. Instead of defaulting to the operating system's store and then adding custom items to it, this chart expects the certificate issuer to provide a fully built (very specific) JKS trust store. In turn all component JVM's are configured to only use that store.

Of course not everyone wants this kind of certificate management. It's not uncommon for the certificates in a Pulsar cluster to be issued externally by a system that has no connection to Pulsar's deployment. So, this chart provides the ability to use an existing TLS secret and JKS store, overriding certificate creation completely.

[Read more about cluster security](./cluster-security.md)

## 3 Component Charts

A production-grade Pulsar cluster is not just one deployable. A side effect of being a distributed system (cloud-native) is managing different deployable components that make up the intended
solution. Helm is a perfect fit for such work. Proxy, broker, data store, and meta data store are good examples of different deployable working together. But each have their own nuances and each
deserve their own chart. There is a balance between maintaining a collection of stand alone individual charts and a single chart with one huge values file. This chart weighs the two by using Helm's
sub-chart feature. It comes with a significant amount of value inheritance structure and template overriding, while still maintaining each component's best practices.

Some components need knowledge of how other components are configured (or addressed). Some components need to influence how other components are deployed. The parent chart (named `apache-pulsar`)
has the ability read and override each sub-charts values. Also, the parent chart can create template functions with the same name as a sub-char's functions to override its return value.

### Deployment Choreography

The parent chart's purpose is to choreograph a Pulsar cluster's deployment. Making sure component-to-component dependencies are honored and exposing global configurations that all sub charts should use. Additionally, the parent chart is a single interface for configuring all components. It's common for someone new to Pulsar to only configure the cluster-wide values and over time get deeper and deeper into each component's individual values. The parent chart can grow with your needs over time.

## 4 Deployment Stability

As mentioned above, this chart attempts a stage-based deployment approach. Expecting each stage to pass before continuing on to the next. Failed deployments are usually a result of mis-configured components or mis-aligned features. An example is the adminServer flag in the data-store component. Its readiness probes assume the adminServer is enabled and pings an endpoint that would only work if the server is running. If the adminServer is disabled the probe would not work, thus never marking the pod as healthy. Turning the server on or off is a simple config value, but reconfiguring the probe is an involved values change. It's a false negative due to a mis-aligned feature and should be caught before deployment.

[Read more about cluster testing](./testing.md)