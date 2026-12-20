<h1 align="center">Store on Amazon EKS</h1>

<p align="center">
  <img src="docs/evidence/aws-logo.png" alt="AWS" width="140">
</p>

<p align="center">
  <a href="https://www.terraform.io/"><img src="https://img.shields.io/badge/IaC-Terraform-7B42BC.svg" height="24" alt="Terraform"></a>
  <a href="https://aws.amazon.com/"><img src="https://img.shields.io/badge/Cloud-AWS%20us--east--1-232F3E.svg" height="24" alt="AWS"></a>
  <a href="https://aws.amazon.com/eks/"><img src="https://img.shields.io/badge/Orchestration-Amazon%20EKS-FF9900.svg" height="24" alt="EKS"></a>
  <a href="https://helm.sh/"><img src="https://img.shields.io/badge/Packaging-Helm-0F1689.svg" height="24" alt="Helm"></a>
  <a href="https://argo-cd.readthedocs.io/"><img src="https://img.shields.io/badge/CD-Argo%20CD-EF7B4D.svg" height="24" alt="Argo CD"></a>
  <a href="https://karpenter.sh/"><img src="https://img.shields.io/badge/Autoscaling-Karpenter-FFA500.svg" height="24" alt="Karpenter"></a>
  <a href="https://github.com/oliversims/aws-eks-store-platform"><img src="https://img.shields.io/badge/Source-private%2C%20on%20request-24292F.svg" height="24" alt="Source: private, on request"></a>
</p>

**DevOps Platform Portfolio** · **Oliver Sims**

An eight-service store on Amazon EKS. It covers the work a DevOps / platform engineer owns day to day: infrastructure as code, secure networking, container delivery, GitOps, observability, and operations. Terraform owns the platform. GitHub Actions builds images into private ECR. Helm values in Git are the deploy contract. Argo CD reconciles the cluster. A published GitHub Release is the only path that changes what the cluster runs.

> **Note:** This repository is the public portfolio write-up. Application source, Terraform, Helm, Kubernetes manifests, and operator scripts remain in **private** repositories and are available on request. After end-to-end validation, **all AWS infrastructure was destroyed** to avoid ongoing EKS, NAT, and load balancer cost. Screenshots in this report are from that run. The same stacks recreate from the runbooks in the private repositories.

| Setting | Value |
|---------|-------|
| Region | `us-east-1` |
| Environment | `store-dev` |
| Cluster | `store-dev-store` |
| DNS | `simsoliver.com` |
| Release shown | `v1.0.1` |

## Contents

1. [What was built](#what-was-built)
2. [Architecture](#architecture)
3. [Delivery](#delivery)
4. [Infrastructure](#infrastructure)
5. [Security](#security)
6. [Observability](#observability)
7. [Operations](#operations)
8. [Design choices](#design-choices)
9. [Working with AI](#working-with-ai)
10. [Outcomes](#outcomes)

---

## What was built

| Area | What was built |
|------|----------------|
| Infrastructure | Terraform, one stack per concern, remote state in S3. Later stacks read earlier ones with `terraform_remote_state`. |
| Compute | EKS 1.34, three private `t3.large` nodes, Karpenter for overflow. |
| Delivery | GitHub Actions with OIDC to private ECR. A GitHub Release opens a pull request that bumps Helm image tags. Argo CD syncs from Git. |
| Data | DynamoDB for the catalog, Amazon MQ (RabbitMQ) for orders, DocumentDB for completed orders. |
| Edge | Two Application Load Balancers. ACM and Route 53 on `*.simsoliver.com`. WAF on the store load balancer only. |
| Security | Private subnets, Secrets Manager with Secrets Store CSI, EKS Pod Identity, IMDSv2, Pod Security Admission `restricted`, default-deny NetworkPolicy, ResourceQuota, image scanning. |
| Observability | Prometheus, Grafana, Alertmanager to Slack, Fluent Bit to CloudWatch, Beyla traces into Tempo. |
| Operations | Ordered create, check, and destroy scripts for platform, data, and the store. |

---

## Architecture

![Platform architecture: CI/CD, VPC, EKS, data stores, and observability](docs/architecture/store-architecture.png)

*Platform architecture: CI/CD, the VPC, EKS, data stores, and observability.*

Public subnets hold the internet gateway, NAT gateway, and load balancers. Private subnets hold the nodes and the data stores.

Two Application Load Balancers share the edge:

- **Store** (`group.name: store`), with WAF, for `store.simsoliver.com` and `store-admin.simsoliver.com`.
- **Ops**, for Grafana and Argo CD. No WAF on this path.

### Request and data path

TLS terminates at the store load balancer. The storefront calls the catalog and the order API. The admin UI calls the catalog and the makeline worker. Placing an order publishes to Amazon MQ. The makeline worker consumes that queue and writes the completed order to DocumentDB. Ask AI goes from the admin UI through the catalog service to a Python service that calls OpenAI. Two simulators stay inside the cluster and have no public URL.

![Service topology from the load balancer through the data stores](docs/architecture/service-architecture.png)

*Service architecture from ingress through the data stores.*

| Service | Language | Port | Role |
|---------|----------|------|------|
| store-front | Vue | 80 → 8080 | Catalog and cart (`store.simsoliver.com`) |
| store-admin | Vue | 80 → 8081 | Products, orders, Ask AI (`store-admin.simsoliver.com`) |
| product-service | Rust | 3002 | Catalog in DynamoDB `store-products` |
| order-service | Node.js | 3000 | Accepts an order and publishes it to Amazon MQ |
| makeline-service | Go | 3001 | Consumes the queue and writes completed orders to DocumentDB |
| ai-service | Python | 5001 | Product copy through OpenAI |
| virtual-customer | Rust | — | Shopper simulator, 20 orders per hour |
| virtual-worker | Rust | — | Worker simulator, 10 orders per hour |

### Storefront

| ![Storefront catalog](docs/evidence/storefront-catalog.png) | ![Catalog continued](docs/evidence/storefront-catalog-continued.png) |
|:---:|:---:|
| Storefront catalog | Rest of the catalog |

### Admin

| ![Admin products](docs/evidence/admin-products.png) | ![Ask AI in progress](docs/evidence/admin-ask-ai-generating.png) | ![Ask AI description](docs/evidence/admin-ask-ai-generated.png) |
|:---:|:---:|:---:|
| Admin product list | Ask AI in progress | Ask AI description written back onto the product form |
| ![Admin orders](docs/evidence/admin-orders.png) | ![Order detail](docs/evidence/admin-order-detail.png) | ![Order completed](docs/evidence/admin-order-completed.png) |
| Admin orders, including simulator traffic | Order detail | Order completed |

### Repositories

Application code and platform code live in two private repositories. Argo CD clones only the application repository.

| Repository | Owns |
|------------|------|
| store-app | Service source, Dockerfiles, the shared Helm chart, per-service values, Argo CD applications, GitHub Actions |
| store-platform | Terraform, data stores, ECR and the GitHub OIDC role, cluster add-ons, operator scripts |

Folder layout of the private repositories (directories only):

```
store-platform/
├── platform/                     # Cluster and add-ons (one Terraform stack per folder)
│   ├── backend/                  # S3 remote state bucket
│   ├── vpc/                      # VPC, public+private /24s, NAT, S3 gateway endpoint
│   ├── acm/                      # ACM *.simsoliver.com + Route 53 validation
│   ├── eks/                      # EKS 1.34, node group, LBC, CSI, ExternalDNS, WAF
│   ├── karpenter/                # Controller + on-demand NodePool (t3/t3a overflow)
│   ├── cert_manager/             # cert-manager
│   ├── metrics/                  # Metrics Server (HPA)
│   ├── monitoring/               # kube-prometheus-stack, Grafana, Alertmanager
│   ├── tempo/                    # Distributed traces
│   ├── logging/                  # Fluent Bit → CloudWatch
│   ├── otel/                     # OpenTelemetry Operator, collector, Beyla
│   ├── argocd/                   # Argo CD on the ops ALB
│   └── scripts-platform/         # create / check / destroy the platform
├── github_actions_ecr/           # Private ECR repos + GitHub Actions OIDC role
├── secrets/                      # Secrets Manager (OpenAI, Amazon MQ, DocumentDB)
├── data/                         # Managed data plane
│   ├── products/                 # DynamoDB store-products
│   ├── documentdb/               # Completed orders
│   └── mq/                       # Amazon MQ (RabbitMQ) AMQPS 5671
├── scripts-data/                 # create / destroy the data stores
├── .cursor/                      # Project skills used with Cursor
└── docs/                         # Portfolio report, operations, teardown and restore runbooks

store-app/
├── src/<service>/                # Source and Dockerfile for each of the eight services
├── helm/                         # One shared chart (Deployment, Service, HPA, ConfigMap)
├── helm-values/                  # One values file per service
├── argocd/                       # ApplicationSet store, repository secret
├── k8s/
│   ├── ingress/                  # Store load balancer Ingress
│   ├── policies/                 # Namespace, NetworkPolicy, RBAC, ResourceQuota
│   └── secrets/                  # SecretProviderClass for Secrets Store CSI
├── scripts-store/                # create / check / destroy the store
└── .github/workflows/            # CI checks, per-service packaging, release images
```

---

## Delivery

A push to `main` builds and publishes only the service that changed. A GitHub Release promotes all eight services to the cluster. GitHub Actions holds no cluster credentials.

**Delivery flow:** GitHub Release → CI checks → eight images pushed to ECR → pull request that bumps Helm image tags → reviewed merge → Argo CD syncs the cluster.

### Continuous integration

Workflows live in the application repository. GitHub Actions assumes IAM role `store-dev-github-actions-ecr` through OIDC.

Every `package-*.yaml` workflow calls `ci-checks.yaml` first. Format, unit tests, secret scanning, and SAST must pass or the image is not published. Dependency audit and Trivy still run and print findings; they do not fail the job, because transitive CVEs change every week. ECR scan-on-push tracks those.

| Workflow | When it runs | What it does |
|----------|----------------|--------------|
| `ci-checks.yaml` | Called by each package workflow | Format and lint, static analysis, unit tests, dependency audit, Gitleaks, Semgrep, Trivy, smoke, Playwright where the UI has it, Syft SBOM. Sequential. |
| `package-<service>.yaml` | Push or pull request under `src/<service>/` | Runs ci-checks, then builds that image. A push to `main` publishes `store/<service>:<7-char-sha>`. A pull request builds and does not push. Helm values are not edited. |
| `package-all-services.yaml` | Manual | Builds all eight SHA tags. Leaves Helm values unchanged. |
| `release-container-images.yaml` | GitHub Release published | Builds all eight images as `store/<service>:<release-tag>`, then opens a pull request that sets `image.repository` and `image.tag` in `helm-values/*.yaml`. |

### Release run and pull request

Release `v1.0.1` built all eight images in about ten minutes and opened the Helm-values pull request **#4**. Merging it to `main` was the deploy, and Argo CD reconciled that commit.

<table>
  <tr><td colspan="2" align="center"><img src="docs/evidence/github-logo.png" alt="GitHub"></td></tr>
  <tr><td colspan="2" align="center">GitHub</td></tr>
  <tr>
    <td align="center"><img src="docs/evidence/github-actions-release-queued.png" alt="Release queued"></td>
    <td align="center"><img src="docs/evidence/github-actions-release-success.png" alt="Release v1.0.1 success"></td>
  </tr>
  <tr><td align="center">Release queued</td><td align="center">Release v1.0.1: eight images published, then Helm values updated</td></tr>
  <tr>
    <td align="center"><img src="docs/evidence/github-pr-helm-values-open.png" alt="Helm-values pull request opened"></td>
    <td align="center"><img src="docs/evidence/github-pr-helm-values-merged.png" alt="Helm-values pull request merged"></td>
  </tr>
  <tr><td align="center">The <code>github-actions</code> bot opened the Helm-values pull request</td><td align="center">Pull request #4 merged to <code>main</code></td></tr>
</table>

### ECR image tags

Tags are immutable. Each repository shows release tag `v1.0.1` and the SHA tags from `main`.

<table>
  <tr><td colspan="4" align="center"><img src="docs/evidence/ecr-private-repositories.png" alt="Private ECR repositories"></td></tr>
  <tr><td colspan="4" align="center">Private ECR repositories, one per service</td></tr>
  <tr>
    <td align="center"><img src="docs/evidence/ecr-product-service-tags.png" alt="product-service tags"></td>
    <td align="center"><img src="docs/evidence/ecr-order-service-tags.png" alt="order-service tags"></td>
    <td align="center"><img src="docs/evidence/ecr-store-front-tags.png" alt="store-front tags"></td>
    <td align="center"><img src="docs/evidence/ecr-store-admin-tags.png" alt="store-admin tags"></td>
  </tr>
  <tr><td align="center">product-service</td><td align="center">order-service</td><td align="center">store-front</td><td align="center">store-admin</td></tr>
  <tr>
    <td align="center"><img src="docs/evidence/ecr-makeline-service-tags.png" alt="makeline-service tags"></td>
    <td align="center"><img src="docs/evidence/ecr-ai-service-tags.png" alt="ai-service tags"></td>
    <td align="center"><img src="docs/evidence/ecr-virtual-customer-tags.png" alt="virtual-customer tags"></td>
    <td align="center"><img src="docs/evidence/ecr-virtual-worker-tags.png" alt="virtual-worker tags"></td>
  </tr>
  <tr><td align="center">makeline-service</td><td align="center">ai-service</td><td align="center">virtual-customer</td><td align="center">virtual-worker</td></tr>
</table>

### GitOps

Terraform installs Argo CD (`platform/argocd`) on the ops load balancer at `argocd.simsoliver.com`, so Argo CD is not one of the applications it syncs. The DNS alias is a Terraform Route 53 record, not ExternalDNS, so a destroy removes it and a recreate does not keep a leftover hostname.

The contract is `argocd/store.yaml` in the application repository:

| Application | Source | Destination |
|-------------|--------|-------------|
| ApplicationSet `store` | Chart `helm/` and `helm-values/<name>.yaml`, revision `HEAD` | One Application per service in namespace `store` |
| `store-policies` | `k8s/policies` | NetworkPolicy, ResourceQuota, RBAC, Pod Security Admission labels |
| `store-ingress` | `k8s/ingress` | Store load balancer Ingress |

Sync is automated, with prune and self-heal. Queue host, queue URI, and the DocumentDB URI are Terraform outputs, set in Helm values before the first sync. Usernames and passwords stay in Secrets Manager, and Secrets Store CSI mounts them into the pods.

<table>
  <tr><td colspan="2" align="center"><img src="docs/evidence/argocd-login.png" alt="Argo CD sign-in"></td></tr>
  <tr><td colspan="2" align="center">Argo CD sign-in</td></tr>
  <tr>
    <td align="center"><img src="docs/evidence/argocd-store-apps.png" alt="Argo CD store applications"></td>
    <td align="center"><img src="docs/evidence/argocd-store-simulators.png" alt="Argo CD simulators"></td>
  </tr>
  <tr><td align="center">Store services, ingress, and policies Healthy and Synced</td><td align="center">virtual-customer and virtual-worker on the same ApplicationSet</td></tr>
</table>

Ten applications, all Healthy and Synced to the application repository at `HEAD`.

---

## Infrastructure

Each Terraform folder is its own stack, with its own state in a versioned S3 bucket. Stacks are applied in dependency order:

**Platform:** `backend` → `vpc` → `acm` → `eks` → `karpenter` → `cert_manager` → `metrics` → `monitoring` → `tempo` → `logging` → `otel` → `argocd`

**Data and delivery identity:** `github_actions_ecr` → `secrets` → `products` → `documentdb` → `mq`

### Network

- VPC `10.0.0.0/16` across `us-east-1a`, `us-east-1b`, and `us-east-1c`, with public and private `/24` subnets.
- Nodes and data stores have no public addresses. Egress is one NAT gateway.
- An S3 gateway endpoint carries state, image layers, and provider downloads.
- Public ingress is the load balancers on ports 80 and 443.

### Compute and data

- EKS 1.34. API authentication mode `API_AND_CONFIG_MAP`.
- Managed group `store-dev-private-ng`: 3 × `t3.large` (minimum 1, maximum 6), Amazon Linux 2023, gp3 volumes.
- Karpenter NodePool: on-demand `t3` and `t3a` in the same three zones, consolidate when empty or underutilized, CPU limit 50.
- DynamoDB table `store-products` with point-in-time recovery. Amazon MQ RabbitMQ on AMQPS 5671. DocumentDB cluster `store-dev-orderdb`.

<table>
  <tr><td colspan="3" align="center"><img src="docs/evidence/compute-nodes-ready.png" alt="Compute nodes Ready"></td></tr>
  <tr><td colspan="3" align="center">Three <code>t3.large</code> nodes Ready</td></tr>
  <tr>
    <td align="center"><img src="docs/evidence/pods-platform-addons-a.png" alt="Add-ons on the first node"></td>
    <td align="center"><img src="docs/evidence/pods-platform-addons-b.png" alt="Add-ons on the second node"></td>
    <td align="center"><img src="docs/evidence/pods-platform-addons-c.png" alt="ExternalDNS, Pod Identity, and EBS CSI"></td>
  </tr>
  <tr><td align="center">Add-ons on the first node</td><td align="center">Add-ons on the second node</td><td align="center">ExternalDNS, Pod Identity, and EBS CSI</td></tr>
</table>

### S3 remote state

<table>
  <tr><td colspan="4" align="center"><img src="docs/evidence/s3-tfstate-prefixes.png" alt="Remote state prefixes"></td></tr>
  <tr><td colspan="4" align="center">Remote state prefixes in S3, one key prefix per stack</td></tr>
  <tr>
    <td align="center"><img src="docs/evidence/s3-tfstate-platform.png" alt="Platform state keys"></td>
    <td align="center"><img src="docs/evidence/s3-tfstate-data.png" alt="Data store state"></td>
    <td align="center"><img src="docs/evidence/s3-tfstate-github-actions-ecr.png" alt="ECR and OIDC state"></td>
    <td align="center"><img src="docs/evidence/s3-tfstate-secrets.png" alt="Secrets Manager state"></td>
  </tr>
  <tr><td align="center">Platform stack keys</td><td align="center">Data stores</td><td align="center">ECR and OIDC</td><td align="center">Secrets Manager state</td></tr>
</table>

### Resilience

| Control | Setting |
|---------|---------|
| Horizontal pod autoscaling | 3–6 replicas at 70% CPU on the six workloads behind a Kubernetes Service |
| Simulators | 3 fixed replicas each, no Service |
| Topology spread | Pods spread across three availability zones (`maxSkew: 1`, `DoNotSchedule`) |

---

## Security

These controls ran on the cluster during validation and are defined in the Terraform and Kubernetes manifests.

| Control | How it is applied |
|---------|-------------------|
| Secrets | AWS Secrets Manager. Secrets Store CSI syncs them into the namespace. |
| CI identity | GitHub OIDC to `store-dev-github-actions-ecr`. No long-lived key in GitHub. |
| Workload identity | EKS Pod Identity for DynamoDB and for reading secrets. Pods do not carry access keys. Instance metadata `169.254.169.254` is blocked. |
| Pod security | Namespace `store` enforces Pod Security Admission `restricted`. Workloads run as non-root, drop `ALL` capabilities, use `RuntimeDefault` seccomp, and a read-only root filesystem. |
| Network | Private subnets for nodes and data. Default-deny NetworkPolicy in `store`, with ingress allowed per service. Egress is DNS, Pod Identity, HTTPS, Amazon MQ, and DocumentDB where the workload needs them. Who may call whom is in `k8s/policies/network-policy.yaml`. ResourceQuota caps the namespace. |
| Edge | WAF (`AWSManagedRulesCommonRuleSet`) on the store load balancer. |
| Images | Private ECR, immutable tags, scan on push. Untagged images expire after one day. |
| Nodes | IMDSv2 required (`http_tokens = required`). Encrypted EBS. Karpenter hop limit 1. |
| Audit | EKS control-plane logs (api, audit, authenticator, controllerManager, scheduler), retained 7 days. |
| Out of Git | `.tfvars`, Terraform state, the OpenAI key, the Slack webhook, and personal access tokens are gitignored and were never committed. |

---

## Observability

Add-ons are Terraform `helm_release` resources. They are not part of the store ApplicationSet, so an application sync cannot remove Grafana or the log pipeline.

| Signal | Path |
|--------|------|
| Metrics | kube-prometheus-stack, Grafana at `grafana.simsoliver.com` |
| Logs | Fluent Bit to CloudWatch. One group per service, plus the EKS control plane and Amazon MQ. Retention is 7 days. |
| Traces | Grafana Beyla (eBPF) to the OpenTelemetry Collector to Tempo. No tracing SDK in the services. |
| Alerts | Alertmanager to Slack `#devops-alerts` |

Beyla runs in namespace `beyla` and records HTTP in namespace `store`. Storefront `POST /api/orders` traces from live checkout were in the 5–12 ms range. `ai-service` `POST /generate/description` ran about 26–30 seconds, which matches the OpenAI call behind Ask AI.

### Metrics

<table>
  <tr><td colspan="2" align="center"><img src="docs/evidence/grafana-login.png" alt="Grafana sign-in"></td></tr>
  <tr><td colspan="2" align="center">Grafana sign-in</td></tr>
  <tr>
    <td align="center"><img src="docs/evidence/grafana-store-cpu-memory.png" alt="CPU and memory"></td>
    <td align="center"><img src="docs/evidence/grafana-store-memory-network.png" alt="Memory and network"></td>
  </tr>
  <tr><td align="center">CPU and memory in namespace store while orders were flowing</td><td align="center">Memory and network</td></tr>
  <tr>
    <td align="center"><img src="docs/evidence/grafana-store-pod-network.png" alt="Pod network"></td>
    <td align="center"><img src="docs/evidence/grafana-store-io-drops.png" alt="Drops and disk IO"></td>
  </tr>
  <tr><td align="center">Pod network</td><td align="center">Drops and disk IO</td></tr>
</table>

### Logs

<table>
  <tr><td colspan="4" align="center"><img src="docs/evidence/cloudwatch-log-groups.png" alt="CloudWatch log groups"></td></tr>
  <tr><td colspan="4" align="center">CloudWatch log groups for each service, the control plane, and Amazon MQ</td></tr>
  <tr>
    <td align="center"><img src="docs/evidence/cloudwatch-virtual-customer-logs.png" alt="virtual-customer logs"></td>
    <td align="center"><img src="docs/evidence/cloudwatch-virtual-worker-logs.png" alt="virtual-worker logs"></td>
    <td align="center"><img src="docs/evidence/cloudwatch-ai-service-logs.png" alt="ai-service logs"></td>
    <td align="center"><img src="docs/evidence/cloudwatch-makeline-service-logs.png" alt="makeline-service logs"></td>
  </tr>
  <tr><td align="center">virtual-customer</td><td align="center">virtual-worker</td><td align="center">ai-service</td><td align="center">makeline-service</td></tr>
  <tr>
    <td align="center"><img src="docs/evidence/cloudwatch-order-service-logs.png" alt="order-service logs"></td>
    <td align="center"><img src="docs/evidence/cloudwatch-product-service-logs.png" alt="product-service logs"></td>
    <td align="center"><img src="docs/evidence/cloudwatch-store-front-logs.png" alt="store-front logs"></td>
    <td align="center"><img src="docs/evidence/cloudwatch-store-admin-logs.png" alt="store-admin logs"></td>
  </tr>
  <tr><td align="center">order-service</td><td align="center">product-service</td><td align="center">store-front</td><td align="center">store-admin</td></tr>
</table>

### Traces

| ![store-front traces](docs/evidence/tempo-store-front-orders.png) | ![store-admin traces](docs/evidence/tempo-store-admin-products.png) | ![product-service traces](docs/evidence/tempo-product-service-get.png) | ![order-service traces](docs/evidence/tempo-order-service-post.png) |
|:---:|:---:|:---:|:---:|
| store-front | store-admin | product-service | order-service |
| ![makeline-service traces](docs/evidence/tempo-makeline-order-fetch.png) | ![ai-service traces](docs/evidence/tempo-ai-service-description.png) | ![virtual-customer traces](docs/evidence/tempo-virtual-customer-post.png) | ![virtual-worker traces](docs/evidence/tempo-virtual-worker-fetch.png) |
| makeline-service | ai-service | virtual-customer | virtual-worker |

### Alerting

| ![Slack sign-in](docs/evidence/slack-signin.png) | ![Alertmanager Slack alerts](docs/evidence/slack-devops-alerts.png) |
|:---:|:---:|
| Slack workspace that receives the alerts | Alertmanager posting pod, CPU, HPA, and quota alerts to Slack |

---

## Operations

Scripts, run from WSL, apply and destroy stacks in dependency order.

| Script | Purpose |
|--------|---------|
| `platform/scripts-platform/create-platform.sh` | Apply the platform stacks, VPC through Argo CD |
| `platform/scripts-platform/check-platform.sh` | Check the cluster, nodes, and add-ons |
| `platform/scripts-platform/destroy-platform.sh` | Remove add-ons, then the cluster, then the state bucket |
| `scripts-data/create-data.sh` | Create ECR, Secrets Manager, DynamoDB, DocumentDB, and Amazon MQ |
| `scripts-data/destroy-data.sh` | Remove ECR, Secrets Manager, DynamoDB, DocumentDB, and Amazon MQ |
| store-app `scripts-store/create-store.sh` | Create the repository secret, namespace, CSI classes, and Argo CD applications |
| store-app `scripts-store/check-store.sh` | Check store Applications and Ingress |
| store-app `scripts-store/destroy-store.sh` | Remove the store Applications and Ingress |

Bring-up is platform, then data, then store. Teardown is the reverse. Namespace `store` has to be gone, and Karpenter nodes drained, before the cluster is destroyed.

---

## Design choices

**Two repositories.** A platform change (a new add-on, a network rule) should not ride along with an application release. Argo CD should watch a repository whose job is GitOps.

**A release edits Git, and a merge deploys.** SHA builds prove an image can be produced. Only a release moves the tag that Argo CD will roll out, and a person reviews and merges that pull request.

**Managed nodes plus Karpenter.** The managed group is predictable capacity. Karpenter covers bursts and consolidates when the extra nodes are idle.

**Two load balancers.** Customer traffic can take a WAF rule set. Grafana and Argo CD stay off that path.

**One NAT gateway.** Enough for a single environment, and the main reason a forgotten cluster gets expensive. The destroy scripts exist so the account can go back to zero.

**One environment.** Production-shaped controls (private networking, policy, identity, WAF, audit logs) ran on `store-dev`.

---

## Working with AI

| ![Cursor](docs/evidence/cursor-landscape.png) |
|:---:|
| Cursor |

Cursor was used as a constrained assistant while building the stacks. It never ran `terraform apply` on its own.

Three project skills, checked in with the platform repository, were the contract for almost every change:

| Skill | Contract |
|-------|----------|
| `terraform-stack-review` | One concern per file. Keep only the resources the stack needs. Outputs are the contract between stacks. |
| `yaml-deploy-review` | Check Helm values, Argo CD, Ingress, Karpenter, and GitHub Actions for names that would break sync, image pull, or TLS. |
| `prod-k8s-security` | Check a fixed list: WAF, NetworkPolicy, Pod Identity, IMDSv2, audit logs, ResourceQuota. Add what is missing in this repository. |

The loop was to point the assistant at one stack, require it to read the skill first, review the diff, then apply and check the result in AWS, Argo CD, or Grafana.

---

## Outcomes

What this project demonstrates:

1. **Release-gated GitOps delivery.** A published GitHub Release builds all eight images and opens a Helm-values pull request. A reviewed merge is the deploy, and GitHub Actions never touches the cluster.
2. **Production-shaped EKS.** Private networking, a managed node group with Karpenter for overflow, autoscaling, and pods spread across three availability zones.
3. **Security by default.** GitHub OIDC instead of access keys, EKS Pod Identity, Secrets Manager with Secrets Store CSI, Pod Security Admission `restricted`, default-deny NetworkPolicy, WAF, and CI that blocks the image on failed secret scanning or SAST.
4. **Full observability.** Metrics, logs, and traces for all eight services, with Alertmanager posting to Slack.
5. **Repeatable infrastructure and cost control.** One Terraform stack per concern with remote state, ordered create, check, and destroy scripts, and the account taken back to zero after validation.
6. **Disciplined AI-assisted work.** Cursor working under project skills, with every change reviewed before apply.

---

*Oliver Sims · Store on Amazon EKS*
