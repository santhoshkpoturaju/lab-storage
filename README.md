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

How the pieces connect:

- The Application pulls its manifests from `https://github.com/santhoshkpoturaju/argocd-envs.git`, branch `main`, path `environments/prod/longhorn`. That is a separate repository, so the chart in this repo has to be present at that path (copied or synced) for Argo CD to see it.
- It deploys to the local cluster (`https://kubernetes.default.svc`) into the `longhorn-system` namespace, which is created automatically (`CreateNamespace=true`).
- Sync is **manual**. There is no automated sync, self-heal or pruning, so review the diff in Argo CD and sync it yourself.
- Key `values.yaml` settings: replica data at `/mnt/longhorn` on nodes labeled `node.longhorn.io/create-default-disk=true`, 3 replicas with no shared-node placement, a non-default `longhorn` StorageClass, and the UI at `longhorn.app.home.nw` through Traefik. The UI has no authentication, so restrict network access to it.

Register the Application (after completing the prerequisites in the Longhorn README):

```sh
kubectl apply -f deployments/argocd/e3-longhorn-app.yaml
```
