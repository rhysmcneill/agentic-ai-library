# Kubernetes Upgrade Execute

```
/plugin install kubernetes-upgrade-execute --marketplace rhysmcneill/agentic-ai-library
```

A Claude Code skill that carries out an Amazon EKS cluster version upgrade through your existing IaC and CI/CD pipeline, once [`kubernetes-upgrade-prep`](../kubernetes-upgrade-prep/SKILL.md) has already confirmed it's safe to. It takes a fresh backup (Velero and/or AWS Backup), bumps the control-plane version via a pull request, upgrades worker nodes with logic specific to managed node groups, Karpenter, or Fargate, watches automated health gates with predefined abort thresholds, and then bumps addon versions via a second pull request.

It also handles self-managed, homelab and bare-metal clusters — k3s, RKE2, Talos Linux, kubeadm, minikube, kind and MicroK8s. If the cluster's version lives in a repo, changes still go through a pull request; if there's no repo, it shows you the distro's own upgrade command (install script, `talosctl upgrade-k8s`, `kubeadm upgrade`, `snap refresh`, etc.) and runs it one node at a time only after you say go, after taking an etcd/datastore snapshot. Files for these clusters live under `~/.<platform>-upgrade/<cluster-name>/`.

A human approves every pull request merge, every upgrade command and every node-disruptive action — this skill never merges anything itself, and never attempts to roll back the control plane (Amazon EKS doesn't support downgrading a cluster's Kubernetes version, so recovery means restoring workloads, not undoing the version bump). It refuses to run at all without a go/no-go readiness report already produced by `kubernetes-upgrade-prep`.

See `SKILL.md` for the full instructions this skill follows, and `references/` for the exact commands, compute-type-specific node upgrade logic, backup procedures, and health-gate thresholds it uses.
