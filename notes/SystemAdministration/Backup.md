---
tags:
  - sysadmin
---
Backup (stub, to be fleshed out).

## Problem

The [[ProxMox]] homelab (Newton, MA) has no backups.
There is no vzdump storage and no Proxmox Backup Server storage.
There is no off-host copy of the host OS, the VM and LXC disks, or the configs.
`/mnt/data` is about 1.1 TB used, btrfs RAID1 on two 4 TB disks.
That layout covers one disk failing.
Deletion, corruption, a bad update, theft, and fire still lose the data.
Config copies live in the private repository `dubinsky/homelab` (manual; see its `configs.md`).
The host does not sync to Google Drive.
As of 2026-12-03 there is no rclone and no sync timer.
Which photos and documents reach Drive from other devices is not documented.

## What needs protecting

Rough sizes from 2026-12-03.

Irreplaceable:

- Pictures, 547 GB
- OpenTorah, 22 GB
- old-gatekeeper (a copy of the old home folder, prints, and old MySQL), about 61 GB
- app data under `/mnt/data/apps`, 229 GB (needs a closer look)
- VM and LXC disks and configs: [[Home Assistant]], [[Frigate]] settings, [[UniFi]] OS Server, [[eScriptorium]], [[Gramps]]

Probably replaceable: Music 30 GB, Books 13 GB, Audio 49 GB.

[[Frigate]] recordings are not worth backing up.

Videos, 157 GB: to decide.

## Possible solutions

Options only.

1. A local backup drive, 4 TB or larger, USB or in one of the free SATA ports (ata6 to ata8),
   for vzdump of the guests plus a copy of the important data.
2. An off-site encrypted copy with restic or rclone to a backup storage service such as Backblaze B2
   (roughly 6 USD per TB per month; check current pricing), so Leonid holds the keys.
3. Google One 2 TB (roughly 10 USD per month; check current pricing) is enough in size.
   It is a poor fit for bulk server backups.
4. A second Proxmox Backup Server, or another machine on the LAN.
5. The idle old 2 TB disks `sda` and `sdb` are not suitable (old, and `sdb` is failing).

The 500 GB `sde` is an unused old backup disk.

## Open questions

What exactly goes off-site.
What the budget is.
Which guests are backed up, and how often.
How restores get tested.

## Related

The old mirror disks are in [[ProxMox#RAID File Store]].
