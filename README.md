# GitOps Fleet

![GitOps Fleet — Rancher repository connections](docs/assets/gitops-fleet-hero.jpg)


This repository contains Rancher Fleet GitRepo configurations for managing deployments across Kubernetes clusters.

## Files

- `fleet-gitrepo-gitops-mcp-prd-apps.yaml` - Rancher Fleet GitRepo for MCP applications on prd-apps cluster
- `fleet-gitrepo-gitops-tools-nprd-apps.yaml` - Rancher Fleet GitRepo for tools (Harbor, runners, Grafana/Loki) on nprd-apps cluster

## Setup Instructions

### Prerequisites

1. Rancher Fleet must be installed and running in your cluster
2. You must have cluster admin permissions on the target clusters
3. Clusters must be registered in Rancher with the correct display names:
   - `prd-apps` for MCP applications
   - `nprd-apps` for tools

### Applying the GitOps Connections

Apply the GitRepo manifests to your cluster:

```bash
# Apply MCP GitRepo for prd-apps cluster
kubectl apply -f rancher/fleet-gitrepo-gitops-mcp-prd-apps.yaml

# Apply tools GitRepo for nprd-apps cluster
kubectl apply -f rancher/fleet-gitrepo-gitops-tools-nprd-apps.yaml
```

Or if using Rancher MCP tools, you can create them programmatically.

### Verification

After applying, verify the GitRepo status:

```bash
# Check MCP GitRepo
kubectl get gitrepo -n fleet-default gitops-mcp-prd-apps
kubectl describe gitrepo -n fleet-default gitops-mcp-prd-apps

# Check tools GitRepo
kubectl get gitrepo -n fleet-default gitops-tools-nprd-apps
kubectl describe gitrepo -n fleet-default gitops-tools-nprd-apps
```

Check the Fleet bundles:

```bash
kubectl get bundles -n fleet-default
```

### Configuration Details

#### MCP GitRepo (prd-apps)

- **Repository**: https://github.com/DataKnifeAI/gitops-mcp.git
- **Branch**: main
- **Target Cluster**: prd-apps
- **Path**: `.` (root of repository)
- **Cluster Selector**: `management.cattle.io/cluster-display-name: prd-apps`

The GitRepo will:
- Monitor the entire repository root
- Deploy MCP server resources to the prd-apps cluster
- Automatically sync changes when commits are pushed to the main branch

#### Tools GitRepo (nprd-apps)

- **Repository**: https://github.com/DataKnifeAI/gitops-tools.git
- **Branch**: main
- **Target Cluster**: nprd-apps
- **Paths**: 
  - `github-runner/overlays/nprd-apps`
  - `gitlab-runner/overlays/nprd-apps`
  - `harbor/overlays/nprd-apps`
  - `grafana/overlays/nprd-apps`
- **Cluster Selector**: `management.cattle.io/cluster-display-name: nprd-apps`

The GitRepo will:
- Monitor overlay directories for each tool (not base directories)
- Deploy github-runner, gitlab-runner, harbor, and grafana (Loki stack) to the nprd-apps cluster
- Automatically sync changes when commits are pushed to the main branch

> **Note:** GitRepos use `keepResources: true`. Manifest removals (e.g. Harbor CA DaemonSet cleanup in [gitops-mcp](https://github.com/DataKnifeAI/gitops-mcp)) may leave orphan objects — delete those manually if needed.

### Private Repository

If your repository is private, you'll need to:

1. Create a Kubernetes secret with GitHub credentials:
```bash
kubectl create secret generic github-credentials \
  --from-literal=username=<github-username> \
  --from-literal=password=<github-token> \
  -n fleet-default
```

2. The `clientSecretName` field is already configured in both GitRepo manifests:
```yaml
clientSecretName: github-credentials
```

### Troubleshooting

- Check Fleet agent logs: `kubectl logs -n cattle-fleet-system -l app=fleet-agent`
- Check GitRepo status for both repos:
  - `kubectl describe gitrepo -n fleet-default gitops-mcp-prd-apps`
  - `kubectl describe gitrepo -n fleet-default gitops-tools-nprd-apps`
- Verify cluster registration: Ensure clusters are properly registered in Rancher with correct display names
- Check bundle status: `kubectl get bundles -n fleet-default -o wide`
- View bundle details: `kubectl describe bundle <bundle-name> -n fleet-default`

#### Common Issues

- **No clusters available**: Verify cluster display names match exactly (`prd-apps` or `nprd-apps`)
- **ImagePullBackOff**: Check that container images exist and image pull secrets are configured
- **Bundle in WaitApplied state**: Fleet is processing resources; check bundle logs for specific errors
