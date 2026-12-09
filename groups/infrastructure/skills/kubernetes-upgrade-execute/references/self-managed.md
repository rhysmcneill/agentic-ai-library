# Self-managed platforms: backup, control-plane and node upgrade mechanics

Use this file for any cluster whose `platform` isn't `eks`. It replaces `references/node-upgrade.md` (EKS compute types) and the AWS parts of `references/backup.md`; the approval rules in `SKILL.md` and the gates in `references/checkpoints.md` apply unchanged.

Ground rules for everything below:

- **Every command that changes anything is shown to the user first and run only on their explicit go-ahead** — snapshots excepted (Step 2 allows those on your own initiative, but still say what you're running).
- **One node at a time, control plane before workers, one minor at a time.** Never run an upgrade command across all nodes in parallel.
- **Pin exact versions** (`v1.32.4+k3s1`, not a channel like `stable`), taken from the prep report's "Target versions" section and re-confirmed against the distro's releases page.
- **Store run artefacts** (snapshots copied off-node, command output worth keeping) in the run directory next to the report: `~/.<platform>-upgrade/<cluster-name>/<current>-to-<target>/`.
- If the cluster's version lives in a repo (`management.method: iac|gitops`), the change goes through a PR exactly like EKS — e.g. bumping `version:` in a system-upgrade-controller `Plan`, or `kubernetesVersion` in `talconfig.yaml`. Even where the upgrade itself is a command (Talos), update the repo to match afterwards so the next apply doesn't revert it.

Generic drain/uncordon, used wherever a node is upgraded in place:

```bash
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data --timeout=10m
# ... upgrade the node ...
kubectl uncordon <node>
kubectl get node <node> -o wide   # Ready, on the target version
```

`--delete-emptydir-data` discards emptyDir contents on that node — mention it when asking for the go-ahead. On a single-node cluster, draining evicts everything with nowhere to go; skip the drain only if the user explicitly prefers to take the downtime without it.

## k3s

**Backup**

```bash
# Embedded etcd
sudo k3s etcd-snapshot save --name pre-upgrade-<target>
sudo k3s etcd-snapshot ls     # confirm it exists; default dir /var/lib/rancher/k3s/server/db/snapshots/

# SQLite (default single-server install) — consistent online copy
sudo sqlite3 /var/lib/rancher/k3s/server/db/state.db ".backup '/var/lib/rancher/k3s/server/db/state.db.pre-upgrade'"

# Always: the server token — a snapshot cannot be restored without it
sudo cat /var/lib/rancher/k3s/server/token
```

Copy the snapshot and token off the node into the run directory (the token is a secret — tell the user where it's stored and suggest they move it to their password manager). If `sqlite3` isn't installed, ask the user how they want to back up the SQLite datastore rather than copying a live DB file.

**Upgrade — install script (no system-upgrade-controller)**

Servers first, one at a time, then agents one at a time:

```bash
# Server node (flags come from /etc/rancher/k3s/config.yaml; if the original install used CLI flags, pass the same ones again)
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION=<v1.32.x+k3s1> sh -

# Agent node — K3S_URL/K3S_TOKEN (or INSTALL_K3S_EXEC=agent) are required, or the script installs a *server*
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION=<v1.32.x+k3s1> K3S_URL=https://<server>:6443 K3S_TOKEN=<token> sh -
```

Drain each node before and uncordon after (single-node: see above). Check how k3s was originally installed (`systemctl cat k3s` / `k3s-agent`, `/etc/systemd/system/k3s*.env`) before running, so you reproduce the same flags.

**Upgrade — system-upgrade-controller**

The controller drains, upgrades and uncordons nodes itself, at the `concurrency` in each `Plan`. Changing `version:` on the server and agent `Plan`s (agent plan normally waits on the server plan via `prepare`) is the trigger — a PR if the plans live in Git, otherwise `kubectl apply` with the user's go-ahead. Like a coupled EKS managed node group, that one go-ahead covers the whole node rollout — say so before asking — **but only if the Plan's own drain can actually complete unattended.** If prep flagged a storage layer with its own per-node PDB that it only relaxes once *it's* independently satisfied it's safe (Longhorn's `instance-manager` PDB is the common one — see below), the Plan's generic `kubectl drain` will simply hang against it with no one watching, and the one-go-ahead model breaks down. In that case, gate it instead (below) and treat each node as its own checkpoint, same as the install-script path.

```bash
kubectl -n system-upgrade get plans,jobs
kubectl get nodes -o wide -w
```

**Longhorn + system-upgrade-controller: gate it, don't let it sweep freely**

Longhorn's per-node `instance-manager` PodDisruptionBudget (`minAvailable: 1`, `expectedPods: 1`) blocks eviction of that pod outright — the controller's drain can't know this and will just block/retry. Longhorn only relaxes that PDB once it independently confirms it's safe: the node is cordoned, its `nodes.longhorn.io` object has `allowScheduling: false` *and* `evictionRequested: true` (both required — `evictionRequested` is rejected outright if `allowScheduling` is still `true`, a separate field from the Kubernetes-level cordon), and all volumes have rebuilt onto other nodes (`robustness: healthy`, or at minimum nothing `degraded`). There's no hook in the Plan spec for that — so make the Plan's `nodeSelector` require a label no node starts with, and apply that label by hand, one node at a time, only once Longhorn's own precondition is met:

```yaml
apiVersion: upgrade.cattle.io/v1
kind: Plan
metadata:
  name: k3s-server-upgrade        # same shape for RKE2
  namespace: system-upgrade
spec:
  concurrency: 1
  version: <v1.32.x+k3s1>
  serviceAccountName: system-upgrade
  cordon: true
  drain: { force: true, ignoreDaemonSets: true, deleteEmptydirData: true, timeout: 10m }
  nodeSelector:
    matchExpressions:
      - { key: node-role.kubernetes.io/control-plane, operator: In, values: ["true"] }
      - { key: k3s-upgrade.homelab/ready, operator: In, values: ["true"] }   # no node has this until released below
  upgrade:
    image: rancher/k3s-upgrade
```

Applying this Plan is inert and safe on its own — nothing matches until a node is labeled. Per node, in order:

```bash
kubectl cordon <node>
kubectl patch nodes.longhorn.io <node> -n longhorn-system --type merge -p '{"spec":{"allowScheduling":false}}'
kubectl patch nodes.longhorn.io <node> -n longhorn-system --type merge -p '{"spec":{"evictionRequested":true}}'
# wait until nothing reports robustness: degraded (and no faulted — stop and escalate if anything faults) —
# kubectl get volumes.longhorn.io -n longhorn-system -o custom-columns=NAME:.metadata.name,ROBUSTNESS:.status.robustness
# (ignore volumes that were already detached/unknown before you started — that's unrelated to this node)
kubectl label node <node> k3s-upgrade.homelab/ready=true    # releases this one node to the controller
# watch: kubectl -n system-upgrade get plans,jobs ; kubectl get node <node> -o wide -w
# once Ready on target version and Longhorn's volumes are healthy again:
kubectl patch nodes.longhorn.io <node> -n longhorn-system --type merge -p '{"spec":{"evictionRequested":false,"allowScheduling":true}}'
```

A transient `ServiceUnavailable` from `kubectl` while a control-plane node's own apiserver restarts mid-upgrade is expected, not a failure — keep polling rather than treating it as an abort signal. The upgrade job's own pod can also be left behind in `Unknown` phase if the node's container runtime restarts right as it exits — harmless (the Job's own `succeeded`/condition is authoritative, not the individual pod's phase); clean it up at close-out, don't treat it as a failure either.

If the cluster is GitOps-managed (ArgoCD/Flux), **check whether the Plan's namespace is managed with pruning/self-heal before applying anything imperatively.** A raw `kubectl apply` of the Plan into a namespace a GitOps tool owns is itself an unmanaged, untracked resource — commit it as a manifest through the normal PR flow instead, same as any other change in that repo.

Leaving the gate label on a finished node is harmless — the controller tracks per-node completion against the Plan's own version, so it won't re-trigger. This generalizes beyond Longhorn: any storage layer whose drain-safety depends on a live decision (a CSI driver with its own per-node PDB, a replicated datastore that needs to confirm rebuild before letting its pod go) needs the same treatment — a Plan `nodeSelector` gate you release only once that layer's own precondition is actually met, not a blanket one-time go-ahead.

## RKE2

Same shape as k3s, with these differences:

```bash
sudo rke2 etcd-snapshot save --name pre-upgrade-<target>    # always embedded etcd
sudo cat /var/lib/rancher/rke2/server/token

# Server
curl -sfL https://get.rke2.io | INSTALL_RKE2_VERSION=<v1.32.x+rke2r1> sh - && sudo systemctl restart rke2-server
# Agent
curl -sfL https://get.rke2.io | INSTALL_RKE2_VERSION=<v1.32.x+rke2r1> INSTALL_RKE2_TYPE=agent sh - && sudo systemctl restart rke2-agent
```

The RKE2 install script does not restart the service — the restart is the disruptive part. system-upgrade-controller works the same as k3s.

## Talos Linux

**Backup**

```bash
talosctl -n <cp-ip> etcd snapshot ~/.talos-upgrade/<cluster>/<current>-to-<target>/etcd.snapshot
```

Also confirm the user still has their Talos secrets bundle / `talosconfig` and machine configs somewhere safe — they're needed for any rebuild, and they contain secrets, so ask rather than exporting them yourself.

**Talos OS upgrade (only if prep flagged it as a prerequisite)**

This reboots each node. Do it first, one node at a time, control plane first, with a health check between nodes:

```bash
talosctl -n <node-ip> get extensions          # system extensions in use?
talosctl -n <node-ip> upgrade --image <installer-image>:<talos-version>
talosctl -n <cp-ip> health
```

If the node uses system extensions, the installer image must be the matching Image Factory image (`factory.talos.dev/installer/<schematic-id>:<version>`), not the plain `ghcr.io/siderolabs/installer` — otherwise the extensions are dropped. Confirm the image with the user.

**Kubernetes upgrade**

```bash
talosctl -n <cp-ip> upgrade-k8s --to <target> --dry-run   # re-run, show the user the plan
talosctl -n <cp-ip> upgrade-k8s --to <target>
```

One command rolls every control-plane component *and* every node's kubelet, node by node. It's the Talos equivalent of a coupled managed node group: tell the user that one go-ahead covers control plane and workers, then monitor (`talosctl health`, `kubectl get nodes -o wide`). If the cluster is managed by **Omni**, don't use `talosctl` — guide the user through the upgrade in Omni and monitor from the cluster side.

## kubeadm

**Backup** (on a control-plane node, stacked etcd)

```bash
sudo ETCDCTL_API=3 etcdctl --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  snapshot save /var/backups/etcd-pre-upgrade-<target>.db
sudo tar czf /var/backups/kubernetes-pki-pre-upgrade.tgz /etc/kubernetes/pki
```

External etcd: snapshot via the external etcd cluster's own procedure — ask the user.

**Upgrade** (follows the upstream "Upgrading kubeadm clusters" procedure; package commands shown for apt — adapt for yum/dnf)

1. On every node, point the `pkgs.k8s.io` repo at the target minor (`/etc/apt/sources.list.d/kubernetes.list`), then `apt-get update`.
2. **First control-plane node:**
   ```bash
   sudo apt-mark unhold kubeadm && sudo apt-get install -y kubeadm='<1.32.x>-*' && sudo apt-mark hold kubeadm
   sudo kubeadm upgrade plan
   sudo kubeadm upgrade apply v<1.32.x>
   ```
3. **Other control-plane nodes:** upgrade the kubeadm package, then `sudo kubeadm upgrade node`.
4. **Each control-plane node, then each worker, one at a time:** drain; (workers: upgrade kubeadm package, `sudo kubeadm upgrade node`); then
   ```bash
   sudo apt-mark unhold kubelet kubectl && sudo apt-get install -y kubelet='<1.32.x>-*' kubectl='<1.32.x>-*' && sudo apt-mark hold kubelet kubectl
   sudo systemctl daemon-reload && sudo systemctl restart kubelet
   ```
   then uncordon.
5. Upgrade the CNI if prep said it needs it — per the CNI's own instructions.

## minikube

```bash
minikube start -p <profile> --kubernetes-version=v<1.32.x>
minikube status -p <profile>
```

Upgrades the whole (usually single-node) cluster in one go — full downtime for its workloads. If the user said in prep that recreating is acceptable, `minikube delete -p <profile>` + `minikube start` on the target is a valid alternative; deleting needs its own explicit go-ahead. Backup is usually skipped for disposable clusters — ask; if PV data matters, copy it out with `minikube ssh`/`minikube cp` or Velero first.

## kind

There's no in-place upgrade. Prefer creating the replacement alongside the old cluster:

```bash
kind create cluster --name <cluster>-<target-minor> --image kindest/node:v<1.32.x> --config <kind-config.yaml>
```

Redeploy workloads to it (however the user normally does — manifests, Helm, GitOps), validate, then `kind delete cluster --name <cluster>` only on an explicit go-ahead. Host port mappings in the kind config will clash if both run at once — if so, the user must choose between temporary different ports and delete-then-recreate (downtime). The new cluster's kube-context is `kind-<new-name>`; update `kube_context` (and `cluster_name` if it changed) in the config.

## MicroK8s

```bash
# Backup (dqlite) — if your MicroK8s version provides it
sudo microk8s dbctl --debug backup -o ~/microk8s-pre-upgrade-<target>.tar.gz

# Each node, one at a time
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data --timeout=10m
sudo snap refresh microk8s --channel=<1.32>/stable
kubectl uncordon <node>
microk8s status --wait-ready
```

Also check snap auto-refresh: if the user hasn't held it (`snap refresh --hold microk8s`), mention that snap may refresh nodes on its own schedule within the tracked channel.
