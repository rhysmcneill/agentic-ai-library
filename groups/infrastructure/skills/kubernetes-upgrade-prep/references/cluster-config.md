# Cluster config schema

One file per cluster. This is the only state the prep skill persists between runs — everything else is re-derived fresh each time so it can never go stale in a way that matters.

**Where it lives depends on `platform`.** The top-level directory is always `.<platform>-upgrade` (`.k8s-upgrade` for `other`), so the platform isn't repeated below it:

- `eks` — `.eks-upgrade/<aws-account-alias>/<region>/<cluster-name>/config.yaml` in the repo that holds the cluster's IaC.
- Anything else (`k3s`, `rke2`, `talos`, `kubeadm`, `minikube`, `kind`, `microk8s`, `other`) — `~/.<platform>-upgrade/<cluster-name>/config.yaml` by default, because there's often no dedicated repo for these. If the user manages the cluster from a repo and wants the files there, use `.<platform>-upgrade/<cluster-name>/config.yaml` in that repo instead.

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

# Optional: a lower environment that typically validates a version before this cluster does.
# If set, the prep skill will check its upgrade history as a cross-check (step 9).
reference_environment:
  cluster_name: payments-staging
  config_path: .eks-upgrade/example-corp-prod/eu-west-1/payments-staging/config.yaml

# Written after the report is produced (see "Write the report" below) — this is how
# kubernetes-upgrade-execute finds it later, including when the path isn't the default one.
report_path: .eks-upgrade/example-corp-prod/eu-west-1/payments-prod/1.34-to-1.35/upgrade-prep.md
```

## Self-managed (k3s, RKE2, Talos, kubeadm, minikube, kind, MicroK8s)

```yaml
platform: k3s                 # k3s | rke2 | talos | kubeadm | minikube | kind | microk8s | other
cluster_name: homelab
kube_context: homelab         # kubectl context to use for every command
talos_context: null           # talos only: talosctl context name
minikube_profile: null        # minikube only (defaults to cluster_name if null)

# How versions are managed. "none" is a normal, fully supported answer.
management:
  method: none                # none | iac | gitops
  repo_path: null             # absolute path to the repo, if any
  version_path: null          # file holding the Kubernetes/distro version, if any
  version_key: null           # e.g. k3s_version, kubernetesVersion, spec.version
  upgrade_mechanism: install-script
  # k3s/rke2: install-script | system-upgrade-controller
  # talos: talosctl | omni
  # kubeadm: kubeadm
  # minikube: minikube-start
  # kind: recreate
  # microk8s: snap

nodes:
  control_plane: ["10.0.0.10"]          # names or IPs
  workers: ["10.0.0.11", "10.0.0.12"]
  single_node: false
  datastore: embedded-etcd              # embedded-etcd | external-etcd | sqlite | external-db | dqlite
  node_access: ssh                      # ssh | talosctl | minikube-ssh | docker | none

reference_environment: null

report_path: ~/.k3s-upgrade/homelab/1.31-to-1.32/upgrade-prep.md
```

## Notes

- `iac.tool` / `management.*` determine where version fields live — see "Locating version fields" in `references/checks.md`.
- `report_path` won't exist yet the first time you write this file for a cluster (you haven't produced the report yet at that point) — add it once the report's actually written, not before. Store it as an absolute path or a `~/`-prefixed one for home-directory files.
- `addon_keys` only needs entries for addons actually managed in this repo's IaC. Don't invent keys for addons that aren't present — note their absence in the report instead.
- Only include the self-managed fields that apply to the platform (e.g. `talos_context` only for Talos). Leave unknowns as `null` rather than guessing.
- If the user can't immediately tell you all of this, it's fine to go find it yourself — grep the IaC repo for the version string and confirm with `aws eks describe-cluster` on EKS, or run the detection in `references/self-managed.md` elsewhere — then show the user what you found before writing the config, since the point of the file is accuracy, not just having one.
- If the file already exists, read it before editing it, and keep it in sync if paths move.
