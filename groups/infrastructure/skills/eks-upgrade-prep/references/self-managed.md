# Self-managed platforms: k3s, RKE2, Talos, kubeadm, minikube, kind, MicroK8s

Use this file whenever the cluster's `platform` isn't `eks`. Everything Kubernetes-generic in `references/checks.md` (pod health, PDBs, `kubent`/`pluto`, the severity rubric) still applies unchanged — this file only covers what replaces the EKS-only parts: `aws eks` calls, EKS Upgrade Insights, EKS-managed addons, and `eksup`.

All commands here are read-only. Several need shell access to a node (SSH, `talosctl`, `minikube ssh`) — ask before connecting to a node, and if you can't, record "not verified: no node access" in the report rather than skipping silently. Don't install or upgrade any binary (kubeadm, talosctl, k3s) as part of prep; if a check needs a newer binary, note it as an execution prerequisite.

## Detecting the platform

Use this only to *suggest* an answer in Step 0 — always confirm with the user.

```bash
kubectl version -o json | jq -r .serverVersion.gitVersion   # v1.31.4+k3s1 → k3s, +rke2r1 → rke2, -eks- → eks
kubectl get nodes -o wide                                    # OS-IMAGE "Talos (v1.x.y)" → talos
kubectl get nodes -o jsonpath='{.items[*].spec.providerID}'  # kind://... → kind
kubectl get nodes --show-labels | grep -o 'microk8s.io/cluster=true'  # → microk8s
kubectl -n kube-system get cm kubeadm-config                 # exists → kubeadm-built
kubectl config current-context                               # "minikube" / a profile name → minikube
```

## Universal replacements for EKS-only checks

| EKS check | Self-managed equivalent |
|---|---|
| `aws eks describe-cluster` | `kubectl version` + the distro version command below; node `kubeletVersion` from `kubectl get nodes -o wide` |
| `eksup analyze` | `kubent` or `pluto detect-all-in-cluster --target-versions k8s=v<target>` |
| EKS Upgrade Insights | Distro health/dry-run tooling below, plus `kubectl get --raw /metrics \| grep apiserver_requested_deprecated_apis` (shows deprecated APIs actually being *called*, which static scans miss) |
| `aws eks describe-addon-versions` | The distro's release notes for the target release (they list bundled component versions) |
| Managed node groups / Karpenter / Fargate | Control-plane + worker node counts, datastore type, single- vs multi-node |

**Version skew (applies everywhere):** control plane is upgraded before kubelets; a kubelet may never be newer than the API server; step one minor at a time. A multi-minor jump on any of these platforms is a staged series of upgrades, not one.

**Single-node clusters:** there's nowhere to drain to. Any node-level step is full downtime for everything on that node. Say so in the PDB/drain section rather than reporting PDB findings as if a drain could succeed.

**Backups:** note whether an etcd/datastore snapshot mechanism exists and works (commands per distro below). Unlike EKS, on most self-managed platforms a pre-upgrade datastore snapshot is a real (if last-resort) control-plane rollback path, so its absence is at least a High finding for anything you'd care to lose.

## k3s

```bash
k3s --version                                     # on a server node
kubectl get nodes -o wide                         # +k3s1 suffix, roles incl. etcd
kubectl get helmcharts,helmchartconfigs -A        # bundled Traefik etc. and user overrides
kubectl get plans -n system-upgrade 2>/dev/null   # system-upgrade-controller in use?
sudo cat /etc/rancher/k3s/config.yaml             # disabled components, datastore flags
sudo k3s etcd-snapshot ls                         # embedded etcd only
sudo k3s check-config                             # kernel/host prerequisites
```

- **Datastore:** nodes with the `etcd` role → embedded etcd. Otherwise usually SQLite (`/var/lib/rancher/k3s/server/db/state.db`) or an external DB via `--datastore-endpoint`. Record which — it decides the backup method.
- **Bundled components:** Traefik, CoreDNS, local-path-provisioner, metrics-server, ServiceLB (klipper-lb), flannel, containerd. Check which are disabled (`disable:` in config) and research only what's actually running. The k3s GitHub release for the target version lists each bundled version.
- **Gotchas:** k3s has shipped major bundled-component bumps between minors (e.g. Traefik v2 → v3) — any `HelmChartConfig` overrides or Traefik CRDs/middlewares in use need checking against the new major. Servers upgrade before agents. Upgrade method (install script vs system-upgrade-controller `Plan`) should be recorded in config; a `Plan` in a Git repo means execution goes through a PR.

## RKE2

Same shape as k3s: `rke2 --version`, `/etc/rancher/rke2/config.yaml`, `kubectl get helmcharts -A`, `sudo rke2 etcd-snapshot ls`, system-upgrade-controller `Plan`s. RKE2 always uses embedded etcd. Bundled components differ (Canal by default, an `rke2-ingress-*` controller, CoreDNS, metrics-server, snapshot-controller) — check the target RKE2 release notes for bundled version and default changes.

## Talos Linux

```bash
talosctl version --nodes <cp-ip>                                  # Talos OS version
talosctl health --nodes <cp-ip>
talosctl etcd status --nodes <cp-ip>
talosctl get members --nodes <cp-ip>
talosctl upgrade-k8s --nodes <cp-ip> --to <target> --dry-run      # read-only: prints every component change and flags removed APIs
```

- **OS ↔ Kubernetes support matrix:** each Talos release supports a specific range of Kubernetes versions (see the Support Matrix in the Talos docs for the *installed* Talos version). If the target isn't supported, a Talos OS upgrade (`talosctl upgrade`) must happen first — that's a separate, node-rebooting step; rate it as a Critical prerequisite with that remediation.
- `upgrade-k8s --dry-run` is the closest thing to EKS Upgrade Insights on this platform — run it and include its output summary.
- **Machine config source:** generated by hand, `talhelper`, Terraform, or Omni? If Omni manages the cluster, upgrades go through Omni, not `talosctl` — flag that for execution. If machine configs live in a repo, record the path.

## kubeadm

```bash
kubectl -n kube-system get cm kubeadm-config -o yaml   # stacked vs external etcd, cluster config
sudo kubeadm version
sudo kubeadm upgrade plan                              # read-only; only shows targets the installed kubeadm knows about
sudo kubeadm certs check-expiration
```

- `kubeadm upgrade plan` can only plan for versions up to the installed kubeadm's own minor. Seeing the target requires upgrading the kubeadm package first — that's an execution step, so note it rather than doing it.
- **Package repos:** the community `pkgs.k8s.io` repositories are per-minor — moving to a new minor means changing the apt/yum repo definition on every node. Check how the repo is configured (`/etc/apt/sources.list.d/kubernetes.list` or `/etc/yum.repos.d/kubernetes.repo`) and flag it.
- CNI (Calico, Cilium, Flannel, etc.) is user-installed — research its compatibility like any other controller.

## minikube

```bash
minikube version
minikube profile list
minikube status -p <profile>
minikube addons list -p <profile>
minikube config defaults kubernetes-version             # versions this minikube binary supports
```

In-place upgrade (`minikube start --kubernetes-version`) is supported for a newer version; downgrades are not. If the installed minikube doesn't support the target, a minikube binary upgrade is a prerequisite. These clusters are usually disposable — ask whether "delete and recreate on the target version" is acceptable, and note any data in PVs/host mounts that would be lost.

## kind

```bash
kind version
kind get clusters
docker ps --filter label=io.x-k8s.kind.cluster=<cluster> --format '{{.Image}}'   # current kindest/node image
```

kind has **no in-place upgrade** — "upgrading" means creating a new cluster from a `kindest/node:v<target>` image (check the kind release notes for the images built for the installed kind version) and redeploying workloads. Prep's job is to confirm a compatible node image exists, capture how the cluster was created (config file path, `extraMounts`, port mappings) and how workloads get redeployed, and flag any state that would be lost.

## MicroK8s

```bash
snap list microk8s                       # tracking channel, e.g. 1.31/stable
snap info microk8s | grep -A30 channels  # confirm a <target>/stable channel exists
microk8s status
microk8s kubectl get nodes -o wide
sudo microk8s inspect                    # host/service health; writes a local report tarball only
```

Upgrades are `snap refresh --channel=<target>/stable`, one node at a time, one minor at a time. Addons enabled via `microk8s enable` can change between channels — check the target release notes. Datastore is dqlite (`/var/snap/microk8s/current/var/kubernetes/backend`).

## Other / unknown distros

Run only the Kubernetes-generic checks, ask the user how upgrades are normally performed on this cluster, and say in the report which platform-specific checks could not be performed.
