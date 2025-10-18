## Monitor Postgresql

#### Install CNPG Operator

```sh
kubectl apply --server-side -f \
  https://raw.githubusercontent.com/cloudnative-pg/cloudnative-pg/release-1.27/releases/cnpg-1.27.0.yaml
```

#### Verify deployment

```sh
kubectl get deployment -n cnpg-system cnpg-controller-manager
```

### Install Prometheus-stack

```sh
helm repo add prometheus-community \
  https://prometheus-community.github.io/helm-charts

helm upgrade --install \
  -f https://raw.githubusercontent.com/cloudnative-pg/cloudnative-pg/main/docs/src/samples/monitoring/kube-stack-config.yaml \
  prometheus-community \
  prometheus-community/kube-prometheus-stack
```

#### Create Cluster

```sh
kubectl apply -f cnpg/demo-cluster.yaml

kubectl cnpg status pgconf-eu-demo

#### Create table - add some data

```sql
create table demo(n int);

insert into demo values(999);

select * from demo;
```

#### Add Custom queries

```sh
kubectl apply -f cnpg/custom-monitoring.yaml
```

```sh
kubectl apply -f cnpg/curl-metrics.yaml
```

```sh
kubectl exec -ti curl-metrics -- curl -s 10.244.0.23:9187/metrics | grep demo
```

```sh
kubectl port-forward svc/prometheus-community-kube-prometheus 9090
```

#### Run pgBench to test some load

```sh
pgbench -i postgres
pgbench -j 2 -c 10 -T 100 postgres
pgbench -i -I d
```

Check for `cnpg_backends_total` metric

#### View grafana

```sh
kubectl port-forward svc/prometheus-community-grafana 3000:80
```

```
username: admin
password: prom-operator
```

CNPG Grafana Dashboard: https://github.com/cloudnative-pg/grafana-dashboards/blob/main/charts/cluster/grafana-dashboard.json
