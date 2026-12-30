# Lab storage inventory

![Lab raw storage diagram](pics/raw-storage-specs.png)

The diagram shows the overall design, including planned components. Its USB
connection points to `worker01`, while the checked-in Immich and Nextcloud
volume settings use `intelnuc01`. Verify the live USB host and mount before
following either; the diagram's hostnames and URLs are illustrative.

The node disk inventory is based on the captured [lsblk output](raw-specs/lsblk.output);
the USB HDD is separately reported and is not identified in that snapshot.
Sizes are approximate; `lsblk` reports binary units (GiB and TiB).

| Host | Device | Disk capacity | Existing allocations shown | Potential capacity for storage |
| --- | --- | ---: | --- | ---: |
| gpuserver01 | `/dev/nvme0n1` | 1.8 TiB | About 112 GiB in boot, log, root, and `/opt` partitions | Approximately 1.6-1.7 TiB outside the listed partitions |
| intelnuc01 | `/dev/sda` | 931.5 GiB | Snapshot shows 300 GiB for `/DATA` and 250 GiB for Longhorn | Verify current usage; see the [Longhorn runbook](raw-storage-configurations/longhorn-storage.md). |
| worker01 | `/dev/nvme0n1` | 931.5 GiB | About 122 GiB in boot and root partitions | Approximately 810 GiB outside the listed partitions |
| USB HDD | Device and host to verify | 1 TB nominal | Immich and SMB storage, as reported; Nextcloud is also configured to use the USB mount | Shared capacity; verify free space with `df`. See the [USB storage runbook](deployments/usb-storage.md). |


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
| [deployments/immich/](deployments/immich) | Wrapper chart for the official Immich chart `0.12.0` (photos and videos), plus its own Postgres and a USB-backed library volume. |
| [deployments/argocd/e3-nextcloud-app.yaml](deployments/argocd/e3-nextcloud-app.yaml) | Argo CD `Application` `nextcloud` (namespace `nextcloud`). |
| [deployments/nextcloud/](deployments/nextcloud) | Wrapper chart for the official Nextcloud chart `9.4.7` (documents and general files), plus its own Postgres and a USB-backed data volume. |
| [deployments/usb-storage.md](deployments/usb-storage.md) | Runbook: USB disk preparation, secrets to create, and rollout for Immich and Nextcloud. |
| [deployments/raw-export/](deployments/raw-export) | SMB share considerations and Windows and phone testing. |

How the pieces connect:

- The Application pulls its manifests from `https://github.com/santhoshkpoturaju/argocd-envs.git`, branch `main`, path `environments/prod/longhorn`. That is a separate repository, so the chart in this repo has to be present at that path (copied or synced) for Argo CD to see it.
- It deploys to the local cluster (`https://kubernetes.default.svc`) into the `longhorn-system` namespace, which is created automatically (`CreateNamespace=true`).
- Sync is **manual**. There is no automated sync, self-heal or pruning, so review the diff in Argo CD and sync it yourself.
- Key `values.yaml` settings: replica data at `/mnt/longhorn` on nodes labeled `node.longhorn.io/create-default-disk=true`, 3 replicas with no shared-node placement, a non-default `longhorn` StorageClass, and the UI at `longhorn.app.home.nw` through Traefik. The UI has no authentication, so restrict network access to it.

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
| Immich | Configured local PV: `/mnt/usb/immich`; phones connect through `https://immich.app.home.nw` | [Immich deployment](deployments/immich/); [USB runbook](deployments/usb-storage.md) |
| SMB | USB-backed shares for general files; actual share names, paths, and host to verify | [SMB guide](deployments/raw-export/) |
| Nextcloud | Configured local PV: `/mnt/usb/nextcloud`; `https://nextcloud.app.home.nw` | [Nextcloud deployment](deployments/nextcloud/); [USB runbook](deployments/usb-storage.md) |

The intended path is phone -> Immich -> local PV -> Immich directory on the
USB disk; SMB clients connect to separate USB-backed shares. The Immich and
Nextcloud PVs are configured on `intelnuc01`; confirm the actual host given the
diagram discrepancy. HTTPS goes through Traefik; SMB connects directly to
the SMB server.

- Bulk files sit on the USB disk through static local PVs, so the pods are pinned to the node with the disk. The databases (Postgres) and Nextcloud app config sit on Longhorn.
- Originals are stored as plain files, so the disk can be read on another computer. Immich's albums, faces and search live in its database, so keep the DB dumps (`immich/backups`).
- Credentials are pre-created Kubernetes Secrets referenced by name. No secret values are committed.
- Keep independent copies of USB data and the Immich database. A second-disk backup job is still to do.
- Keep general-file shares separate from application-owned directories. If
  exposing Immich originals over SMB, make that share read-only; see the
  [SMB guide](deployments/raw-export/README.md).

Rollout order, details in the [USB storage runbook](deployments/usb-storage.md):

1. Verify the existing USB disk is mounted at `/mnt/usb` and the required directories exist. Do not format a disk containing data.
2. Create the namespaces and Secrets.
3. Add DNS A records for both hostnames, and make sure phones trust the Traefik certificate.
4. Register the Applications, then review and manually sync each one in Argo CD:

```sh
kubectl apply -f deployments/argocd/e3-immich-app.yaml
kubectl apply -f deployments/argocd/e3-nextcloud-app.yaml
```

Before the first sync, copy each chart to `environments/prod/<app>` in the `argocd-envs` repo, and check the chart values with `helm template`.
