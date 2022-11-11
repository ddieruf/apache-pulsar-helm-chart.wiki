
To create a simple certificate authority and cluster issuer use the following

```bash
helm repo add jetstack https://charts.jetstack.io
helm upgrade -i --namespace cert-manager --version v1.8.0 --create-namespace --set installCRDs=true cert-manager jetstack/cert-manager
kubectl apply -n cert-manager -f https://gist.githubusercontent.com/ddieruf/e2c6c30fbe3811a49244a743f5ad47aa/raw/86beaa4a1985997952fcdece7435eb68fbc3133b/selfsigned-ca-clusterissuer.yaml
```
Once that is created a new TLS secret will have the CA's certificate. Use the script below to retrieve this, as you will need this to communicate with the cluster

```bash
kubectl get secret -n cert-manager selfsigned-ca-tls -o json -o=jsonpath="{.data.tls\.crt}" | base64 -d > ./ca.crt
```

Then to give all components a certificate and create secure inter-component communications

```yaml
interComponentTls:
  enabled: true
  issuerRef:
    name: myIssuer.local-issuer
    kind: ClusterIssuer
```