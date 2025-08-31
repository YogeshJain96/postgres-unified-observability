## CNPG Montiroing via OpenTelemetry using SigNoz

```sh
# Create Kind Cluster

kind create cluster

# Deploy CNPG

## Install CNPG Operator

kubectl apply --server-side -f \
  https://raw.githubusercontent.com/cloudnative-pg/cloudnative-pg/release-1.27/releases/cnpg-1.27.0.yaml

kubectl get deployment -n cnpg-system cnpg-controller-manager

## Create a CNPG Cluster

kubectl apply -f cnpg/demo.yaml

kubectl cnpg status demo

# Deploy OTEL Collector

kustomize build otel/ | kubectl apply -f -

# Deploy SigNoz

helm repo add signoz https://charts.signoz.io
helm repo update
helm install signoz signoz/signoz \
   --namespace signoz --create-namespace \
   --wait \
   --timeout 1h \
   -f signoz/values.yaml

kubectl port-forward -n signoz svc/signoz 8080:8080
```

