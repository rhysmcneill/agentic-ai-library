# Backup: commands and what they actually protect

Run this before any version bump, every execution run. The point isn't ceremony — it's that a backup taken *after* something's already gone wrong is useless, so it has to happen while the cluster is still known-healthy (confirmed by Step 1's fresh check).

## What a backup here protects, and what it doesn't

- **Does protect:** workload manifests, persistent volume data, and cluster-scoped resources — recoverable by restoring into a new or the same cluster.
- **Does not protect (EKS):** the control-plane version itself. Amazon EKS does not support downgrading a cluster's Kubernetes version. Once the control plane moves, there is no "restore the control plane to its previous version" option — backups exist so that if something is unrecoverable at the workload level, you can rebuild elsewhere, not so the upgrade itself can be undone.
- **Self-managed (k3s, RKE2, Talos, kubeadm, MicroK8s):** an etcd/datastore snapshot taken *before* the upgrade, plus reinstalling the previous distro version, is a possible last-resort control-plane recovery. It's disruptive, loses every change made after the snapshot, and isn't guaranteed clean across a minor-version boundary — it's the user's decision, never something this skill starts. minikube/kind: recovery means recreating the cluster.

Say this plainly to the user before proceeding, not just in passing — it changes what "recovery" means if something goes wrong later in the run.

## Self-managed: etcd / datastore snapshot

For any non-EKS platform, the datastore snapshot is the primary backup — commands per distro are in `references/self-managed.md`. In every case:

- Snapshot on a healthy control-plane node, after Step 1 passed.
- Confirm the snapshot file exists and is non-empty (`ls -lh`), don't trust the exit code alone.
- Copy it **off the node** into the run directory (`~/.<platform>-upgrade/<cluster-name>/<current>-to-<target>/`) — a snapshot that only lives on the node you're about to upgrade isn't much of a backup.
- Capture what a restore also needs (k3s/RKE2 server token, kubeadm PKI, Talos secrets bundle) and tell the user where it is; these are secrets, so don't paste them into the report.
- Record the snapshot location in the cluster config (`backup.snapshot_dir`) and in the Execution Log.

If Velero is also installed, take a Velero backup as well (below) — it covers PV data, which a datastore snapshot doesn't.

## Velero (workload + PV backup)

```bash
# Confirm Velero is actually installed and healthy before relying on it
kubectl get pods -n velero
velero backup-location get

# Trigger an on-demand backup
velero backup create "eks-upgrade-<cluster-name>-<date>" \
  --include-cluster-resources=true \
  --wait

# Confirm it actually completed, don't just trust the command returned 0
velero backup describe "eks-upgrade-<cluster-name>-<date>" --details
```

A backup status of anything other than `Completed` (e.g. `PartiallyFailed`) needs the user's attention before you proceed — don't treat "it ran" as "it succeeded."

## AWS Backup (EKS only — EBS volumes / resources Velero doesn't cover)

This one has real parameters behind it — don't fill them with placeholders or silently assume defaults. Confirm all three with the user before the first run for a cluster, and save them to the cluster config (`backup:` block in `references/cluster-config.md`) so you're not re-asking every time:

- **Vault** — which backup vault to target. If the config doesn't have one, list what exists (`aws backup list-backup-vaults`) and ask which to use, rather than guessing at a name.
- **IAM role** — AWS Backup's own default service role (`arn:aws:iam::<account-id>:role/service-role/AWSBackupDefaultServiceRole`, created automatically the first time AWS Backup is used in the account) or a custom role. Ask which applies here; don't assume the default just because it's common.
- **Retention** — how long to keep the backup before AWS Backup deletes it. Offer **35 days** as a sensible starting default if the user has no existing preference, but confirm it rather than silently applying it — retention has real cost and compliance implications that are this user's call, not yours.

```bash
# Discover vaults if the config doesn't already name one
aws backup list-backup-vaults --query 'BackupVaultList[].BackupVaultName'

# Trigger an on-demand backup job with the confirmed parameters
aws backup start-backup-job \
  --backup-vault-name <vault> \
  --resource-arn <ebs-volume-or-resource-arn> \
  --iam-role-arn <backup-role-arn> \
  --lifecycle DeleteAfterDays=<retention-days>

# Poll until completed
aws backup describe-backup-job --backup-job-id <job-id> --query 'State'
```

If the cluster relies on EBS-backed PVs for anything Velero's CSI snapshot integration doesn't already cover, check whether an AWS Backup plan exists and covers the relevant volumes; if not, this is worth flagging to the user as a gap even if it's out of scope to fix as part of this run.

## If no backup tooling is present at all

Don't skip this step silently — tell the user there's no backup mechanism in place for this cluster (for self-managed platforms the datastore snapshot needs no extra tooling, so this mainly means PV data isn't covered) and ask explicitly whether they want to proceed without one, or set one up first. Proceeding without any backup is a real decision they should make knowingly, not one made for them by omission.
