# Microservice deployment with Helm

These commands use Helm 3 and kubectl. Start in the repository root.

```bash
cd helm-chart-microservices
helm version --short
```

Run all remaining commands from `helm-chart-microservices`. Use the argument order `RELEASE CHART -f VALUES_FILE`. Both paths are relative to the working directory. The chart directory must contain `Chart.yaml`.

## 1. Validate the chart locally

```bash
helm lint ./charts/microservice -f ./values/email-service-values.yaml
helm template emailservice ./charts/microservice -f ./values/email-service-values.yaml
```

Expect a Deployment and a Service. Email listens on container port `8080` and exposes Service port `5000`. Add `--show-only templates/deployment.yaml` to inspect just the Deployment.

<details>
<summary>Check all 11 values files after changing shared templates</summary>

```bash
(
  set -e
  for values_file in ./values/*-values.yaml; do
    chart_path=./charts/microservice
    if [ "$values_file" = ./values/redis-values.yaml ]; then
      chart_path=./charts/redis
    fi
    helm lint "$chart_path" -f "$values_file" --quiet
    helm template validation "$chart_path" -f "$values_file" >/dev/null
    printf 'PASS %s\n' "$values_file"
  done
)
```

</details>

## 2. Install or update one release

Confirm the cluster and namespace first. Use the existing release namespace for upgrades.

```bash
kubectl config current-context
helm list -A
NS=microservices
```

```bash
helm upgrade --install emailservice ./charts/microservice \
  -f ./values/email-service-values.yaml \
  --namespace "$NS" --create-namespace --atomic --timeout 5m
```

Helm 3 waits for readiness with `--atomic`. A failed upgrade rolls back that release. A failed first install removes it. Check application behavior separately.

For environment overrides, append a second `-f` with your environment file. Later files win, then `--set`. Supply the full `containerEnvVars` list when overriding it.

## 3. Verify and troubleshoot

```bash
helm status emailservice -n "$NS"
helm get values emailservice -n "$NS"
kubectl get deployments,pods,svc -n "$NS"
kubectl logs deployment/emailservice -n "$NS" --tail=100
kubectl get events -n "$NS" --sort-by=.metadata.creationTimestamp
```

## 4. Roll back if needed

```bash
helm history emailservice -n "$NS"
```

Choose a known good revision from history. Replace `1` below before running.

```bash
helm rollback emailservice 1 -n "$NS" --wait --timeout 5m
```

## Deploy the full application

Use [install.sh](install.sh) as a reference for release names, chart paths and values files. The script assumes a fresh installation in the current namespace. For repeatable deployments, follow step 2 for each release. Deploy the frontend last.

- Set `AD_SERVICE_ADDR` to `adservice:9555` in [frontend-values.yaml](values/frontend-values.yaml) to match the [ad service port](values/ad-service-values.yaml).
- Deploy `rediscart` with `./charts/redis -f ./values/redis-values.yaml --set appReplicas=1`. Each replica stores data independently in `emptyDir`. Use persistent storage if carts must survive Pod replacement.
- Before production deployment, configure readiness probes and CPU and memory requests and limits in the shared Deployment template.

Preview the frontend with internal access. Include the same override when deploying to avoid creating the default cloud LoadBalancer.

```bash
helm template frontendservice ./charts/microservice \
  -f ./values/frontend-values.yaml --set serviceType=ClusterIP
```

After deployment, use the Kubernetes Service name `frontend` for [local access](http://localhost:8080). Helm commands use the release name `frontendservice`.

```bash
kubectl port-forward svc/frontend 8080:80 -n "$NS"
```

## Uninstall a release

```bash
helm uninstall emailservice -n "$NS"
```
