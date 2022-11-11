# Cluster Security

Cluster security can be summed up in implementing one technology - TLS. Which means Transport Layer Security. Instead of TLS, you might know SSL as the protocol for securing traffic between a client and server. But quite a few years ago (1999) the SSL protocol spec was deprecated in favor of its successor, TLS.

The Apache Pulsar project utilizes TLS almost everywhere it can. But with so many options, it becomes difficult to ensure you have achieved truly encrypted communications between cluster components. And debugging is especially challenging due to typical TLS issues providing very little direction. Most of the challenges and abstract direction come from the certificate (and it's authority) being used for transport.

It is a goal of this cart to provide preconfigured certificate requests, so the installation and use of TLS is as much of a simple configuration setting as possible.

The chart breaks TLS communications into two main areas:

- [Edge Communications](#edge-communication)
- [Inter Component Communications](#inter-component-communication)

## Edge communication

One of the opinions this chart has, is that the broker should be an internal cluster component - not at the edge. The proxy should be the component at the edge forwarding communications on to the broker. At the edge, there are 2 services (ports) that need to be exposed. The web service for admin interactions and the pulsar service for messaging interactions. This chart does make a distinction between edge and inter component TLS. The two are not tied to another. The proxy could allow non-secure communications at the edge and secure communications between components (read below how this could be desirable). Or the more plausible configuration of requiring secure communications at the edge and non-secure inter-component communications.

### Where's the ingress?!

K8s ingress supports standard web ports (80 & 443) only. While it is possible in some ingress controllers to customize the port number, the typical is only the 2 web ports. Apache Pulsar needs more than a web port to function. It's needs a messaging port. Because of this, an Ingress is viewed as unneeded complexity because you would have to route the separate types of traffic different ways. And TLS termination gets difficult because the Proxy would want to handle it for both ports but the Ingress would want to handle it for the web port. So (at this point) a Proxy Ingress is not supported.

### TLS termination

Because a Load Balancer might be "in-front" (or north) of the Puslar cluster, you might have the option to terminate TLS within it. If TLS is terminated in the Load Balancer, the proxy is not using secure edge communications. Thus, you would set

```yaml
global:
  secureClusterEdge: false
```

If the Load Balancer was publicly available at https://pulsar.some-cool-domain.com and pulsar+ssl://pulsar.some-cool-domain.com:6651 and did the termination, it would forward requests on to the Proxy service over the non-secure port. No certificate would be created for the Proxy.

If you want true TLS communications, then the Load Balancer would not terminate TLS and continue the secure request on to the Proxy for termination. This is the default of cloud load balancers for Kubernetes and of MetalLB. In that case you would set

```yaml
global:
  secureClusterEdge: true
proxy:
  dnsName: pulsar.super-cool-domain.com
```

If the `EXTERNAL-IP` was available at https://pulsar.some-cool-domain.com and pulsar+ssl://pulsar.some-cool-domain.com:6651 then a certificate with that dnsName would be created and TLS would be terminated by the Proxy.

## Inter component communication

XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX

### Creating a component's JKS stores

When a certificate is generated, a special feature of cert-manager is used called the [truststore](https://cert-manager.io/docs/release-notes/release-notes-0.15/#general-availability-of-jks-and-pkcs12-keystores). Here's an [example app](https://www.jetstack.io/blog/securing-mysql-with-cert-manager/) using the feature. This feature builds a truststore using the CA's certificate and a keystore using the new certificate's key. [Here's the code](https://github.com/cert-manager/cert-manager/blob/master/pkg/controller/certificates/issuing/internal/keystore.go) if you need confirmation. This code uses a [community sourced project](https://github.com/pavlo-v-chernykh/keystore-go/) that is a golang implementation of a Java KeyStore. Once built and encoded with the generated secret value, the keystore.jks and truststore.jks keys are added to the TLS object and a JKS secret object is saved.

Every certificate in this chart uses the JKS option of the truststore feature.  When secure communications are enabled, that generated JKS store is combined with the option to specify the default stores in a JVM. These create an explicit, controlled, secure area for the given component to run within.

### Combine the JKS stores with the Pulsar environment

When the Pulsar binary is run (ie: /pulsar/bin/pulsar some-service) it [sources an environment file](https://github.com/apache/pulsar/blob/master/bin/pulsar#L120-L123) to help bootstrap the JVM. There is a specific var used during bootup named `PULSAR_EXTRA_OPTS`. This variable can hold many configuration options to customize how the JVM runs. The chart uses that variable to overwrite the default trust and key stores with the values from the certificate. The added values are

```bash
-Djavax.net.ssl.trustStorePassword
-Djavax.net.ssl.keyStorePassword
-Djavax.net.ssl.keyStore
-Djavax.net.ssl.trustStore
```

You'll notice that the pulsar_env file doesn't set PULSAR_EXTRA_OPTS. That is because the values for trustStorePassword and keyStorePassword are very sensitive and should not be written to a file. Ever. So the chart sets the `PULSAR_EXTRA_OPTS` variable as an "env" value in the component's statefulset or deployment definition.

Each component's pod mounts the certificate's TLS secret and the newly created JKS secret at /pulsar/jks/. This connects the truststore feature of cert-manager with the component's JVM environment. So the service that the component is running simply uses default truststore and keystore functions, that are pointed to the mount.

### Creating Pulsar's chain of trust

Apache Pulsar supports [using a custom keystore for TLS](https://pulsar.apache.org/docs/security-tls-keystore/).

```bash
keytool -keystore keystore.jks -alias "certificate" -validity <certificate-duration*> -genkeypair -keyalg RSA
keytool -keystore truststore.jks -alias "ca" -import
```

* the default duration is 90 days, [see this spec](https://cert-manager.io/docs/reference/api-docs/#cert-manager.io/v1.CertificateSpec)