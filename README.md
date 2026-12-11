<div align="center">

# gitops-platform-config

**The desired state of the platform's Kubernetes environments. Argo CD watches this repository and makes the cluster match it.**

[![Validate manifests](https://github.com/joue-zero/gitops-platform-config/actions/workflows/validate.yml/badge.svg)](https://github.com/joue-zero/gitops-platform-config/actions/workflows/validate.yml)
![Argo CD](https://img.shields.io/badge/Argo_CD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white)

</div>

A change reaches the cluster by being merged here. Nothing is pushed into the cluster by a pipeline, and nobody runs `kubectl apply`. The application code, the Helm chart and the Terraform live in [`gitops-platform`](https://github.com/joue-zero/gitops-platform).

![GitOps with Argo CD](docs/gitops-argocd.svg)

## How it works

1. Terraform installs Argo CD right after the cluster, with one **root Application** that points at [`apps/`](apps/).
2. The root Application deploys every manifest in `apps/` (the **app-of-apps** pattern). A new workload is a pull request, not a Terraform change.
3. Each Application renders the chart from the application repository with the values in [`envs/`](envs/). `prune` removes what leaves Git and `selfHeal` reverts manual changes.

The dev environment is destroyed every night. A recreated cluster gets Argo CD from Terraform and everything else from this repository, with no manual bootstrap.

## Release and rollback

| Action | How |
|---|---|
| **Release** | A commit that sets `image.tag` in `envs/<env>/values.yaml` to the git SHA of an image already in ECR. The `update-gitops` job in the application repository's CI makes that commit after every image push |
| **Rollback** | `git revert` that commit. Argo CD rolls the previous SHA back |
| **Drift** | Manual changes to the cluster are reverted by `selfHeal` |
| **Removal** | Anything deleted from Git is pruned from the cluster |

The release commit needs the `GITOPS_CONFIG_TOKEN` secret in the application repository: a fine-grained token with *Contents: read and write* on this repository only.

## Layout

| Path | Purpose |
|---|---|
| [`apps/project.yaml`](apps/project.yaml) | AppProject for the workloads: allowed source repositories, destination namespace, and cluster-scoped resources (Namespace only) |
| [`apps/gitops-app-dev.yaml`](apps/gitops-app-dev.yaml) | Dev Application. Chart from the application repository, values from this one. Enforces the `restricted` Pod Security profile on its namespace |
| [`apps/platform-addons-project.yaml`](apps/platform-addons-project.yaml) | AppProject for upstream add-ons, which need the cluster-scoped RBAC the app project deliberately lacks |
| [`apps/metrics-server.yaml`](apps/metrics-server.yaml) | metrics-server from its upstream chart (pinned to 3.14.0), so the HPA can read CPU usage |
| [`envs/dev/values.yaml`](envs/dev/values.yaml) | Dev overrides of the chart defaults: image tag, ALB Ingress and the HPA |
| [`.github/workflows/validate.yml`](.github/workflows/validate.yml) | CI: validates the manifests against the Argo CD CRD schemas and renders each environment against the real chart |

## Design choices

- **Two AppProjects, least privilege.** The workload project may only deploy to the `app` namespace and may create only Namespaces at cluster scope. Upstream add-ons live in a separate project that is allowed the cluster RBAC they need. Both carry sync-wave `-1`, so they exist before the Applications that use them.
- **Two sources per Application.** The chart comes from the application repository and the values come from this one (`$values` reference), so the chart and the environment configuration are versioned independently.
- **Hardened by default.** The app namespace is labelled to enforce the `restricted` Pod Security profile. Sync options include `ServerSideApply` and `PruneLast`, with retry and backoff.
- **Validated before it merges.** Every pull request runs `kubeconform` against the Argo CD CRD schemas, then renders every environment against the real chart and validates the result.

## Using Argo CD

The API server is not exposed publicly:

```bash
aws eks update-kubeconfig --name gitops-platform-eks --region eu-central-1
kubectl -n argocd port-forward svc/argocd-server 8080:443   # https://localhost:8080, user: admin
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d
```

Your IAM identity needs a cluster access entry. Set the `EKS_ADMIN_PRINCIPALS` repository variable of the application repository (for CI-created clusters) or `eks_admin_principals` in `terraform.tfvars` (for local applies).

## Adding workloads and environments

- **Workload:** add an Application manifest to `apps/`.
- **Environment:** add `envs/<env>/values.yaml` and an Application pointing at it, with its own namespace. Pin the chart `targetRevision` to a tag for production, and switch to an `ApplicationSet` once several environments exist.

## Known limitations

- The dev Application tracks the chart on `main`, so chart changes reach dev as soon as they merge.
- Destroy deletes the root Application first, which cascades to the workloads. This is safe while they create only in-cluster resources. Because the Ingress creates a load balancer, its controller must still be running during the cascade, which is why Terraform installs the AWS Load Balancer Controller and destroys it after Argo CD.
