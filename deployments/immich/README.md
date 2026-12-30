# Immich: local media backup

The objective is to automatically back up phone photos and videos to a
self-hosted Immich server, reducing reliance on paid cloud media storage.
Actual costs include the disk, power, maintenance, and independent backups;
there is no assumed saving or guaranteed availability. Keep existing copies
until an independent backup and restore have been tested.

Immich and the 1 TB nominal USB HDD are reported as provisioned. The diagram
and checked-in configuration describe the intended design, not independently
verified live operation. Phone uploads, storage mounts, and restores still
need verification.

## Architecture

![Immich architecture: phones connect through Traefik to Immich, which uses USB media storage and Longhorn-backed PostgreSQL](../../pics/local-media-backup-via-immich.png)

1. Phones use the Immich app to upload photos and videos through HTTPS and
   Traefik. Automatic background uploads depend on client configuration,
   operating-system restrictions, connectivity, and available storage.
2. The Immich server uses a local persistent volume claim for its media
   library on the USB-attached HDD. The diagram shows local machine-learning
   and workflows; machine learning is enabled in the checked-in values, but
   the diagram does not prove which node runs each component.
3. PostgreSQL stores Immich metadata on a Longhorn-backed claim. A
   single-replica PostgreSQL StatefulSet uses replicated Longhorn storage as
   configured; this is not database high availability or an independent backup.
4. Argo CD references a separate environment repository and requires manual
   sync. The checked-in chart itself does not deploy the application.

The owner reported on 2026-12-29 that the USB disk is mounted on `worker01`
and the Immich library is at `/usb-storage/immich-library`. The diagram shows
`/mnt/usb-storage`, while the [chart values](values.yaml) still specify
`intelnuc01` and `/mnt/usb/immich`. The Kubernetes node label, mount point,
and library path have not been independently verified. Reconcile them before
syncing or changing PVs. Hostnames ending in `.local.dns` are illustrative
placeholders.

## Checked-in configuration

| Component | Configuration | Source |
| --- | --- | --- |
| Immich chart | Wrapper depends on the official chart `0.12.0` | [Chart.yaml](Chart.yaml) |
| Media library | Static `immich-library` PV/PVC, `ReadWriteOnce`, `Retain`, `usb-local`; configured for `700Gi` at `/mnt/usb/immich` with node affinity to `intelnuc01` | [PV template](templates/usb-library.yaml), [values](values.yaml) |
| Database | PostgreSQL StatefulSet with one replica and a `10Gi` Longhorn PVC; password from the pre-created `immich-postgres` Secret | [Postgres template](templates/postgres.yaml), [values](values.yaml) |
| Application | Traefik ingress at placeholder `immich.local.dns`; Valkey and machine learning enabled in values; storage template and 30-day trash configured | [values](values.yaml) |
| GitOps | Argo CD Application points to `environments/prod/immich` in the separate `argocd-envs` repository; sync is manual | [Application](../argocd/e3-immich-app.yaml) |

These settings are desired configuration, not evidence that the upstream
chart accepted every value or that the cluster is healthy. The local PV's
declared capacity does not reserve or enforce a filesystem quota. The USB
disk is shared with other uses, so check actual free space.

## Operation and verification

Follow the [USB storage runbook](../usb-storage.md) for preparation, Secrets,
and rollout. Before deployment, replace the placeholder hostname in the
appropriate deployment source and set up matching DNS, a trusted TLS
certificate, and client URLs. The Argo CD source is a separate repository;
changes here alone are not synced to the cluster.

Before testing, identify the actual node and verify the USB filesystem is
mounted at the expected mount point with `findmnt -M <mount-point>`. Confirm
the device, library directory, available space, and PV node affinity. A local
PV does not detect a missing USB mount: applications could write to the node's
root filesystem instead. Do not format or repartition a disk containing data.
Existing PVs and data require a reviewed migration plan; do not assume a
Helm values change safely moves them.

After confirming the intended deployment and permissions:

1. Check the Immich and PostgreSQL workloads and the `immich-library` PVC in
   the `immich` namespace; inspect failures instead of assuming they are ready.
2. From a phone on the intended network, sign in through the configured HTTPS
   address and upload a disposable test photo using the Immich app. Confirm it
   appears in Immich and that automatic backup is enabled on that phone.
   Repeat for each client and test background behavior under its OS settings.
3. Verify that the uploaded item reaches the intended USB-backed library and
   check available space. This confirms only the tested upload and path, not
   future backups or resilience.
4. Record the date, environment, and results of checks actually performed.
   Test recovery separately before relying on the system.

## Backup, recovery, and access

- Keep independent copies of both the media library and PostgreSQL data or
  database dumps; albums, people, and other metadata depend on the database.
  Plan and test restoring them together. Longhorn replication and a single
  USB disk do not protect against every failure, accidental deletion, or loss.
- Keep Nextcloud data and general SMB shares separate from the Immich
  directory. If originals are exposed over SMB, make that share read-only.
  See the [SMB guide](../raw-export/README.md).
- No live upload, restore, or performance result is asserted by this guide.
  Record actual verification before presenting any as completed.
