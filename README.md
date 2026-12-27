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