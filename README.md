# Cluster Playground

A template repository for quickly spinning up local Kubernetes environments with minimal dependencies. This repo follows a **rendered manifest pattern** favoring a fully declarative approach driven by [Kustomize](https://kustomize.io/) and [Helmfile](https://helmfile.readthedocs.io/).

The local cluster is configured via [k3d](https://k3d.io/) and everything is orchestrated with a [Taskfile](https://taskfile.dev/), resulting in a simple `task up` / `task down` experience.

## Features

- **Minimal Dependencies** – Only requires Task, k3d, and Docker
- **Declarative GitOps-Style Workflow** – All manifests are rendered to the repo; no runtime Helm installs
- **Intelligent CRD Handling** – CRDs are applied first and the automation waits for them to be established before deploying dependent resources
- **Secret Management** – Secrets are managed locally via `.env` files and Kustomize `secretGenerator`
- **Extensible Structure** – Easily add new applications under `manifests/`

## Getting Started

### Dependencies

- [Task](https://taskfile.dev/) – Task runner
- [k3d](https://k3d.io/) – Tool to run k3s in Docker
- [Docker](https://www.docker.com/) – Container runtime

### Quick Start

1. **Generate environment files** (if your application requires secrets):

   ```bash
   task generate-envs
   ```

   Edit the generated `.env` files with your actual secrets.

2. **Stand up the cluster and deploy applications:**

   ```bash
   task up
   ```

3. **Tear everything down:**

   ```bash
   task down
   ```

## Project Structure

```text
manifests/
├── kustomization.yaml          # Root kustomization pointing to app folders
├── namespaces/                 # Centralized namespace definitions
│   ├── kustomization.yaml
│   └── <app-name>.yaml         # Namespace manifest per application
├── crds/
│   └── rendered/               # All rendered CRD manifests (auto-generated)
└── <app-name>/                 # One folder per application
    ├── kustomization.yaml      # App-level kustomization
    ├── helmfile.yaml           # Helmfile for the application chart
    ├── crd-helmfile.yaml       # Helmfile for CRDs (if applicable)
    ├── .env.example            # Template for secrets (optional)
    ├── .env                    # Actual secrets (git-ignored, optional)
    └── rendered/
        └── rendered-all.yaml   # Rendered manifests (auto-generated)
```

## Adding a New Application

Follow these conventions to add a Helm-based application:

### 1. Create the Application Folder

```bash
mkdir -p manifests/<app-name>/rendered
```

### 2. Add a Namespace

Create a namespace manifest in `manifests/namespaces/<app-name>.yaml`:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: <app-name>
```

Then add it to `manifests/namespaces/kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
- cert-manager.yaml
- <app-name>.yaml  # Add your new namespace here
```

### 3. Add a `helmfile.yaml`

Define your application's Helm release:

```yaml
repositories:
- name: <repo-name>
  url: <registry-url>  # e.g., quay.io/jetstack/charts for OCI
  oci: true            # set to true for OCI registries

kubeVersion: v1.34

releases:
- name: <app-name>
  chart: <repo-name>/<chart-name>
  version: <version>
  namespace: <namespace>
  createNamespace: true
  set:
  - name: some.value
    value: example
  # Or use a values file:
  # values:
  # - <app-name>-values.yaml
```

> **Note:** The `kubeVersion` field is required because Helmfile templates charts outside the cluster context. Set this to match your k3d cluster version.

### 4. Add a `crd-helmfile.yaml` (if the chart includes CRDs)

Some Helm charts ship CRDs as a separate chart (best practice). Others include CRDs in the main chart and allow you to extract them via configuration. The `crd-helmfile.yaml` ensures CRDs are applied and established before the main application.

If the chart publishes a separate CRD chart:

```yaml
repositories:
- name: <repo-name>
  url: <registry-url>
  oci: true

kubeVersion: v1.34

releases:
- name: <app-name>-crds
  chart: <repo-name>/<app-name>-crds
  version: <version>
  namespace: <namespace>
  createNamespace: true
```

If you need to extract CRDs from the main chart (like cert-manager), render just the CRDs by disabling all other components:

```yaml
repositories:
- name: <repo-name>
  url: <registry-url>
  oci: true

kubeVersion: v1.34

releases:
- name: <app-name>-crds
  chart: <repo-name>/<chart-name>  # Same chart as helmfile.yaml
  version: <version>
  namespace: <namespace>
  createNamespace: true
  set:
  - name: crds.enabled
    value: true
  # Disable application components - these values are chart-specific
  - name: replicaCount
    value: 0
```

### 5. Create a `kustomization.yaml`

At minimum, reference the rendered output:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
- rendered/rendered-all.yaml
```

You can also include additional resources and use `secretGenerator` for secrets:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
- rendered/rendered-all.yaml

secretGenerator:
- name: <app-name>-secrets
  envs:
  - .env
  namespace: <namespace>
  options:
    disableNameSuffixHash: true
```

### 6. Update the Root Kustomization

Add your application to `manifests/kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
- ./cert-manager
- ./<app-name>  # Add your new app here
```

### 7. (Optional) Add Secret Templates

Create a `.env.example` file with placeholder values:

```dotenv
API_KEY=your-api-key-here
```

Run `task generate-envs` to generate the actual `.env` file, then populate it with real values.

## How It Works

When you run `task up`:

1. **Cluster Creation** – A k3d cluster is created using `k3d-config.yaml`
2. **Manifest Rendering** – All `crd-helmfile.yaml` and `helmfile.yaml` files are rendered to their respective `rendered/` folders
3. **Namespace Application** – Namespaces are applied first to ensure they exist for CRD-related resources
4. **CRD Application** – CRDs from `manifests/crds/rendered/` are applied and the automation waits for them to be established
5. **Application Deployment** – All applications are deployed via `kubectl apply -k manifests/`

## Example Application

The `manifests/cert-manager/` folder serves as a reference implementation demonstrating:

- Using the same Helm chart for both CRDs (`crd-helmfile.yaml`) and the application (`helmfile.yaml`)
- Extracting CRDs by disabling application components via Helm values
- Minimal kustomization setup referencing only the rendered output
- OCI registry configuration for Helm charts

## Clean Up

```bash
task down
```

This deletes the k3d cluster, cleans up kubeconfig entries, and removes all rendered manifests.
