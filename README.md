# Module 10 - Container Orchestration with Kubernetes

**Demo projects** — Deploy applications on Minikube and Linode Kubernetes Engine (LKE), pull private images from Amazon ECR, and manage an online shop with Kubernetes manifests, Helm and Helmfile.

**Technologies used** — Kubernetes, kubectl, Minikube, Docker, Helm, Helmfile, Linode LKE, Amazon ECR, NGINX, MongoDB, Mongo Express, Mosquitto and Redis.

## Description

The first projects show how Kubernetes runs containers, connects applications to databases and supplies configuration. The online shop then demonstrates three ways to manage the same application. Start with individual Deployments and Services, package repeated configuration into reusable Helm charts, and coordinate all 11 releases with Helmfile.

## Learning objectives

- Trace traffic from an Ingress through a Service to a container.
- Use ConfigMaps and Secrets for environment variables, mounted files and registry credentials.
- Choose storage based on whether data must survive Pod replacement.
- Preview a deployment, verify its rollout and troubleshoot failed Pods.

## Demo projects

| Project | Implementation | Files and commands |
| --- | --- | --- |
| 1. MongoDB and Mongo Express | Run both applications on Minikube. Use a ConfigMap for the database address and a Secret for credentials. | [Local deployment](demo-deploying-application/README.md) |
| 2. Mosquitto | Mount broker configuration and credentials as files. Inspect the mounted paths inside the Pod. | [ConfigMap and Secret volumes](configmap-and-secret-volume-types/README.md) |
| 3. Stateful MongoDB on LKE | Install a MongoDB replica set with Helm, provision Linode block storage and route traffic to Mongo Express through NGINX Ingress. | [Managed cluster deployment](helm-demo/README.md) |
| 4. Private container images | Build the Node.js application, push its image to Amazon ECR and reference a registry Secret through `imagePullSecrets`. | [Application](js-app/README.md) · [Registry commands](deploying-images-from-private-docker-repo/cli-commands.md) |
| 5. Online shop on Kubernetes | Map service dependencies and review ports, probes and resource settings before deploying the shop on LKE. | [Application source](microservices-demo/README.md) · [Kubernetes manifests](helm-chart-microservices/config.yaml) |
| 6. Reusable Helm charts | Share one chart across ten application services. Supply per-service values and use a separate chart for Redis. | [Charts](helm-chart-microservices/charts/) · [Values](helm-chart-microservices/values/) |
| 7. Deploy with Helmfile | Preview changes, synchronize releases and target a single service by name. | [Helmfile configuration](helm-chart-microservices/helmfile.yaml) · [Command reference](helm-chart-microservices/README.md) |

## Prerequisites

Install Docker, Minikube and kubectl for local exercises. The managed projects use an LKE cluster and its kubeconfig. The registry project uses AWS CLI credentials with access to the target ECR repository. Install Helm and Helmfile for the chart projects, plus the Helm Diff plugin for `helmfile diff` and `helmfile apply`.

## Quick start

Run commands from the repository root. For a local cluster, start Minikube and verify the active context before applying manifests.

```bash
minikube start
kubectl config current-context
kubectl get nodes
```

### Preview the online shop locally

These checks render manifests without changing the cluster. Expect 11 releases, each with a Deployment and a Service.

```bash
helmfile -f helm-chart-microservices/helmfile.yaml list
helmfile -f helm-chart-microservices/helmfile.yaml lint
helmfile -f helm-chart-microservices/helmfile.yaml -l name=emailservice template
```

Use the [Helm and Helmfile guide](helm-chart-microservices/README.md) for deployment and rollback. Choose one deployment method per namespace to avoid ownership conflicts between `config.yaml` and Helm.

## Validation

After deploying the shop, set `NS` to the namespace used during installation. Check Pod readiness and Service endpoints before testing the frontend.

```bash
NS=microservices
kubectl get deployments,pods,services -n "$NS"
kubectl get endpointslices -n "$NS"
kubectl get events -n "$NS" --sort-by=.metadata.creationTimestamp
kubectl port-forward -n "$NS" service/frontend 8080:80
```

Open [localhost:8080](http://localhost:8080) while port forwarding runs. Add an item to the cart to test the frontend, cart service and Redis together.

## Before deploying to a shared cluster

- Replace sample passwords, registry addresses and Ingress hosts with environment-specific settings. Keep credentials and kubeconfig files out of Git.
- Confirm the frontend uses `adservice:9555`. Review every `LoadBalancer` Service for intended network exposure.
- Configure application readiness probes and resource requests and limits. The Redis chart uses `emptyDir`, so replacing its Pod discards cart data.
- For the standalone [NGINX example](yaml-configuration-files/README.md), align the Service target port with the NGINX listener. The supplied Service targets `8080`, while the default image listens on `80`.

## Cleanup

Use the same namespace and deployment tool used for installation. Review the [Helmfile teardown commands](helm-chart-microservices/README.md#remove-releases) before removing the shop. Check remaining storage and cloud load balancers before deleting the cluster.

```bash
kubectl get services,pvc -n "$NS"
```

For local work, `minikube stop` stops the cluster and preserves its state.

## References

- [kubectl command reference](useful-k8s-commands/useful-commands.md)
- [Kubernetes YAML configuration](yaml-configuration-files/README.md)
- [Ingress, TLS and Gateway API](ingress/README.md)
- [Kubernetes documentation](https://kubernetes.io/docs/) · [Helm](https://helm.sh/docs/) · [Helmfile](https://helmfile.readthedocs.io/)
