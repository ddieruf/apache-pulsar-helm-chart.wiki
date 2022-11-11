# Testing

## Unit Testing

This chart uses the [helm-unittest](https://github.com/quintush/helm-unittest/blob/master/README.md) project to overcome potential mis-configurments and logical mis-alignments. Each K8s object in a component has a set of tests that are run prior to creating a Helm release. Unlike Helm's testing, these tests are not Kubernetes aware. They put the values in a specific state and ensure templating has created well-formed yaml with expected values. A secondary step is taken after the tests pass to do a dry-run in Helm. This is Kubernetes aware and will validate each object's configuration against the given K8's current context version.

Unit testing is not something meant for the consumer of this chart. The tests are run against any change introduced and must pass before a new release of the chart is issued. Refer the "tests" folder in each component sub chart to see more.

## Integration Testing

Integration testing can also be thought of as smoke testing. A suite of tests are tied to the example values files. Each example file has a set of tests to validate that deployment.

### Bare Minimum
a minimal Pulsar cluster with no security

Chart install command

```shell
helm upgrade "my-cluster" -i --create-namespace -n "" -f bare-minimum.yaml
```
Chart test command

```shell
helm test --filter test-suite=bare-minimum
```

### Secure Edge

Chart install command
```shell
helm upgrade "my-cluster" -i --create-namespace -n "" -f secure-edge.yaml
```
Chart test command
```shell
helm test --filter test-suite=secure-edge
```

### Custom CA

### Service Monitors

### all secure

### custom tenant namespace topics

## Testing you own cluster configuration

Helm testing is designed for dynamics. Say you want to create a Pulsar cluster that was bare minimum but had data persistence.

```shell
helm upgrade "my-cluster" -i --create-namespsace -n "apache-pulsar" -f bare-minimum.yaml -f data-persistence.yaml
```

Then you wanted to test that configuration.

```shell
helm test "my-cluster" -n "apache-pulsar" --filter "test-suite=bare-minimum,test-suite=data-persistence"
```