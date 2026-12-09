# Report template

Mirrors the team's existing manual upgrade runbook format so it can be pasted straight into their usual doc space (e.g. Confluence) with minimal reformatting. Fill in every section — if a check found nothing, say "Nothing to action" explicitly rather than omitting the section, so a reader can tell "checked, clean" apart from "not checked."

````markdown
# <cluster-name> — Kubernetes Upgrade Prep (<current-version> → <target-version>)

**Platform:** <eks / k3s / rke2 / talos / kubeadm / minikube / kind / microk8s / other>
**Cluster:** <cluster-name>
**AWS Account / Region:** <aws-account-alias> (<account-id>), <region>   ← EKS only
**Kube context / distro version:** <context>, <e.g. k3s v1.31.4+k3s1, Talos v1.8.3>   ← self-managed only
**Compute / nodes:** <EKS: managed node groups / Karpenter / Fargate / mixed — self-managed: N control-plane, N workers, datastore>
**Managed via:** <IaC tool + path, GitOps repo, or "none (manual)">
**Generated:** <date>

## Recommendation: <GO / NO-GO / GO WITH CONDITIONS>

<1-3 sentences: the verdict and why. If NO-GO or conditional, list exactly what must be resolved first, referencing the Critical/High items below by number.>

| Severity | Count |
|---|---|
| Critical | <n> |
| High | <n> |
| Medium | <n> |
| Low | <n> |

## Prerequisites

### Deprecated / removed APIs

| # | Deprecated API | Suggested remediation | Severity | Tracking |
|---|---|---|---|---|
| | | | | |

### Service-level blockers

| # | Issue | Mitigation | Recommendation | Severity | Source | Tracking |
|---|---|---|---|---|---|---|

### PDB / drain-blocker audit

<Findings, or "Nothing to action.">

### Cluster health / EKS Upgrade Insights

<EKS: summary of insights returned, including informational ones. Self-managed: distro health/dry-run output (e.g. `talosctl upgrade-k8s --dry-run`, `kubeadm upgrade plan`), deprecated-API metric results, and distro version-gate checks (Talos support matrix, minikube/kind/MicroK8s support for the target).>

### Backup readiness

<Self-managed: datastore type and whether a working snapshot mechanism exists. EKS: whether Velero/AWS Backup is present. "Nothing to action" if covered.>

## Addon & controller compatibility

| Component | Installed version | Target-compatible? | Recommended version | Source | Severity | Tracking |
|---|---|---|---|---|---|---|

## Target versions

```
# EKS — control plane
eks_cluster_version = "<target>"

# EKS — add-ons (only list the ones this cluster actually manages)
eks_addon_vpc_cni_version    = "<version>"
eks_addon_kube_proxy_version = "<version>"
eks_addon_coredns_version    = "<version>"
eks_addon_ebs_csi_version    = "<version>"

# Self-managed — the exact distro release to move to, plus any prerequisite step
# e.g. k3s: v1.32.x+k3s1 | talos: Talos OS v1.x.y first, then Kubernetes v1.32.x
#      kind: kindest/node:v1.32.x | microk8s: channel 1.32/stable
```

## Reference environment cross-check

<If a lower environment already validated this version jump, summarize what it hit, if anything. Otherwise: "No reference environment available at this version yet.">

## Open items for follow-up (not blocking)

<Anything Medium/Low that's worth a ticket but doesn't need to happen before this upgrade — list them, don't file them.>
````
