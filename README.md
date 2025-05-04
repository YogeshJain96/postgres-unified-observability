# Unified Observability Demo

![PG-Conf-Nepal-Demo-Flow.png](PG-Conf-Nepal-Demo.png)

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
