---
name: kubernetes-upgrade-prep
description: Runs a thorough, read-only readiness audit before a Kubernetes cluster version upgrade — Amazon EKS first and foremost, but also self-managed, homelab and bare-metal clusters (k3s, RKE2, Talos Linux, kubeadm, minikube, kind, MicroK8s). Covers deprecated API usage, PDB/drain blockers, cluster health (EKS Upgrade Insights on EKS, distro-native health checks elsewhere), distro version-skew rules, and compatibility research for every addon, bundled component and in-cluster controller (ALB controller, Karpenter/cluster-autoscaler, cert-manager, ingress controllers, Traefik, CNI, admission webhooks, CSI drivers, etc.) against the target Kubernetes version. Produces a severity-rated findings report and a go/no-go recommendation. Starts every run by asking the user to confirm platform, cluster identity, how the cluster is managed (IaC repo or none), compute/node layout, and target version first — never assumes or infers these. Use whenever the user is planning, preparing, or scoping a Kubernetes version upgrade on EKS or a k3s/Talos/minikube/kubeadm-style cluster, asking "is it safe to upgrade," or invoking /kubernetes-upgrade-prep directly. Investigates and reports only — never bumps versions, applies IaC, runs an upgrade command, or merges anything; that's a separate execution step.
metadata:
  version: "2.0.0"
---

# Kubernetes Upgrade Prep

This is the investigation phase of a Kubernetes cluster upgrade: find out, before anyone touches a version number, whether the cluster is actually ready to move to the next Kubernetes version, and exactly what would break if it did. The value of this skill is catching the thing nobody remembered to check — the one that's always a human guessing which release notes matter — not running a few `kubectl` one-liners that could already be scripted.

It was built for Amazon EKS and that remains the default path, but the same audit applies to self-managed clusters — homelab and bare-metal distros like k3s, RKE2, Talos Linux, kubeadm, minikube, kind and MicroK8s. Everything Kubernetes-generic (deprecated APIs, PDBs, controller compatibility) is identical; the AWS-specific parts (EKS Upgrade Insights, EKS-managed addons, `eksup`) are swapped for the distro's own equivalents. Wherever this file says "EKS-only," follow `references/self-managed.md` instead for non-EKS platforms.

**This skill is strictly read-only.** Query the cluster, cloud/distro APIs, and the internet. Never run `kubectl apply/delete/drain/cordon`, never run any IaC apply/deploy command (`terraform apply`, `tofu apply`, `terramate run`, `terragrunt apply`, `cdk deploy`, etc.), never run a distro upgrade command (`k3s` install script, `talosctl upgrade`/`upgrade-k8s` without `--dry-run`, `kubeadm upgrade apply`, `minikube start --kubernetes-version`, `snap refresh`), never edit IaC files, never open a PR, never create tracking tickets. If any of that feels useful, say so in the report and stop there — that's the execution skill's job, not this one.

## Step 0: always confirm context with the user before touching anything

Don't guess at this or quietly infer it from whatever repo happens to be open — asking up front is cheap, and a wrong assumption here (wrong platform, wrong kube-context, wrong stack path) silently invalidates the whole audit. Treat this as the mandatory first thing that happens on invocation, every time, not a fallback for when a config is missing.

Ask for:

1. **Platform** — `eks`, `k3s`, `rke2`, `talos`, `kubeadm`, `minikube`, `kind`, `microk8s`, or other. You may run the read-only detection in `references/self-managed.md` ("Detecting the platform") to *suggest* an answer, but show the user what you found and have them confirm — never proceed on a detection alone.
2. **Cluster identity** —
   - **EKS:** cluster name, AWS account (ID or alias), region.
   - **Everything else:** a cluster name to file it under (for a minikube/kind cluster this is the profile/cluster name), and the kube-context to use. For Talos, also the `talosctl` context/endpoint and a control-plane node IP.
3. **How the cluster is managed** —
   - **EKS:** the IaC tool (Terraform, OpenTofu, Terramate, Terragrunt, CDK, or other) and the repo and exact file path(s) declaring the cluster version and addon versions. If the user doesn't know offhand, offer to go find it yourself (grep the repo they point you to) and show them what you found before proceeding, rather than assuming a path.
   - **Everything else:** whether versions live in a repo at all (Ansible, Terraform, Talos machine configs, a GitOps-managed system-upgrade-controller `Plan`, etc.) or the cluster is managed by hand. **No repo is a normal, fully supported answer here** — don't push the user to create one. If there is a repo, record its path and the file(s) holding the version, same as EKS.
4. **Compute / node layout** —
   - **EKS:** managed node groups, Karpenter, Fargate, or mixed.
   - **Everything else:** number of control-plane and worker nodes (single-node is common and changes the drain story — see step 4 below), and the datastore (embedded etcd, external etcd, or k3s/RKE2's SQLite/kine).
5. **Target Kubernetes version** — confirm it's the next minor (N → N+1), not a multi-minor jump; if it is a jump, say so and flag that it changes the risk profile before going further. Most distros (k3s, RKE2, kubeadm, Talos) also require stepping one minor at a time.
6. **Report location** — confirm the default for the platform (see "Where files live" below) or ask where else they'd like it.

If the config file for this cluster already exists, read it and use it to pre-fill your questions rather than asking from scratch — show the user what's on file and have them confirm or correct it in one pass ("here's what I have for homelab-k3s, still accurate?"), rather than silently trusting a file that might be stale. Either way, write/update the config per the schema in `references/cluster-config.md` once confirmed, so next time this is a quick confirm instead of a full interview.

Only move on to the audit once the user has confirmed this context. The config file is the only thing the skill persists between runs — everything else is read fresh each time.

### Where files live

| Platform | Config | Report |
|---|---|---|
| `eks` | `.eks-upgrade/<aws-account-alias>/<region>/<cluster-name>/config.yaml` in the current (IaC) repo | `.eks-upgrade/<aws-account-alias>/<region>/<cluster-name>/<current>-to-<target>/upgrade-prep.md` |
| anything else | `~/.<platform>-upgrade/<cluster-name>/config.yaml` | `~/.<platform>-upgrade/<cluster-name>/<current>-to-<target>/upgrade-prep.md` |

The top-level directory is always named after the platform — `.eks-upgrade`, `.k3s-upgrade`, `.talos-upgrade`, `.minikube-upgrade`, and so on (`.k8s-upgrade` for `other`) — so the platform is never repeated as a path segment below it.

Non-EKS clusters default to the user's home directory because there often isn't a dedicated repo for them. If the user *does* manage one from a repo and would rather keep the files there, use `.<platform>-upgrade/<cluster-name>/...` in that repo instead — their call. Either way everything for a cluster lives under its one `.<platform>-upgrade/` directory, never a second copy without the leading dot. Expand `~` to the real home directory when writing.

## The audit

Work through these in order; each one feeds the next, so don't skip ahead. Full command reference lives in `references/checks.md` (EKS and Kubernetes-generic) and `references/self-managed.md` (distro-specific) — read the relevant one(s) before running checks.

1. **Confirm current and target versions.** Read the current version from the IaC path in the config if there is one, and cross-check live — `aws eks describe-cluster` on EKS, `kubectl version` plus the distro's own version command elsewhere (see `references/self-managed.md`). Confirm the target with the user if it isn't obvious (usually "next minor"). Confirm the path is N → N+1, not a multi-minor jump, since that changes the risk profile considerably and may need to be staged as several separate upgrades. On self-managed platforms also check distro-level version gates: the Talos OS version must support the target Kubernetes version, the minikube binary must support it, kind needs a matching node image, MicroK8s needs a matching snap channel.

2. **Collect raw cluster state.** Nodes, pod health, PDBs, installed addons + versions (EKS addons on EKS; bundled components like CoreDNS, Traefik, flannel, local-path-provisioner, metrics-server elsewhere), Helm releases/images for in-cluster controllers, and any `kubectl` output needed for the later steps. Do this once, up front, so later steps all work off the same snapshot rather than re-querying a cluster that may be changing under you.

3. **Deprecated/removed API check.** On EKS run `eksup analyze` (preferred) or `kubent` if `eksup` isn't available. On every other platform `eksup` doesn't apply — use `kubent` or `pluto`. Scope it to the current → target version gap. Anything flagged here is a hard blocker unless remediated first — there is no "proceed anyway."

4. **PDB and drain-blocker audit.** Don't stop at "does a PDB exist" — that's necessary but not sufficient. Check for: PDBs with `minAvailable`/`maxUnavailable` that would prevent a node from ever fully draining, single-replica workloads with *no* PDB at all (these drain silently with no protection, which is its own kind of risk), and anti-affinity/topology-spread rules that could strand pods on a draining node with nowhere to go. If Karpenter is in play, also check `do-not-disrupt` annotations and Karpenter's own disruption budgets. On a **single-node cluster**, say plainly that any node-level upgrade means full workload downtime (nowhere to drain to) — rate it by what's running there, not as an automatic blocker.

5. **Cluster health.** On EKS, `aws eks list-insights` / `describe-insight` surfaces a lot of what used to require manual digging — use it as the primary source, not an afterthought. On other platforms there's no Insights equivalent; use the distro's own health and dry-run tooling (`talosctl health`, `talosctl upgrade-k8s --dry-run`, `kubeadm upgrade plan`, `k3s check-config`, `microk8s inspect`, etc. — see `references/self-managed.md`) plus the API server's `apiserver_requested_deprecated_apis` metric. Cross-check node and add-on health the usual way (see `references/checks.md`). Also note whether a backup mechanism exists (etcd/datastore snapshots on self-managed platforms) — execution will need one.

6. **Compatibility research for everything running in the cluster.** This is the step that actually requires judgment, not deterministic scripting — don't try to shortcut it with a keyword search across "all services." Instead:
   - From the state collected in step 2, build the actual list of things that matter: on EKS the EKS-managed addons (VPC CNI, kube-proxy, CoreDNS, EBS/EFS CSI, etc.); on other platforms the distro's bundled components and the CNI/CSI the user installed (Cilium, Calico, Longhorn, MetalLB, etc.); plus, everywhere, any cluster-critical controllers running as workloads (load-balancer controllers, Karpenter or cluster-autoscaler, cert-manager, external-dns, ingress controllers, admission webhooks like OPA/Gatekeeper/Kyverno, service mesh if present).
   - For each one, look up its own release notes/changelog/compatibility matrix for the target Kubernetes version — its GitHub releases page is almost always the authoritative source, not a generic web search. `references/compatibility-research.md` has the known sources and gotchas for the common ones.
   - For EKS-managed addons specifically, pull the compatible version set live via `aws eks describe-addon-versions --kubernetes-version <target>` — never assume or hardcode a version pairing. For distro-bundled components, the distro's release notes for the target release list the bundled versions — use those, same principle.

7. **Rate every finding.** Critical (blocks the upgrade outright, no safe path forward without remediation first) → High (will break post-upgrade, but a known fix exists) → Medium (deprecated or soon-removed, not an immediate break) → Low (informational/cosmetic, e.g. a controller is a few patches behind but nothing version-gated). Don't collapse this into a single "looks fine" — the report's entire value is letting a human triage by severity instead of re-deriving it. Don't downgrade severity just because it's a homelab; the user can decide a Critical is acceptable for them, but the rating should reflect the technical reality.

8. **Offer ticket tracking for Critical/High findings.** This is optional and only ever happens with the user's explicit go-ahead — see `references/ticket-tracking.md` for the full flow. For a homelab, the likely answer is "no tickets" — offer once, briefly, and move on. Whatever happens here, make sure every Critical/High row in the report's findings tables ends up with its `Tracking` column filled in — a ticket link, or `—` if none was created.

9. **Cross-check against a lower environment, if one exists.** If dev/staging (or a throwaway minikube/kind cluster) already sits on the target version, pull its history — did it hit any of the issues found here? That's free validation; use it.

## Write the report

Write a single local markdown file (don't try to push it to Confluence or anywhere else — that's for the human to do once they've reviewed it). Use the structure in `references/report-template.md`. Default the path per "Where files live" above unless the user asks for somewhere else.

Lead the report with a clear **go / no-go / go-with-conditions** recommendation and the list of anything Critical or High that needs resolving first — don't bury the verdict under the raw findings. Everything below that is the evidence for how you got there.

Once it's written, record its path in `report_path` in the cluster's config (see `references/cluster-config.md`) — this is how `kubernetes-upgrade-execute` finds the report later, including when the user chose a non-default path. Don't skip this just because the default path is predictable; a later run shouldn't have to guess.

## When you're done

Tell the user where the report landed, summarize the verdict and any Critical/High items in a couple of sentences, and stop. Don't propose opening tickets, editing IaC, running upgrade commands, or triggering CI yourself — flag that those are the logical next step and let the human (or `kubernetes-upgrade-execute`) take it from here.
