---
name: kubernetes-upgrade-execute
description: Executes an already-prepared Kubernetes cluster version upgrade — Amazon EKS through IaC and CI/CD, and self-managed, homelab or bare-metal clusters (k3s, RKE2, Talos Linux, kubeadm, minikube, kind, MicroK8s) through their own repo/GitOps flow or, where there's no repo, the distro's own upgrade commands — with a human approving every PR merge, every upgrade command and every node-disruptive step. Takes a fresh backup (Velero/AWS Backup on EKS; etcd/datastore snapshots on self-managed), upgrades the control plane (IaC PR, or a confirmed distro command one node at a time), handles worker node upgrades by compute type or distro, runs automated health gates with predefined abort thresholds, then upgrades addons/bundled components. Requires a go/no-go report from kubernetes-upgrade-prep first; refuses to proceed without one or if it says no-go. Use whenever the user wants to carry out, run, kick off, or execute a Kubernetes version upgrade on EKS or a k3s/Talos/minikube/kubeadm-style cluster (as opposed to just preparing/auditing for one). Never merges a PR, never runs an upgrade command without an explicit go-ahead, never skips a checkpoint, never attempts a control-plane downgrade — only forward fixes.
metadata:
  version: "2.1.1"
---

# Kubernetes Upgrade Execute

This is the half of a Kubernetes upgrade that actually touches the cluster, after `kubernetes-upgrade-prep` has already said it's safe to. The two skills are a pair: prep investigates and reports, this one carries the plan out — through the same IaC/CI pipeline (or, for a self-managed cluster with no repo, the same distro commands) a human would use, with a human approving every point where the blast radius is real. Nothing here is a shortcut around that process; it's a thin layer that drives it and watches the result so a human doesn't have to babysit every command and PR by hand.

The cluster config's `platform` decides which path applies. **EKS** (or a config with no `platform` field, which predates it) follows the steps below as written. **Every other platform** (k3s, RKE2, Talos, kubeadm, minikube, kind, MicroK8s) follows the same steps, with the platform-specific mechanics in `references/self-managed.md` — read it before Step 2 for those clusters.

**Every PR merge, every upgrade command, and every node-disruptive action needs an explicit human go-ahead.** Opening a PR, running read-only checks, and taking a backup are fine to do on your own initiative as part of the flow below — merging anything, running a distro upgrade command (`k3s` install script, `talosctl upgrade-k8s`, `kubeadm upgrade apply`, `snap refresh`, `minikube start --kubernetes-version`, etc.), draining/cordoning nodes, and triggering node replacement are not. If you ever find yourself about to do one without the human having just said yes to that specific thing, stop and ask instead. Commands that need `sudo` on a node: if you can't run them non-interactively, give the user the exact command to run themselves (e.g. via `! <command>`) rather than working around it.

## Step 0: Load context and refuse to proceed without a go

1. Find the cluster config (same file `kubernetes-upgrade-prep` writes — see `references/cluster-config.md` for schema and locations): for EKS, `.eks-upgrade/<aws-account-alias>/<region>/<cluster-name>/config.yaml` in the current repo; for anything else, `~/.<platform>-upgrade/<cluster-name>/config.yaml` (or `.<platform>-upgrade/<cluster-name>/config.yaml` in the cluster's repo if the user keeps it there). If the user hasn't said which cluster, list the `config.yaml` files under `.eks-upgrade/` in the current repo and under `~/.*-upgrade/` in the home directory (ignore any directory there whose `config.yaml` has no `platform` field — it isn't one of ours), and ask. If no config exists, tell the user to run `kubernetes-upgrade-prep` first and stop here; don't try to reconstruct this from scratch.
2. Find that cluster's prep report: check `report_path` in the config first, and fall back to `<config dir>/<current>-to-<target>/upgrade-prep.md` only if that field is absent — which means this cluster's prep report predates that field, not that one doesn't exist. If neither turns up a real report, don't guess further; tell the user and ask them to point you at it or re-run prep. Read it.
3. Check the verdict:
   - **NO-GO** — stop immediately and say why. Don't offer to proceed anyway.
   - **GO WITH CONDITIONS** — list the conditions back to the user and get explicit confirmation each one is actually resolved before continuing. Don't take their word for "yes it's fine" without naming what was supposedly fixed.
   - **GO** — continue.
4. For every Critical/High row in the report's findings tables that has a ticket link in its `Tracking` column: check that ticket's actual status before treating it as resolved. If a ticketing tool is usable in this session, query the ticket directly and use its real status. If no ticketing tool is available (or a row's `Tracking` cell is `—`), fall back to the same verbal confirmation as Step 0.3: ask the user to confirm that specific item is resolved, naming it, not a blanket "yes." Any ticket that's still open is treated the same as an unresolved condition — stop and surface it rather than proceeding past it.
5. If the report is more than a few days old, say so and ask whether to re-run the relevant prep checks (cluster state drifts — an addon could have changed, a new workload could have appeared with no PDB) rather than silently trusting a stale report.

## Step 1: Fresh final check

Re-run the fast subset of prep's checks against current state — not the whole compatibility research, just: node health, pod health, PDB/drain-blocker status, GitOps controller sync state if there is one (ArgoCD, Flux), and on self-managed platforms the distro health check (`talosctl health`, etcd member health, etc.). This is specifically to catch drift since the prep report was written, not to redo the full audit. If anything's unhealthy here, stop and surface it — don't proceed into an upgrade on top of an already-unhealthy cluster.

## Step 2: Backup

Take a fresh on-demand backup before touching anything — every run, regardless of whether a recent one exists. See `references/backup.md`. On EKS that's Velero and/or AWS Backup; if AWS Backup is in play, confirm the vault, IAM role, and retention period with the user and persist them to the cluster config. On self-managed platforms it's an etcd/datastore snapshot (plus Velero if installed), copied off the node — see `references/backup.md` and `references/self-managed.md`.

Be precise with the user about what this backup buys them:

- **EKS:** workload and data recovery only, **not** a way to undo the control-plane version bump — EKS does not support downgrading a cluster's Kubernetes version.
- **Self-managed:** a datastore snapshot plus reinstalling the previous distro version is a *last-resort* control-plane recovery path on k3s/RKE2/kubeadm/Talos — disruptive, not guaranteed clean, and never something this skill does on its own. For minikube/kind, recovery means recreating the cluster.

Either way the default plan if something goes wrong is fixing forward. Never attempt a version downgrade.

## Step 3: Control-plane upgrade

Choose the path from the config: EKS or `management.method: iac|gitops` → **PR path**; `management.method: none` → **command path**.

**PR path** (EKS, or a self-managed cluster whose version lives in a repo — e.g. a system-upgrade-controller `Plan`, Ansible vars, `talconfig.yaml`):

1. Locate the version field using the path recorded in the cluster config (see `references/cluster-config.md` if you need to re-derive it).
2. Before opening the PR, check whether node replacement rides along with this same change (see `references/node-upgrade.md` for EKS, `references/self-managed.md` otherwise). On EKS that's a managed node group tied to the same variable, or Karpenter on an AMI alias; on self-managed it's e.g. a system-upgrade-controller agent `Plan` sharing the version, or Talos `upgrade-k8s`, which upgrades kubelets in the same run. Tell the user plainly which is the case, so their merge decision already accounts for node disruption.
3. Edit the version field, open a PR with a clear description (what's changing, whether it also triggers node upgrades, link to the prep report), and **stop**.
4. Tell the user the PR is ready and that you need them to review and merge it — then wait. Don't poll aggressively; ask them to let you know once it's merged, or check back at a reasonable interval.
5. Once merged, confirm the pipeline/controller actually ran and the control plane reports the target version (`aws eks describe-cluster` on EKS; `kubectl version` and the distro version command elsewhere) before moving on.

**Command path** (self-managed with no repo):

1. Show the user the exact command(s) from `references/self-managed.md` for their platform, which node(s) they run on, in what order, and what is disrupted (single-node clusters: everything; HA: one control-plane node at a time). Also say whether the command upgrades kubelets/workers too (Talos `upgrade-k8s`, minikube, kind recreate, single-node k3s/MicroK8s do).
2. Get an explicit go-ahead. Default to one go-ahead per control-plane node; the user may approve the whole control-plane phase at once, in which case still stop at the first failed health check.
3. Run it, one control-plane node at a time, checking API server, node Ready, and etcd/datastore health against `references/checkpoints.md` before moving to the next node.
4. Confirm the control plane reports the target version before moving on.

## Step 4: Checkpoint — confirm before anything that disrupts nodes

This gate only applies to whatever actually requires *this skill* to take an action that disrupts nodes — it is not a blanket pause after every merge, because where replacement is already automatic (a coupled managed node group, Karpenter with an AMI alias and a working disruption budget, a system-upgrade-controller agent `Plan` merged in Step 3, Talos `upgrade-k8s`) the human's Step 3 go-ahead already covered it. Where this gate does apply:

- **EKS: an independently-versioned managed node group, or Karpenter not configured for automatic drift replacement** — the fix is an IaC change, opened as a PR exactly like Step 3. Never fix this with an imperative command like `kubectl delete nodeclaim`. Get the explicit merge go-ahead for this PR, same as any other.
- **EKS: Fargate** — triggering the rollout restart is a direct, imperative action with no PR step, so get an explicit go-ahead before running it.
- **Self-managed workers upgraded separately** (k3s/RKE2 agents via install script, kubeadm workers, MicroK8s worker nodes) — each node is drain → upgrade → uncordon. Present the plan (order, one node at a time) and get a go-ahead before the first drain; as in Step 3, default to per-node confirmation unless the user approves the whole phase.

Whichever applies, summarize current cluster health first so the user is deciding with current information, not the state from an hour ago.

## Step 5: Worker node rollout — context, then monitor

Branch by compute type or platform — `references/node-upgrade.md` for EKS (managed node groups, Karpenter, Fargate, mixed), `references/self-managed.md` for everything else. Either way, monitor against the health gates and abort thresholds in `references/checkpoints.md` throughout, whether or not you were the one who triggered the rollout, and check between nodes/batches rather than only at the end. If a threshold is breached, **stop and escalate to the user — don't try to self-correct or push through.** There's no automatic rollback available here (see Step 2); the only way out of a bad state is a human deciding the next move with full information.

## Step 6: Addon / component upgrade

- **EKS:** once nodes are healthy on the target version, bump the addon versions (pulled fresh from `aws eks describe-addon-versions --kubernetes-version <target>` — don't reuse prep's numbers without reconfirming), open a second PR, and **stop** for human merge, exactly as in Step 3.
- **Self-managed:** distro-bundled components (k3s Traefik/CoreDNS, RKE2 Canal, Talos-managed control-plane images, MicroK8s addons) usually move with the distro upgrade itself — verify they did, against the target release notes. User-installed components the prep report flagged (CNI, storage, ingress, cert-manager, etc.) upgrade through whatever normally manages them: a PR if they're in a GitOps/IaC repo, otherwise a `helm upgrade` or similar shown to the user and run only on their explicit go-ahead.

## Step 7: Final validation

Confirm every addon/component reports the expected version and is healthy (`Active` on EKS), nodes are all on the target Kubernetes version, and pod health matches the Step 1 baseline (or better).

## Step 8: Close out

1. Append an "Execution Log" section to the same report file `kubernetes-upgrade-prep` wrote — what actually happened, timings, exact commands run (self-managed), anything that deviated from plan, any threshold that got close to breaching even if it didn't. This is as valuable as the prep findings for whoever runs the next upgrade.
2. Remind the user which tracking tickets raised in the prep report (if any) should now be closed — pull them from the `Tracking` column of the findings tables. Don't close or edit them yourself, just list them.
3. On self-managed platforms, remind the user where the pre-upgrade snapshot lives and that it's safe to delete once they're satisfied — don't delete it yourself.
4. Summarize the outcome in a couple of sentences and stop.
