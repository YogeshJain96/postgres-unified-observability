# Observability

![PG-Conf-Nepal-Demo-Flow.svg](PG-Conf-Nepal-Demo-Flow.svg)

```sh
kind create cluster
```

```sh
kustomize build config/k8s/ | kubectl apply -f -
```

```sh
kubectl port-forward svc/grafana 3000 -n observability
```

```sh
 kubectl port-forward svc/otel-collector 4317 -n otel
```
