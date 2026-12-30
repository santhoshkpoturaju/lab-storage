# Repository guidance

This repository documents a home-lab storage inventory, Helm wrapper charts,
Argo CD Applications, and operational runbooks. Start with [README.md](README.md)
for the architecture, status, and links to component details.

## Source of truth and status

- Treat checked-in manifests as configuration, not proof of a live deployment.
  Distinguish reported operation, verified results, and planned work. Do not
  invent health checks, performance results, or backup verification.
- [raw-specs/lsblk.output](raw-specs/lsblk.output) is a historical snapshot
  with anonymized hostnames; verify live disk identity, capacity, and usage
  before recommending changes.
- The owner reported on 2026-12-29 that the USB disk is mounted on `worker01`
  and the Immich library is at `/usb-storage/immich-library`. Immich and
  Nextcloud PV values still specify `intelnuc01`, and the Immich path differs.
  Flag these discrepancies; verify the Kubernetes node label and mount paths
  before syncing or changing persistent volumes.
- The [Immich architecture diagram](pics/local-media-backup-via-immich.png)
  also shows `worker01` and `/mnt/usb-storage`; the checked-in Immich values
  use `intelnuc01` and `/mnt/usb/immich`. Consult the
  [Immich guide](deployments/immich/README.md) and verify the mount before
  proposing changes. The diagram does not establish actual pod placement or a
  verified backup.
- Argo CD Applications reference the separate `argocd-envs` repository and
  use manual sync. Changes here do not automatically update that source.

## Safety and privacy

- Use illustrative `.local.dns` hostnames, never actual local DNS names.
  Helm hostnames are placeholders and must be replaced along with matching DNS,
  certificates, and client URLs for deployment.
- Never commit credentials or secret values. Preserve references to
  pre-created Kubernetes Secrets.
- Do not format disks, modify partitions, or change live infrastructure as
  part of a repository review. Storage runbooks must make destructive steps
  explicit and require verification of the device and existing data.
- Keep Immich and Nextcloud data directories separate. General SMB shares
  should not provide write access to application-owned data; an optional
  Immich originals share should be read-only.
- Replication and a single USB disk are not substitutes for independent
  backups and tested restores.
- Describe self-hosting as a potential way to reduce cloud costs, not a
  guaranteed saving or replacement for an independent backup.

## Changes and validation

- Update the relevant inventory, status, and component links when behavior or
  configuration changes. Record the source and date of actual verification,
  and say what was not tested.
- For chart changes, inspect the wrapper chart and dependency versions, then
  run `helm lint` and `helm template` for the affected chart when Helm and
  its dependencies are available. Rendering alone does not verify a cluster.
- For documentation, check affected relative links and command examples.
  Never run destructive runbook commands as a documentation test.
