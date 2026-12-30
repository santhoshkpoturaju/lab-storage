# USB disk, Immich and Nextcloud

The attached USB HDD has 1 TB nominal capacity. Immich is used for automatic
phone photo and video backups; SMB shares provide general file storage for
phones and laptops. The owner reported on 2026-12-29 that the disk is mounted
on `worker01`. The checked-in K3s configuration still targets `intelnuc01`;
reconcile the Kubernetes node label and mount paths before syncing. Existing
PVs and their data need a reviewed migration plan, not just a values change.
Phones use HTTPS through Traefik:
`https://immich.local.dns` and `https://nextcloud.local.dns`. These and the
hostnames in the Helm values are placeholders: substitute the actual hostnames
before deployment, and configure matching DNS and TLS. Update client URLs when
changing an existing deployment. Both Applications are manually synced.

```
/mnt/usb/
├── immich/       # library: originals, thumbs, DB dumps
└── nextcloud/    # Nextcloud data directory
```

These are configured paths, not a confirmed live mount layout. The owner
reported the Immich library at `/usb-storage/immich-library`; the diagram
shows `/mnt/usb-storage`. Verify the actual mount and directories.
Databases and app config are configured for Longhorn; bulk files use static
local PVs. Each app owns its directory; do not point both at the
same folder, and do not enable Nextcloud camera upload (Immich owns photos).
Keep general SMB shares separate from these app-owned directories. See the
[SMB guide](raw-export/README.md) for access and client tests.

## Prepare the disk (once, on the node)

For a new, empty disk only: verify the device with `lsblk` first; formatting
destroys data. If the provisioned USB disk already contains data, do not format
it or repeat these preparation commands; verify its mount and directories.

```sh
sudo mkfs.ext4 -L usbdata /dev/<device>1
sudo mkdir -p /mnt/usb
echo 'LABEL=usbdata /mnt/usb ext4 defaults,nofail 0 2' | sudo tee -a /etc/fstab   # prefer UUID=<uuid> from blkid
sudo mount -a
sudo mkdir -p /mnt/usb/immich /mnt/usb/nextcloud
sudo chown 1000:1000 /mnt/usb/immich     # match the Immich container UID
sudo chown 33:33 /mnt/usb/nextcloud      # www-data in the Nextcloud image
findmnt -T /mnt/usb
```

Local PVs do not check that the disk is mounted: if it is missing, the apps
write to the root filesystem. Confirm `findmnt -T /mnt/usb` shows the USB
device before syncing.

## Create secrets (never commit values)

```sh
kubectl create ns immich; kubectl create ns nextcloud
kubectl -n immich create secret generic immich-postgres --from-literal=password='<pw>'
kubectl -n nextcloud create secret generic nextcloud-postgres --from-literal=username=nextcloud --from-literal=password='<pw>'
kubectl -n nextcloud create secret generic nextcloud-admin --from-literal=nextcloud-username=admin --from-literal=nextcloud-password='<pw>'
```

## Rollout

```sh
kubectl apply -f deployments/argocd/e3-immich-app.yaml
kubectl apply -f deployments/argocd/e3-nextcloud-app.yaml
```

Review and sync each Application in Argo CD. Add DNS A records for both
hostnames pointing at the Traefik VIP, and make sure the Traefik certificate
is trusted by phones (mobile apps reject untrusted certificates).

## Notes

- Verify the pinned chart versions and the Immich Postgres image tag against
  upstream before first sync; `values.yaml` keys are written from the upstream
  charts and should be checked with `helm template`.
- Immich runs its first-time admin setup in the web UI; then install the mobile
  app and set the server URL to the HTTPS hostname.
- Back up: the USB disk alone is not a backup. Add a second disk with a restic or
  rsync CronJob, and keep Immich's DB dumps (`immich/backups`).
