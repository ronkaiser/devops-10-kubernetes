# Microservice deployment with Helm and Helmfile

Start in the repository root. Use Helm for individual releases and [Helmfile](#manage-releases-with-helmfile) for the full application.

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
  --namespace "$NS" --create-namespace --rollback-on-failure --timeout 5m
```

Helm 4 uses `--rollback-on-failure` to restore the previous successful revision if an upgrade fails. For Helm 3, use `--atomic` instead.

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

[helmfile.yaml](helmfile.yaml) defines all 11 releases and their values files. Review these settings before deployment.

- Set `AD_SERVICE_ADDR` to `adservice:9555` in [frontend-values.yaml](values/frontend-values.yaml) to match the [ad service port](values/ad-service-values.yaml).
- Deploy `rediscart` with `./charts/redis -f ./values/redis-values.yaml --set appReplicas=1`. Each replica stores data independently in `emptyDir`. Use persistent storage if carts must survive Pod replacement.
- Before production deployment, configure readiness probes and CPU and memory requests and limits in the shared Deployment template.

The frontend defaults to `LoadBalancer`. For internal access, set `serviceType: ClusterIP` in the frontend values file before running Helmfile. Preview the setting locally with Helm.

```bash
helm template frontendservice ./charts/microservice \
  -f ./values/frontend-values.yaml --set serviceType=ClusterIP
```

## Manage releases with Helmfile

Run from the directory containing `helmfile.yaml`. Confirm the target cluster and namespace before making changes.

```bash
NS=microservices
kubectl config current-context
helmfile -n "$NS" list       # Releases declared in helmfile.yaml
helm list -n "$NS"          # Releases installed in the cluster
helmfile -n "$NS" lint       # Validate charts with their configured values
helmfile -n "$NS" template   # Render Kubernetes manifests locally
```

### Preview and deploy

Choose one deployment command. `apply` updates only releases with changes. `sync` runs an install or upgrade for every selected release. Both examples prompt for confirmation with `-i` and wait for readiness.

```bash
helm plugin list             # diff and apply require the helm-diff plugin
helmfile -n "$NS" diff       # Preview changes against installed releases
helmfile -n "$NS" -i apply --wait
```

To synchronize all releases without a diff, use the following command.

```bash
helmfile -n "$NS" -i sync --wait
```

### Target one release

Use the release name from `helmfile list`. Keep the same selector when previewing and applying changes.

```bash
helmfile -n "$NS" -l name=emailservice diff
helmfile -n "$NS" -l name=emailservice -i apply --wait
```

### Verify the deployment

After deployment, use the Kubernetes Service name `frontend` for [local access](http://localhost:8080). Helm commands use the release name `frontendservice`.

```bash
kubectl port-forward svc/frontend 8080:80 -n "$NS"
```

## Remove releases

Uninstall one release with Helm.

```bash
helm uninstall emailservice -n "$NS"
```

With Helmfile, preview the selection before confirming removal.

```bash
helmfile -n "$NS" -l name=emailservice list
helmfile -n "$NS" -l name=emailservice -i destroy
```

**Full teardown** removes all 11 releases declared in this file, including Redis and its temporary cart data.

```bash
helmfile -n "$NS" -i destroy
```
