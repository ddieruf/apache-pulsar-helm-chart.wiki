## Secure Connections

If the ingress has tls enabled then the termination will happen there. If it's disabled but secureEdge is set to true, then the TLS termination will happen at the proxy itself. Either way it's using the same certificate and CA to do the handshake.

Service ports follow this same logic. If the proxy is doing the termination itself, then only the secure ports are enabled. Otherwise the default ports are enabled.

## Configuring the proxy

Todo: provide an example
