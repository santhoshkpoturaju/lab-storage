# Lab storage inventory

![Lab raw storage diagram](pics/raw-storage-specs.png)

The following inventory is based on the captured [lsblk output](raw-specs/lsblk.output).
Sizes are approximate; `lsblk` reports binary units (GiB and TiB).

| Host | Device | Disk capacity | Existing allocations shown | Potential capacity for storage |
| --- | --- | ---: | --- | ---: |
| gpuserver01 | `/dev/nvme0n1` | 1.8 TiB | About 112 GiB in boot, log, root, and `/opt` partitions | Approximately 1.6-1.7 TiB outside the listed partitions |
| intelnuc01 | `/dev/sda` | 931.5 GiB | This is currently assigned to other data drives but, can be formatted to setup the storage |
| worker01 | `/dev/nvme0n1` | 931.5 GiB | About 122 GiB in boot and root partitions | Approximately 810 GiB outside the listed partitions |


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

How the pieces connect:

- The Application pulls its manifests from `https://github.com/santhoshkpoturaju/argocd-envs.git`, branch `main`, path `environments/prod/longhorn`. That is a separate repository, so the chart in this repo has to be present at that path (copied or synced) for Argo CD to see it.
- It deploys to the local cluster (`https://kubernetes.default.svc`) into the `longhorn-system` namespace, which is created automatically (`CreateNamespace=true`).
- Sync is **manual**. There is no automated sync, self-heal or pruning, so review the diff in Argo CD and sync it yourself.
- Key `values.yaml` settings: replica data at `/mnt/longhorn` on nodes labeled `node.longhorn.io/create-default-disk=true`, 3 replicas with no shared-node placement, a non-default `longhorn` StorageClass, and the UI at `longhorn.app.home.nw` through Traefik. The UI has no authentication, so restrict network access to it.

Register the Application (after completing the prerequisites in the Longhorn README):

```sh
kubectl apply -f deployments/argocd/e3-longhorn-app.yaml
```

## Phone storage: Immich and Nextcloud

Phones connect over HTTPS through Traefik, on the home network only (no remote access yet). Both apps run on K3s and share one USB disk on `intelnuc01`.

| App | URL | Owns | Phone client |
| --- | --- | --- | --- |
| Immich | `https://immich.app.home.nw` | Photos and videos (`/mnt/usb/immich`) | Immich app, background upload |
| Nextcloud | `https://nextcloud.app.home.nw` | Documents and other files (`/mnt/usb/nextcloud`) | Nextcloud app or WebDAV. Camera auto-upload stays off so photos are not stored twice. |

- Bulk files sit on the USB disk through static local PVs, so the pods are pinned to the node with the disk. The databases (Postgres) and Nextcloud app config sit on Longhorn.
- Originals are stored as plain files, so the disk can be read on another computer. Immich's albums, faces and search live in its database, so keep the DB dumps (`immich/backups`).
- Credentials are pre-created Kubernetes Secrets referenced by name. No secret values are committed.
- The USB disk is **not a backup**. A second-disk backup job is still to do.
- For planned read-only access to Immich originals from file managers, see the
  [SMB raw export guide](raw-export/README.md).

Rollout order, details in the [USB storage runbook](deployments/usb-storage.md):

1. Format and mount the USB disk at `/mnt/usb` and create the `immich` and `nextcloud` directories.
2. Create the namespaces and Secrets.
3. Add DNS A records for both hostnames, and make sure phones trust the Traefik certificate.
4. Register the Applications, then review and manually sync each one in Argo CD:

```sh
kubectl apply -f deployments/argocd/e3-immich-app.yaml
kubectl apply -f deployments/argocd/e3-nextcloud-app.yaml
```

Before the first sync, copy each chart to `environments/prod/<app>` in the `argocd-envs` repo, and check the chart values with `helm template`.
