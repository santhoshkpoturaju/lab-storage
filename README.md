# 🧰 Lab Storage

**A developer's home-lab blueprint for Kubernetes storage, GitOps, and
self-hosted media.**

[![K3s](https://img.shields.io/badge/K3s-Kubernetes-326CE5?logo=k3s&logoColor=white)](#architecture-and-trade-offs)
[![Helm](https://img.shields.io/badge/Helm-Wrapper%20Charts-0F1689?logo=helm&logoColor=white)](deployments/)
[![Argo CD](https://img.shields.io/badge/Argo%20CD-Manual%20GitOps-EF7B4D?logo=argo&logoColor=white)](deployments/argocd/)
[![Longhorn](https://img.shields.io/badge/Longhorn-Storage-00A98F)](deployments/longhorn/)
[![Immich](https://img.shields.io/badge/Immich-Media%20Backup-4250AF?logo=immich&logoColor=white)](deployments/immich/README.md)

[![GitHub stars](https://img.shields.io/github/stars/santhoshkpoturaju/lab-storage?style=social)](https://github.com/santhoshkpoturaju/lab-storage)
[![GitHub forks](https://img.shields.io/github/forks/santhoshkpoturaju/lab-storage?style=social)](https://github.com/santhoshkpoturaju/lab-storage/fork)
[![GitHub followers](https://img.shields.io/github/followers/santhoshkpoturaju?style=social)](https://github.com/santhoshkpoturaju)

> **Build your own lab:** Explore the diagrams, manifests, and runbooks as
> examples for your setup. Verify your hardware, paths, and configuration
> before deploying; this repository is not a turnkey installation.

⭐ Find this useful? Star or fork the repo, follow the author, or
[share an idea or issue](https://github.com/santhoshkpoturaju/lab-storage/issues).

🗺️ [Architecture](#architecture-and-trade-offs) ·
📸 [Immich guide](deployments/immich/README.md) ·
💾 [Storage inventory](#storage-inventory) ·
🚀 [Deployments](#deployments-argo-cd) ·
📋 [Project status](#project-status)

This repository documents a home lab's storage inventory and K3s deployment
configuration. It brings together GitOps with Argo CD, replicated Longhorn
storage, and a USB-backed Immich library for phone media backups. SMB shares
provide access to general files from phones and laptops.

![Lab raw storage diagram](pics/raw-storage-specs.svg)

The diagram shows the overall design, including planned components. The USB
disk is reported mounted on `worker01`, matching the diagram, but the
checked-in Immich and Nextcloud volume settings still use `intelnuc01`. Do not
sync those settings without reconciling the node label and mount paths. The
diagram's hostnames and URLs are illustrative.

## Local media backup with Immich

The goal is to automatically back up phone photos and videos to a
self-hosted Immich server, reducing reliance on paid cloud media storage.
This trades subscription costs for hardware, electricity, administration,
and responsibility for independent backups; savings depend on usage.

![Immich architecture: phone and users connect through Traefik to Immich, with USB media storage and Longhorn-backed PostgreSQL](pics/local-media-backup-via-immich.svg)

The design routes phones through Traefik to Immich, stores media on a
USB-backed persistent volume, and places PostgreSQL data on Longhorn.
The [Immich deployment guide](deployments/immich/README.md) explains the
components, configuration, limitations, and verification steps. The
architecture is illustrative, not proof of a working backup or restore.

## Project status

Status distinguishes reported operation from configuration checked into this
repository; it is not a live health check.

| Component | Status and evidence | Details |
| --- | --- | --- |
| USB HDD and Immich | **Reported provisioned:** 1 TB nominal USB disk mounted on `worker01` and Immich for phone photo/video backups. Mount path, synchronization, and recovery have not been independently verified here. | [Immich guide](deployments/immich/README.md), [USB runbook](deployments/usb-storage.md) |
| SMB | **Reported provisioned:** USB-backed general-file shares. Server, paths, permissions, and client tests still need verification. | [SMB guide](deployments/raw-export/) |
| Longhorn | **Configured:** wrapper chart and Argo CD Application are checked in; actual rollout and replica health are not established by these files. | [Longhorn chart](deployments/longhorn/), [storage preparation](raw-storage-configurations/longhorn-storage.md) |
| Nextcloud | **Configured:** chart and USB-backed data PV are checked in; live deployment is not established by these files. | [Nextcloud chart](deployments/nextcloud/), [USB runbook](deployments/usb-storage.md) |
| Independent backups | **Planned:** a separate-disk backup job and restore verification are still needed. | [USB runbook](deployments/usb-storage.md) |

## Architecture and trade-offs

- **Local USB PVs:** Immich and Nextcloud are configured with separate
  directories and static local PVs. This gives applications direct disk
  access, but ties them to the node holding the disk and does not ensure the
  disk is mounted. See the [Immich PV](deployments/immich/templates/usb-library.yaml)
  and [Nextcloud PV](deployments/nextcloud/templates/usb-data.yaml).
- **Longhorn for application state:** the configured Postgres claims and
  Nextcloud application storage use Longhorn, with three replicas configured
  across nodes. Replication consumes capacity and is not an independent
  backup. See the [Longhorn chart](deployments/longhorn/) and
  [USB runbook](deployments/usb-storage.md).
- **Manual GitOps:** the Argo CD Applications reference a separate environment
  repository and do not enable automated sync. Changes can be reviewed before
  rollout, but require an explicit sync. See the
  [Application definitions](deployments/argocd/).
- **Separate file access:** use Immich for managed media and separate SMB shares
  for general files. An optional originals share should be read-only to avoid
  changes outside Immich's management. See the [SMB guide](deployments/raw-export/).

## Verification and evidence

- The [captured disk inventory](raw-specs/lsblk.output) is a historical
  `lsblk` snapshot with anonymized hostnames, not a current capacity check.
- On 2026-12-29, the owner reported that the USB disk is mounted on `worker01`.
  The reported Immich library path is `/usb-storage/immich-library`. The
  checked-in Immich and Nextcloud PV values still identify `intelnuc01`, and
  the Immich path also differs. The Kubernetes node label, mount point, and
  Nextcloud path remain unverified; reconcile them before syncing or changing
  any volumes.
- On 2026-12-29, a repository review checked the placeholder hostnames in the
  Immich, Nextcloud, and Longhorn values. Helm was not available, so chart
  rendering was not performed. This does not verify a deployment.
- Live PV health, SMB client access, automatic phone uploads, and backup
  restores have not been verified from this repository. Use the
  [USB runbook](deployments/usb-storage.md), [Longhorn guide](deployments/longhorn/README.md),
  and [SMB client tests](deployments/raw-export/README.md#test-from-clients)
  to collect evidence before updating these statuses.

## Storage inventory

The node disk inventory is based on the captured [lsblk output](raw-specs/lsblk.output),
whose hostnames have been anonymized; the USB HDD is separately reported and is
not identified in that snapshot.
Sizes are approximate; `lsblk` reports binary units (GiB and TiB).

| Host | Device | Disk capacity | Existing allocations shown | Potential capacity for storage |
| --- | --- | ---: | --- | ---: |
| gpuserver01 | `/dev/nvme0n1` | 1.8 TiB | About 112 GiB in boot, log, root, and `/opt` partitions | Approximately 1.6-1.7 TiB outside the listed partitions |
| intelnuc01 | `/dev/sda` | 931.5 GiB | Snapshot shows 300 GiB for `/DATA` and 250 GiB for Longhorn | Verify current usage; see the [Longhorn runbook](raw-storage-configurations/longhorn-storage.md). |
| worker01 | `/dev/nvme0n1` | 931.5 GiB | About 122 GiB in boot and root partitions | Approximately 810 GiB outside the listed partitions |
| worker01 (reported) | USB device to verify | 1 TB nominal | Immich and SMB storage, as reported; Nextcloud is also configured to use the USB mount | Shared capacity; verify free space with `df`. See the [USB storage runbook](deployments/usb-storage.md). |


These are capacity estimates, not verified usable space. Before provisioning,
check partition tables and disk signatures (for example, with `parted` and
`wipefs -n`), LVM allocation (`pvs` and `vgs`), and filesystem usage (`df -h`).
Other OS disks and zram swap devices are excluded.

See the [Longhorn storage preparation runbook](raw-storage-configurations/longhorn-storage.md)
for the proposed 250 GiB allocation on each storage node.

## Deployments (Argo CD)

The [deployments/](deployments) directory holds the GitOps definitions used to install storage on the cluster.

| Path | Purpose |
| --- | --- |
| [deployments/argocd/e3-longhorn-app.yaml](deployments/argocd/e3-longhorn-app.yaml) | Argo CD `Application` named `longhorn` (namespace `argocd`, project `default`). Registering it is the hook that tells Argo CD to deploy Longhorn. |
| [deployments/longhorn/](deployments/longhorn) | Wrapper Helm chart (`Chart.yaml`, `values.yaml`) that pulls in the official Longhorn chart `1.13.1` and holds this lab's settings. See its [README](deployments/longhorn/README.md) for prerequisites and rollout. |
| [deployments/argocd/e3-immich-app.yaml](deployments/argocd/e3-immich-app.yaml) | Argo CD `Application` `immich` (namespace `immich`). |
| [deployments/immich/](deployments/immich) | [Immich architecture and deployment guide](deployments/immich/README.md), wrapper chart `0.12.0`, Postgres, and a USB-backed library volume. |
| [deployments/argocd/e3-nextcloud-app.yaml](deployments/argocd/e3-nextcloud-app.yaml) | Argo CD `Application` `nextcloud` (namespace `nextcloud`). |
| [deployments/nextcloud/](deployments/nextcloud) | Wrapper chart for the official Nextcloud chart `9.4.7` (documents and general files), plus its own Postgres and a USB-backed data volume. |
| [deployments/usb-storage.md](deployments/usb-storage.md) | Runbook: USB disk preparation, secrets to create, and rollout for Immich and Nextcloud. |
| [deployments/raw-export/](deployments/raw-export) | SMB share considerations and Windows and phone testing. |

How the pieces connect:

- The Application pulls its manifests from `https://github.com/santhoshkpoturaju/argocd-envs.git`, branch `main`, path `environments/prod/longhorn`. That is a separate repository, so the chart in this repo has to be present at that path (copied or synced) for Argo CD to see it.
- It deploys to the local cluster (`https://kubernetes.default.svc`) into the `longhorn-system` namespace, which is created automatically (`CreateNamespace=true`).
- Sync is **manual**. There is no automated sync, self-heal or pruning, so review the diff in Argo CD and sync it yourself.
- Key `values.yaml` settings: replica data at `/mnt/longhorn` on nodes labeled `node.longhorn.io/create-default-disk=true`, 3 replicas with no shared-node placement, a non-default `longhorn` StorageClass, and the UI at `longhorn.local.dns` through Traefik. The UI has no authentication, so restrict network access to it.

Register the Application (after completing the prerequisites in the Longhorn README):

```sh
kubectl apply -f deployments/argocd/e3-longhorn-app.yaml
```

## USB storage services

The attached 1 TB USB HDD holds bulk files. Immich and SMB shares are reported
as provisioned; their live settings and connectivity have not been verified
from this repository. The checked-in K3s configuration also defines Nextcloud.
Phones use the Immich app for automatic photo and video backups. SMB provides
general file storage for phones and laptops; copying a file to a share is not
necessarily automatic.

| Service | Storage and access | Details |
| --- | --- | --- |
| Immich | Reported library: `/usb-storage/immich-library`; chart still configures `/mnt/usb/immich`. Placeholder URL: `https://immich.local.dns` | [Immich deployment](deployments/immich/); [USB runbook](deployments/usb-storage.md) |
| SMB | USB-backed shares for general files; actual share names, paths, and host to verify | [SMB guide](deployments/raw-export/) |
| Nextcloud | Configured local PV: `/mnt/usb/nextcloud`; `https://nextcloud.local.dns` | [Nextcloud deployment](deployments/nextcloud/); [USB runbook](deployments/usb-storage.md) |

The intended path is phone -> Immich -> local PV -> Immich directory on the
USB disk; SMB clients connect to separate USB-backed shares. The Immich and
Nextcloud PV values currently target `intelnuc01`, despite the disk being
reported on `worker01`. Reconcile the node label and paths before syncing.
HTTPS goes through Traefik; SMB connects directly to the SMB server.

Hostnames ending in `.local.dns` are placeholders, including in the checked-in
Helm values. Substitute your actual hostnames before deploying, and configure
matching DNS records and trusted TLS certificates. Changing an existing
deployment's hostname also requires updating client URLs.

- Static local PVs tie workloads using them to the node in their affinity; the checked-in node currently needs correction. The databases (Postgres) and Nextcloud app config are configured for Longhorn.
- Originals are stored as plain files, so the disk can be read on another computer. Immich's albums, faces and search live in its database, so keep the DB dumps (`immich/backups`).
- Credentials are pre-created Kubernetes Secrets referenced by name. No secret values are committed.
- Keep independent copies of USB data and the Immich database. A second-disk backup job is still to do.
- Keep general-file shares separate from application-owned directories. If
  exposing Immich originals over SMB, make that share read-only; see the
  [SMB guide](deployments/raw-export/README.md).

Rollout order, details in the [USB storage runbook](deployments/usb-storage.md):

1. On the reported USB host `worker01`, verify the disk mount and required directories. Reconcile the PV node labels and paths before syncing. Do not format a disk containing data.
2. Create the namespaces and Secrets.
3. Add DNS A records for both hostnames, and make sure phones trust the Traefik certificate.
4. Register the Applications, then review and manually sync each one in Argo CD:

```sh
kubectl apply -f deployments/argocd/e3-immich-app.yaml
kubectl apply -f deployments/argocd/e3-nextcloud-app.yaml
```

Before the first sync, copy each chart to `environments/prod/<app>` in the `argocd-envs` repo, and check the chart values with `helm template`.
