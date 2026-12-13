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
- VM and LXC disks and configs: [[Home Assistant]], [[Frigate]] settings, [[UniFi]] OS Server, [[eScriptorium]],
  [[Gramps]]

Probably replaceable: Music 30 GB, Books 13 GB, Audio 49 GB.

[[Frigate]] recordings are not worth backing up.

Videos, 157 GB: to decide.

## Possible solutions

Options only.

1. A local backup drive, 4 TB or larger, USB or in one of the free SATA ports (ata6 to ata8), for vzdump of the guests
   plus a copy of the important data.
2. An off-site encrypted copy.
   The client is restic, Kopia, or rclone, and the keys stay here.
   The target is Backblaze B2 or Google Cloud Storage.
   The pairing is in the next section.
3. Google One 2 TB (roughly 10 USD per month; check current pricing) is enough in size.
   It is a different product from Cloud Storage Archive, and it is a poor fit for bulk server backups.
4. A second Proxmox Backup Server, or another machine on the LAN.
5. The idle old 2 TB disks `sda` and `sdb` are not suitable (old, and `sdb` is failing).

The 500 GB `sde` is an unused old backup disk.

## Off-site copy

Looked at on 2026-12-13, against option 2.

Kopia is the same kind of client as restic: one binary, client-side encryption, deduplication, a native Google Cloud
Storage backend, and repository policies.
rclone is the client for a plain file copy.
The keys stay here in every case.

Backblaze B2 is about 6 USD per TB per month.
Google Cloud Storage is the other target, and it is already in use ([[Cloud Infrastructure]]).
Archive, its cold class, is on the order of 1.20 USD per TB per month in a US region.
Reads return in milliseconds.
The minimum storage duration is 365 days, and reading data back is about 0.05 USD per GiB.
Replacing or deleting an object early still bills the rest of that year.
Check the current price sheet before budgeting.

Use Archive for an rclone copy of the pictures and the other cold trees, and leave those objects alone.
Use Coldline when the client is Kopia or restic.
Coldline has a 90-day minimum, a higher storage price, and cheaper reads.
Kopia and restic maintenance rewrites packs, and a rewrite inside Archive's 365-day minimum is billed as an early
deletion.

A restore comes from the local disk.
The off-site copy is for when that disk is gone.

## Open questions

What exactly goes off-site.
What the budget is.
Which guests are backed up, and how often.
How restores get tested.

## Related

The old mirror disks are in [[ProxMox#RAID File Store]].
