# Cluster config schema

This is the exact same file and schema `kubernetes-upgrade-prep` uses. It's duplicated here (rather than referenced across skill directories) so this skill works correctly even if installed on its own, without `kubernetes-upgrade-prep` present.

**Where it lives depends on `platform`.** The top-level directory is always `.<platform>-upgrade` (`.k8s-upgrade` for `other`), so the platform isn't repeated below it:

- `eks` — `.eks-upgrade/<aws-account-alias>/<region>/<cluster-name>/config.yaml` in the repo that holds the cluster's IaC.
- Anything else (`k3s`, `rke2`, `talos`, `kubeadm`, `minikube`, `kind`, `microk8s`, `other`) — `~/.<platform>-upgrade/<cluster-name>/config.yaml` by default, or `.<platform>-upgrade/<cluster-name>/config.yaml` in the cluster's repo if the user keeps it there.

A config with no `platform` field was written before this field existed — treat it as `eks`.

## EKS

```yaml
platform: eks
cluster_name: payments-prod
aws_account_id: "123456789012"
aws_account_alias: example-corp-prod
region: eu-west-1

iac:
  tool: terramate   # terraform | opentofu | terramate | terragrunt | cdk | other
  cluster_version_path: stacks/accounts/example-corp-prod/eu-west-1/platform/eks/stack.tm.hcl
  cluster_version_key: eks_cluster_version
  addons_path: stacks/accounts/example-corp-prod/eu-west-1/platform/eks/stack.tm.hcl
  addon_keys:
    vpc_cni: eks_addon_vpc_cni_version
    kube_proxy: eks_addon_kube_proxy_version
    coredns: eks_addon_coredns_version
    ebs_csi: eks_addon_ebs_csi_version

compute:
  model: mixed        # managed_node_group | karpenter | fargate | mixed
  details: "Karpenter for general workloads, one managed node group for system pods"

reference_environment:
  cluster_name: payments-staging
  config_path: .eks-upgrade/example-corp-prod/eu-west-1/payments-staging/config.yaml

# Written by kubernetes-upgrade-prep after producing the report. Absent entirely on configs written
# before this field existed — that's a "fall back to the default path" case, not a missing report.
report_path: .eks-upgrade/example-corp-prod/eu-west-1/payments-prod/1.34-to-1.35/upgrade-prep.md

# Added and maintained by kubernetes-upgrade-execute itself — kubernetes-upgrade-prep never writes this block,
# so expect it to be missing the first time this skill runs for a given cluster.
backup:
  aws_backup_vault: null       # vault name, or null if not yet confirmed with the user
  aws_backup_role_arn: null    # a specific role ARN, or null to use AWS Backup's default service role
  retention_days: null         # null until confirmed with the user — 35 is a suggested starting point, not a default to apply silently
```

## Self-managed (k3s, RKE2, Talos, kubeadm, minikube, kind, MicroK8s)

```yaml
platform: k3s                 # k3s | rke2 | talos | kubeadm | minikube | kind | microk8s | other
cluster_name: homelab
kube_context: homelab
talos_context: null           # talos only
minikube_profile: null        # minikube only

management:
  method: none                # none | iac | gitops — decides PR path vs command path in Step 3
  repo_path: null
  version_path: null
  version_key: null
  upgrade_mechanism: install-script   # install-script | system-upgrade-controller | talosctl | omni | kubeadm | minikube-start | recreate | snap

nodes:
  control_plane: ["10.0.0.10"]
  workers: ["10.0.0.11", "10.0.0.12"]
  single_node: false
  datastore: embedded-etcd    # embedded-etcd | external-etcd | sqlite | external-db | dqlite
  node_access: ssh            # ssh | talosctl | minikube-ssh | docker | none

reference_environment: null

report_path: ~/.k3s-upgrade/homelab/1.31-to-1.32/upgrade-prep.md

# Added and maintained by kubernetes-upgrade-execute.
backup:
  snapshot_dir: null          # where the last pre-upgrade snapshot was copied, e.g. ~/.k3s-upgrade/homelab/1.31-to-1.32/
  velero: null                # true/false once checked
```

## What this skill additionally relies on

- **EKS:** `iac.cluster_version_path` / `cluster_version_key` and `iac.addons_path` / `addon_keys` — exactly where to make the version bump edits in Steps 3 and 6. If these are missing or you're not confident they're still accurate, stop and confirm with the user rather than guessing at a file path for an edit that opens a real PR.
- **Self-managed:** `management.method` picks the PR path or command path in Step 3; `management.upgrade_mechanism`, `nodes.*` and `kube_context`/`talos_context` pick the commands, node order and targets in `references/self-managed.md`. If any of these look stale (e.g. a node list that doesn't match `kubectl get nodes`), confirm with the user and update the file before running anything.
- `compute.model` (EKS) — which branch of `references/node-upgrade.md` applies in Step 5.
- `report_path` — where to find the prep report in Step 0. If it's absent, fall back to the default path rather than treating the report as missing. Expand a leading `~/` to the home directory.
- `backup.*` — EKS: the AWS Backup parameters used in Step 2 (see `references/backup.md`); `null` on first run, confirm each with the user, then write the confirmed values back. Self-managed: record where the snapshot went. If the user changes their mind on a later run, update the file — don't silently keep stale values.

If the file is missing entirely, that means `kubernetes-upgrade-prep` hasn't been run for this cluster yet — don't reconstruct it from scratch here. Tell the user to run prep first; it's the one that's supposed to interview them and write this file.
