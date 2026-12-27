# Prepare storage for Longhorn

This runbook prepares one approximately 250 GiB filesystem on each of
`gpuserver01`, `intelnuc01`, and `worker01`, mounted at `/mnt/longhorn`.
Longhorn's V1 data engine can then use these as filesystem-type disks.
Run the commands manually on the named hosts.

The captured [lsblk output](../raw-specs/lsblk.output) is only a starting
point. Device names, free space, and existing usage must be checked on the
live hosts. The requested 250G is interpreted here as **250 GiB** per node.

> **Warning:** Partitioning, creating LVM volumes, and formatting can destroy
> data. Back up important data first. Never format a whole OS disk, remove an
> existing partition, or reuse an existing volume without confirming its
> contents and owner. If any output differs from this guide, stop and
> investigate before changing anything.

## 1. Inspect each host

SSH to each named host separately and run:

```bash
hostname -f
lsblk -o NAME,PATH,SIZE,TYPE,FSTYPE,UUID,MOUNTPOINTS
sudo pvs -o pv_name,vg_name,pv_size,pv_free
sudo vgs -o vg_name,vg_size,vg_free
sudo lvs -a -o vg_name,lv_name,lv_size,lv_attr,devices
findmnt /mnt/longhorn
```

`findmnt` may report no matching mount if the directory is not yet mounted.
Confirm the host name and identify the physical disk by size, model, and
serial number, not just its device name:

```bash
lsblk -d -o NAME,PATH,SIZE,MODEL,SERIAL
```

The snapshot suggests:

| Host | Candidate | Important existing data |
| --- | --- | --- |
| gpuserver01 | `/dev/nvme0n1` | OS, boot, log, and `/opt` partitions |
| worker01 | `/dev/nvme0n1` | OS and boot partitions |
| intelnuc01 | `/dev/sda` | Previously used for LVM; the latest checks found no recognized signatures |

Confirm these identities on the live systems. If `/mnt/longhorn` is already
mounted or contains data, stop and inspect it rather than mounting over it.
Do not remove or reformat any existing volume.

## 2. Prepare a device on each host

Use the appropriate section below, then continue with the common steps.
Record the resulting device path as **DEVICE** for that host. `DEVICE` is a
placeholder in this document, not a command or shell variable.

### gpuserver01 and worker01: new partition

**gpuserver01:** A 250 GiB `/dev/nvme0n1p6` partition was already reported.
Verify it with the commands below; do not create it again.

**worker01:** After confirming the candidate disk, inspect the existing
partition table and contiguous free space:

```bash
sudo parted /dev/nvme0n1 unit MiB print free
```

Proceed only if the table is GPT and contains a verified free region of at
least **256,000 MiB plus alignment space**. Do not create a new partition
table. If a Longhorn partition already exists, verify and reuse it instead.

Choose a whole-MiB start within the verified free region, rounding up from
its start if needed. Replace `<START_MIB>` below with that number, without
the unit. Run these commands in the same shell on the host being prepared:

```bash
START_MIB=<START_MIB>
END_MIB=$((START_MIB + 256000))
printf 'Proposed partition: %s MiB to %s MiB\n' "$START_MIB" "$END_MIB"
```

Compare both numbers against the `print free` output. The entire proposed
range must lie inside the same free region, with at least 1 MiB beyond the
proposed end for alignment. Stop if it does not. Recheck the host, disk, and
range before running:

```bash
sudo parted -a optimal /dev/nvme0n1 unit MiB mkpart longhorn ext4 "${START_MIB}MiB" "${END_MIB}MiB"
```

`parted` writes immediately. Stop on any warning; do not accept an unreviewed
fix. The `ext4` argument sets the partition type, not a filesystem. Review:

```bash
sudo parted /dev/nvme0n1 unit MiB print free
```

Verify the new partition is approximately 250 GiB, lies in the intended
region, and existing partitions remain unchanged. Note its partition number
and check alignment, replacing `<NUMBER>` with that number:

```bash
sudo parted /dev/nvme0n1 align-check optimal <NUMBER>
```

Stop if alignment fails, the kernel cannot reread the table, or the new
partition is not visible. Otherwise, identify it using:

```bash
lsblk -o NAME,PATH,SIZE,TYPE,FSTYPE,UUID,MOUNTPOINTS /dev/nvme0n1
```

Record its actual path as **DEVICE**. Do not assume the partition number is
the same on both hosts.

### intelnuc01: initialize the cleared disk

The previous `data` LVM volumes were reported as intentionally cleared.
Confirm `/dev/sda` is still the intended 931.5 GiB disk and check it again:

```bash
lsblk -o NAME,PATH,SIZE,TYPE,FSTYPE,MOUNTPOINTS /dev/sda
sudo wipefs -n /dev/sda
sudo pvs -a
sudo parted /dev/sda print
```

The last command reports an unrecognized disk label if no partition table
exists. **Stop if the disk has a partition table, signatures, or data you
need.** Lack of signatures does not prove a disk has no recoverable data.
If the Longhorn partition was already created, verify it instead of repeating
the commands below.

Only for the confirmed cleared disk with no partition table, initialize GPT
and create a 250 GiB partition. **`mklabel` writes to the disk and can
destroy access to existing data.**

```bash
sudo parted /dev/sda mklabel gpt
sudo parted -a optimal /dev/sda unit MiB mkpart longhorn ext4 1MiB 256001MiB
```

Verify the partition, alignment, and remaining free space:

```bash
sudo parted /dev/sda unit GiB print free
sudo parted /dev/sda align-check optimal 1
lsblk -o NAME,PATH,SIZE,TYPE,FSTYPE,MOUNTPOINTS /dev/sda
```

The expected **DEVICE** is `/dev/sda1`, approximately 250 GiB. Stop if the
result differs, alignment fails, or the partition is not visible. The `ext4`
argument does not format it.

## 3. Check and format only a new, empty device

Perform this section on each host for its newly created partition or LV.
Replace `<DEVICE>` with the verified path from section 2; do not run the
placeholder literally.

```bash
sudo lsblk -f <DEVICE>
sudo wipefs -n <DEVICE>
sudo blkid -p <DEVICE>
```

`blkid` can return a nonzero status when no signature is detected. Confirm
that the device is the newly created ~250 GiB device, has no mounts, and has
no existing filesystem, LVM, RAID, or other signatures. A lack of signatures
alone does not prove that old data is safe to overwrite. If anything is
unexpected, stop.

Only for a verified **new, empty** device:

```bash
sudo mkfs.ext4 <DEVICE>
```

**Skip `mkfs.ext4` entirely** when reusing an existing filesystem. Formatting
would erase it. Do not run these commands against `/dev/nvme0n1` or `/dev/sda`
themselves.

## 4. Mount persistently

On each host, obtain the filesystem UUID and confirm its filesystem type:

```bash
sudo blkid <DEVICE>
sudo mkdir -p /mnt/longhorn
```

Confirm `/mnt/longhorn` is not already mounted and contains no files that
would be hidden. Add exactly one entry to `/etc/fstab`, replacing the UUID
with the one from `blkid`. Use the actual filesystem type (`ext4` for a newly
formatted device; `xfs` if intentionally reusing an existing XFS filesystem).
Do not duplicate an existing entry.

```fstab
UUID=<filesystem-uuid> /mnt/longhorn ext4 defaults 0 2
```

For XFS, use `xfs defaults 0 0` instead. Review `/etc/fstab` for mistakes,
then verify and mount the new entry:

```bash
sudo findmnt --verify --verbose
sudo systemctl daemon-reload
sudo mount /mnt/longhorn
findmnt -M /mnt/longhorn -o TARGET,SOURCE,FSTYPE,UUID
df -hT /mnt/longhorn
```

Confirm the UUID matches the intended device and capacity is approximately
250 GiB. If verification or mounting fails, stop and fix the issue before
continuing. A bad required `fstab` entry can interrupt boot; this entry does
not use `nofail`.

Before adding the disk to Longhorn, verify it remounts correctly after a
planned reboot. Check the exact mount with `findmnt -M /mnt/longhorn` and
confirm its UUID again. Do not enable Longhorn scheduling on a node if this
mount is absent: otherwise the directory could resolve to the root filesystem.
Monitor the mount after deployment and ensure it is present before Longhorn
starts using the node after future reboots.

## 5. Register with Longhorn

This step assumes Longhorn is already installed. If it is not, first choose a
Longhorn version compatible with the cluster and follow its installation and
node prerequisite documentation. This runbook does not install Longhorn.

1. In the Longhorn UI, open **Node**, choose each of the three nodes, and
   select **Edit Disks**.
2. Add a **filesystem** disk at `/mnt/longhorn` on each node. Enable
   scheduling only after verifying the correct mount on that node.
3. Check that each new disk is healthy and shows approximately 250 GiB total.
   If a node is absent, investigate its Kubernetes and Longhorn readiness.
4. Check existing Longhorn disks before changing them. If the default
   `/var/lib/longhorn` disk has no replicas, disable its scheduling so new
   replicas use the dedicated disks. If it already contains replicas, plan a
   separate migration; do not delete its data.
5. Configure the intended StorageClass or volumes for **two replicas** on
   separate nodes. Check node-level anti-affinity and verify replica placement
   in the UI. Do not rely on two replicas located on the same host.
6. Create a small test PVC using that StorageClass, write and read test data
   from a pod, and confirm two healthy replicas on different nodes. Follow
   your normal cleanup process for the test resources.

250 GiB per node is raw filesystem capacity, not guaranteed PVC capacity.
Filesystem overhead, Longhorn's free-space thresholds, snapshots, replica
placement, and rebuilds all reduce usable capacity. Replication is not a
backup; configure and test independent backups separately.

References: [Longhorn filesystem disks](https://longhorn.io/docs/latest/nodes-and-volumes/nodes/multidisk/),
[installation requirements](https://longhorn.io/docs/latest/deploy/install/),
and [replica scheduling](https://longhorn.io/docs/latest/nodes-and-volumes/nodes/scheduling/).
