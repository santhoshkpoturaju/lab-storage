# Longhorn on K3s

This is a staged, manually synced installation of Longhorn chart `1.13.1`.
It does not deploy Longhorn or change any nodes by itself. The chart creates a
non-default `longhorn` StorageClass; existing default StorageClasses and PVCs
are not intentionally changed. New claims must explicitly select `longhorn`.

The V1 data engine uses `/mnt/longhorn` on nodes labeled
`node.longhorn.io/create-default-disk=true`. The default Longhorn disk is not
created on other nodes. This controls **replica storage**, not placement of
Longhorn manager or CSI components: nodes where workloads mount Longhorn
volumes also need the relevant prerequisites. Three replicas are configured
with node-level soft anti-affinity disabled, so replicas cannot share a node.
With exactly three storage nodes, there is no spare node on which to rebuild a
third replica during a node outage.

The UI is configured at `https://longhorn.local.dns/` through Traefik. This is
a placeholder: substitute your actual hostname in the Helm values, DNS, TLS
certificate, and client URLs before deploying or changing an existing route.
**It has no authentication**: anyone who can reach it can manage Longhorn
storage. TLS encrypts traffic but does not restrict access. Limit access to
trusted administrators using network controls, and do not expose this route to
the internet. The route itself does not enforce that restriction.

## Before installing

1. Confirm the Kubernetes server is **1.34 or newer**, compatible with
   [Longhorn 1.13.1 requirements](https://longhorn.io/docs/1.13.1/deploy/install/).
   Confirm K3s and all nodes meet those requirements, including privileged
   workloads, mount propagation, and V1 `open-iscsi`/running `iscsid`.
   Avoid open-iscsi 2.1.12; see the upstream requirements. Install an NFSv4
   client on nodes that need RWX volumes. Run `longhornctl check preflight`
   using the matching version and resolve its findings.
2. Verify `/mnt/longhorn` is a persistent, mounted filesystem on each of the
   three intended servers, approximately 250 GB each. Verify the correct device
   and mount after reboot (`findmnt -T /mnt/longhorn`); do not rely on an empty
   directory on the root filesystem. Ensure mounts are available before
   Longhorn starts and have adequate free space.
3. Check `kubectl get nodes --show-labels` for the disk-creation label. Remove
   or account for any existing matching labels on unintended nodes. Label the
   three intended nodes **before the first sync**, replacing the placeholders:

   ```sh
   kubectl label node <node-1> <node-2> <node-3> node.longhorn.io/create-default-disk=true
   ```

   Labels and the default data path only control initial disk creation; they
   do not move, remove, or reconfigure existing Longhorn disks. If Longhorn
   has ever been installed, inspect existing Longhorn nodes, disks, volumes,
   resource ownership and backups first. This is not an upgrade or migration
   procedure; follow the [upstream upgrade guide](https://longhorn.io/docs/1.13.1/deploy/upgrade/)
   and supported upgrade path instead.
4. Confirm Traefik's `websecure` entrypoint and ingress class are available,
   and restrict access to the route at the network layer. Resolve the
   [MetalLB and ServiceLB ownership transition](../metallb/README.md) before
   relying on the shared ingress VIP. Create a DNS A record for
   your actual hostname pointing to the verified VIP.
5. The Traefik TLS annotation enables HTTPS without an ingress-specific
   Secret. Traefik selects a matching certificate by SNI or falls back to its
   default certificate. Confirm the selected certificate is trusted by clients
   and valid for that hostname; a generated default certificate may
   not be trusted or cover that hostname. Configure an appropriate certificate
   in Traefik if needed. No `longhorn-tls` Secret is required.

## Rollout

1. Commit and push the chart and Application to `main`, which the Application
   tracks. Confirm the target context and Argo CD project permissions.
2. Register the Application from the repository root:

   ```sh
   kubectl apply -f bootstrap-apps/e3-longhorn-app.yaml
   ```

3. Review the Argo CD desired manifests and diff, then manually sync `longhorn`
   in Argo CD. The chart's pre-upgrade job is disabled as required for Argo CD;
   this does not replace upgrade checks. Automatic sync and pruning are not
   enabled.
4. Verify the installation and disk placement:

   ```sh
   kubectl -n longhorn-system get pods
   kubectl -n longhorn-system get nodes.longhorn.io
   kubectl get storageclass
   kubectl -n longhorn-system port-forward svc/longhorn-frontend 8080:80
   ```

   Open `http://localhost:8080` locally, or use the HTTPS route from a trusted
   network. In **Node**, confirm only the intended three nodes have a
   schedulable `/mnt/longhorn` disk and that all disks are healthy. The
   Kubernetes label does not continuously reconcile existing disks.
   Verify the route using the CA that issued the selected certificate,
   substituting the CA certificate path and verified ingress VIP:

   ```sh
   curl --cacert /path/to/ca.crt \
     --resolve '<hostname>:443:<ingress-vip>' \
     -I https://<hostname>/
   ```

   Omit `--cacert` if the issuing CA is already trusted by the host.
   Confirm the UI is reachable from the trusted network and blocked from
   untrusted networks.
5. Before migrating workloads, create a disposable PVC explicitly using
   `storageClassName: longhorn` and mount it in a test pod. Write data, restart
   or reschedule the pod, and verify the data and three healthy replicas in the
   UI. Delete only the test pod and claim after checking the result; the class
   uses the chart's `Delete` reclaim policy. Stop and investigate if
   provisioning, attachment, or replica placement fails.

## Capacity and operations

Three 250 GB disks with three replicas provide at most roughly 250 GB of
logical data before filesystem usage, Longhorn reservations, snapshots, and
other overhead. Actual schedulable capacity can be lower; check the UI rather
than treating this as a guarantee. A replica is not a backup: configure an
independent backup target, schedule backups, and test restores before storing
important data. Plan node maintenance one at a time, wait for healthy replicas
between nodes, and monitor disk space and volume health. Do not delete the
Application, namespace, Longhorn resources, or PVCs as a rollback without
first safeguarding data and reviewing upstream uninstall instructions.
