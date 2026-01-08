# GitOps Fleet

This repository contains Rancher Fleet GitRepo configurations for managing deployments across Kubernetes clusters.

## Files

- `fleet-gitrepo-gitops-tools-nprd-apps.yaml` - Rancher Fleet GitRepo resource that connects this GitHub repository to the nprd-apps cluster

## Setup Instructions

### Prerequisites

1. Rancher Fleet must be installed and running in your cluster
2. You must have cluster admin permissions on the nprd-apps cluster
3. The cluster must be registered in Rancher with the name `nprd-apps`

### Applying the GitOps Connection

Apply the GitRepo manifest to your cluster:

```bash
kubectl apply -f rancher/fleet-gitrepo-gitops-tools-nprd-apps.yaml
```

Or if using Rancher MCP tools, you can create it programmatically.

### Verification

After applying, verify the GitRepo status:

```bash
kubectl get gitrepo -n fleet-default gitops-tools-nprd-apps
kubectl describe gitrepo -n fleet-default gitops-tools-nprd-apps
```

Check the Fleet bundles:

```bash
kubectl get bundles -n fleet-default
```

### Configuration Details

- **Repository**: https://github.com/DataKnifeAI/gitops-fleet.git
- **Branch**: main
- **Target Cluster**: nprd-apps
- **Target Namespace**: managed-tools
- **Path**: harbor/overlays/nprd-apps

The GitRepo will:
- Monitor the `harbor/overlays/nprd-apps` path in the repository
- Deploy resources to the `managed-tools` namespace on the `nprd-apps` cluster
- Automatically sync changes when commits are pushed to the main branch

### Private Repository

If your repository is private, you'll need to:

1. Create a Kubernetes secret with GitHub credentials:
```bash
kubectl create secret generic github-credentials \
  --from-literal=username=<github-username> \
  --from-literal=password=<github-token> \
  -n fleet-default
```

2. Uncomment and update the `clientSecretName` field in the GitRepo manifest:
```yaml
clientSecretName: github-credentials
```

### Troubleshooting

- Check Fleet agent logs: `kubectl logs -n cattle-fleet-system -l app=fleet-agent`
- Check GitRepo status: `kubectl describe gitrepo -n fleet-default gitops-tools-nprd-apps`
- Verify cluster registration: Ensure the cluster is properly registered in Rancher
