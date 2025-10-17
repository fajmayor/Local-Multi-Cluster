# Create Local Multi-Cluster Environment

Provision and manage local Minikube clusters using Terraform and Terragrunt.

## Overview
- Terraform code lives in `terraform/` and uses the Minikube provider `scott-the-programmer/minikube` and the Kubernetes provider.
- Terragrunt wrappers live in `terragrunt/` with environment-specific folders (e.g., `dev/cluster-a`, `dev/cluster-b`) that source the Terraform in `../terraform`.
- Minikube addons enabled by default: `default-storageclass`, `storage-provisioner`, `dashboard`, `ingress`.

## Repository structure
- `terraform/` — core Terraform for creating a Minikube cluster
  - `backend.tf` — local backend (per-directory state)
  - `providers.tf` — Minikube and Kubernetes providers (pinned versions)
  - `main.tf` — cluster resource and addons
  - `variables.tf` — tunables: `cluster_name`, `driver`, `nodes`, `cpus`, `memory`
  - `outputs.tf` — connection details for the created cluster
- `terragrunt/` — Terragrunt configuration
  - `root.hcl` — loads shared env variables
  - `_envcommon/minikube.hcl` — sets source to `../terraform` and generates local state files per cluster
  - `dev/environment.hcl` — dev environment defaults (e.g., `driver = "docker"`)
  - `dev/cluster-a`, `dev/cluster-b` — per-cluster folders; keep their own state and inputs

## Prerequisites
- Linux/macOS, bash
- Docker (for the default `driver = docker`) or your chosen driver installed
- Minikube
- kubectl
- Terraform >= 1.0
- Terragrunt (latest)

Verify tools:
```bash
minikube version
kubectl version --client
terraform version
terragrunt --version
```

Start Minikube driver dependencies if needed (e.g., Docker running) before applying.

## Quick start (Terragrunt)
Terragrunt manages per-cluster state and inputs.

Create cluster A in dev:
```bash
cd terragrunt/dev/cluster-a
terragrunt init
terragrunt plan
terragrunt apply
```

Create cluster B in dev:
```bash
cd terragrunt/dev/cluster-b
terragrunt init
terragrunt plan
terragrunt apply
```

Check the cluster:
```bash
kubectl get nodes -o wide
minikube status
```

Open the dashboard:
```bash
minikube dashboard
```

Destroy a cluster:
```bash
terragrunt destroy
```

## Using plain Terraform
If you prefer running Terraform directly:
```bash
cd terraform
terraform init
terraform plan -var "cluster_name=dev-cluster" -var "driver=docker" -var "nodes=1" -var "cpus=2" -var "memory=2048"
terraform apply -auto-approve \
  -var "cluster_name=dev-cluster" \
  -var "driver=docker" \
  -var "nodes=1" \
  -var "cpus=2" \
  -var "memory=2048"
```
You can also create a `terraform.tfvars` file with your values.

Destroy:
```bash
terraform destroy
```

## State management
- Terraform (`terraform/backend.tf`) uses a local backend (`terraform.tfstate` in the working dir).
- Terragrunt generates a local backend per cluster in its folder (see `terragrunt/_envcommon/minikube.hcl`). This keeps state for `dev/cluster-a` separate from `dev/cluster-b`.

## Configuration
Key variables in `terraform/variables.tf`:
- `cluster_name` (string) — required
- `driver` (string) — default `docker` (allowed: `docker`, `virtualbox`, `vmware`, `hyperkit`)
- `nodes` (number) — default `1`
- `cpus` (number) — default `2`
- `memory` (number, MB) — default `2048`

Per-cluster overrides:
- Terragrunt supports `terraform.tfvars` in `terragrunt/dev/cluster-*/` to override any of the above.
- Environment-wide defaults live in `terragrunt/dev/environment.hcl`.

## Outputs
Terraform will export connection details (sensitive where appropriate):
- `host`
- `client_certificate` (sensitive)
- `client_key` (sensitive)
- `cluster_ca_certificate` (sensitive)
- `id`

The Kubernetes provider in `providers.tf` is wired to the created Minikube cluster using these outputs, so subsequent Kubernetes resources (if added) will use the same cluster.

## Tips and troubleshooting
- Ensure the chosen `driver` is installed and running (e.g., Docker Desktop or dockerd for `docker`).
- Increase `cpus`/`memory` if the cluster fails to schedule pods.
- If you encounter stale caches, clean local caches:
  - `.terraform/` and `.terragrunt-cache/` (already ignored in `.gitignore`).
- After creation, `kubectl` usually points to the `minikube` context. If not:
```bash
kubectl config use-context minikube
```

## Clean up everything
From each cluster directory:
```bash
terragrunt destroy
```
Or from `terraform/` if you used plain Terraform:
```bash
terraform destroy
```
