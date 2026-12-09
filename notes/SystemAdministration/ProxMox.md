---
tags:
  - sysadmin
---
Standalone Proxmox node.
Public house notes are here.
Exact versions and config copies are in the private repository `dubinsky/homelab`.

PVE storage: `local` (dir `/var/lib/vz`, ISO/backup) and `local-lvm` (thin pool `pve/data` on the boot NVMe).
Host iGPU stays on the hypervisor (not passed to the Frigate VM) until [[Frigate]] § iGPU passthrough is started.
Do not start that.
Leave old kernels installed.
Do not `apt autoremove`.

## Guests

One VM for [[Home Assistant]] OS (`ssh ha`): 4G RAM, 2 cores, 32G disk.
One VM for [[Frigate]] (Proxmox name `frigate`, guest hostname `frigate`, `ssh frigate`): 4G RAM, 4 cores, 100G disk.
Not 32G.
An LXC for [[UniFi]] OS: privileged, 2 cores, 4G RAM, 20G disk.
An LXC for Tailscale (106, `homelab-tailscale`): unprivileged, 1G RAM, 1 core, 4G disk.
An LXC for [[eScriptorium]]: unprivileged, 8 cores, 32G RAM, 512M swap, 32G disk.
An LXC for [[Gramps]] (108, `gramps`, `192.168.1.239`): unprivileged, 2 cores, 4G RAM, 20G disk.
All guests: `onboot: 1`, on the LAN bridge.

The Tailscale and eScriptorium containers are unprivileged, with nesting.
The UniFi OS container is privileged (nesting only).
Checked 2026-11-18.
The Tailscale and eScriptorium containers also have `keyctl=1` and `/dev/net/tun`, so Tailscale can open its tunnel.
[[Gramps]] is unprivileged, with nesting, `keyctl=1`, and `/dev/net/tun`.

The dynamic-DNS container (LXC 103) ran for a while and was never used.
It was destroyed 2026-11-18, in favour of Tailscale.
The Cloudflare Tunnel container (LXC 104) and the cloud-infrastructure container were destroyed.
Do not recreate them.
Do not make a new guest to hold Pulumi write keys, including a guest with no account for Grok Bot.
Root on this host can enter any guest.
See [[Cloud Infrastructure]].
The [[Gramps]] tunnel runs `cloudflared` on the Gramps guest, as `cloudflared-gramps.service`.
It was applied on 2026-12-05.
I verified it end to end on 2026-12-06.
ID 108 is reused for [[Gramps]].
See [[Domains]] and [[Cloud Infrastructure]].

Remote access is the Tailscale container.
It does not run Grok, is not an exit node, and does not use Tailscale SSH.
It still advertises a subnet route, and that route is what my own machines use when they are off the LAN.
The desktop does not accept it.
An assistant does not get the LAN through that route.
Assistant access is [[Grok Bot Access]].
See [[Tailscale]].

Snapshots taken 2026-11-11 are no longer on the host (checked 2026-11-18).
eScriptorium cannot `pct snapshot` because of the bind mounts (facsimiles read-only, work dir read-write). [[Gramps]]
cannot `pct snapshot` because its backup directory is a host bind mount.
Use a file backup on the host for those guests.

On **2026-09-01 12:45 EDT** the host itself came back from an **unclean** stop (no `reboot` in the journal, EFI dirty
bit, journal “uncleanly shut down”, guest ext4 recovery).
No UPS/NUT/IPMI log, no `qmreboot`.
`startall` then started the guests that existed then.
Docker/Frigate fallout: [[Frigate]].

HAOS USB passthrough (do not steal these off the Home Assistant VM):

- Realtek RTL2832U (rtl_433), `0bda:2832`
- Nabu Casa ZBT-2 (Zigbee), `303a:831a`
- Nabu Casa ZWA-2 (Z-Wave), `303a:4001`

The Frigate VM is Debian, timezone **America/New_York**.
**Does not use virtiofs.** **Do not attach it.** It hangs UEFI boot.
Frigate's recordings are NFS from `/mnt/data/apps/frigate` to that VM only.
The guest mounts `/frigate`.

Because the Frigate VM records onto an NFS share served by this host, guests must stop **before** the host's NFS server,
and start after it.
Out of the box nothing orders the two, and at host shutdown `nfs-server` stopped a second before `pve-guests` began
stopping guests.
The VM's `hard` mount then waited forever on a server that was gone, and Proxmox killed the VM at its 180 s timeout on
the 2026-11-15 and 2026-11-22 host reboots.
A `soft` mount would avoid the wait but can silently corrupt the recording being written, and a shorter timeout only
shortens the wait, so the fix is ordering: a systemd drop-in for `pve-guests.service` on the host with
`After=nfs-server.service` (2026-11-23).
Inside the VM, Docker is likewise ordered after the `/frigate` mount (ordering only, no `RequiresMountsFor`, so Docker
still starts if NFS is down at boot).
The exact files are in the inventory.

## Root mail

Postfix on the host relays via Gmail.
`relayhost` is `[smtp.gmail.com]:587`.
SASL and TLS are required.
The login is `dub@podval.org`.
The app password is only in `/etc/postfix/sasl_passwd` (mode 600).
The password is not in these notes.
`/etc/aliases` has `root: dub@podval.org`.
The PVE notification target `mail-to-root` works.
Set up 2026-11-29.
The host has no IPv6, so Postfix logs IPv6-unreachable and then uses IPv4.

## Community Scripts

There is a lot of extremely helpful scripts for installing various things on ProxMox:
https://community-scripts.github.io/ProxmoxVE/scripts.
## Post-install
```shell
# bash -c "$(wget -qLO - https://github.com/community-scripts/ProxmoxVE/raw/main/misc/post-pve-install.sh)"
```
## Dynamic DNS

An LXC (`cloudflare-ddns`) updated a Cloudflare A record for a while.
Nothing used it.
It is gone, in favour of the Tailscale container.
See [[Domains]].
## Running Docker Containers

As recommended, I use a [[Virtual Machines]] to run [[Docker]] containers.

In ProxMox shell, run the [community script](https://community-scripts.github.io/ProxmoxVE/scripts?id=docker-vm):
```shell
$ bash -c "$(wget -qLO - https://github.com/community-scripts/ProxmoxVE/raw/main/vm/docker-vm.sh)"
```

I use this VM to run [[Frigate]].

[[eScriptorium]] and Kraken run in their own LXC.
Do not move that stack onto this VM. [[Gramps]] runs in its own LXC.
Do not move that stack onto this VM.

Passing the host iGPU into that VM for Frigate VAAPI is planned (not done): see [[Frigate]] § iGPU passthrough.
It needs a PVE reboot.
Do not start it until I ask.

TODO in July 2026 suddenly this VM started hanging up on start! - possibly because of the virtfs?

## Terminal

To make arrow keys etc. work when connected to the container over SSH and such, inside the container make the symbolic
link from `/bin/sh` to `/bin/bash`.

## File Store

In ProxMox shell:
```shell
# lvcreate -V1T -T pve/data -n store
# mkfs.ext4 /dev/mapper/pve-store
# mkdir /mnt/store
```
In ProxMox `/etc/fstab`, add:
```fstab
/dev/pve/store /mnt/store ext4 0 1
```
And then mount:
```shell
# mount /mnt/store
```

That LV sat **on the same thin pool as the VMs**.
Filling it could make the pool read-only and stall guests.
Media (Audio, Books, Music, OpenTorah, Pictures, Videos) moved to `/mnt/data`.
On 2026-08-21 the empty filesystem was unmounted, the fstab line dropped, and `pve/store` removed (`lvremove`).
Thin pool `pve/data` dropped from **~50%** to **~3%**.
There is no `/mnt/store` anymore.
Do not recreate it.

## RAID File Store
I added a bunch of hard disks to my ProxMox box and created a BTRFS RAID; this is where I want to store my photographs
and other media.

I perused:
- [Arch Btrfs documentation](https://wiki.archlinux.org/title/Btrfs)
- [ProxMox BTRFS documentation](https://pve.proxmox.com/wiki/BTRFS)
- [Create Btrfs Storage Pool on Proxmox Manually](https://blog.fernvenue.com/archives/create-btrfs-storage-pool-on-proxmox-manually/)

If at some point I decide to add my RAID as storage to ProxMox:
- [Storage](https://pve.proxmox.com/wiki/Storage)
- [Storage: Directory](https://pve.proxmox.com/wiki/Storage:_Directory)
- [Storage: BTRFS](https://pve.proxmox.com/wiki/Storage:_BTRFS)

If needed, get rid of the stale `madm` RAID membership metadata: in ProxMox shell:
```
# wipefs -af /dev/sdc
# wipefs -af /dev/sdd
## reboot for ProxMox to re-read disks metadata
```

In ProxMox shell:
```shell
## make the RAID filesystem
# mkfs.btrfs -draid1 -mraid1 /dev/sdc /dev/sdd -L "Big Data"
## get UUID etc.
# btrfs filesystem show /dev/sdc # or /sdd
## create mountpoint
# mkdir /mnt/data
```
In ProxMox `/etc/fstab`, add:
```
UUID=<UUID> /mnt/data btrfs defaults 0 1
```
And mount:
```
# systemctl daemon-reload
# mount /mnt/data
```

`/mnt/data` is Btrfs RAID1 on `/dev/sdc` and `/dev/sdd`.
Photo/media (including Calibre under `Books/`) and the [[Frigate]] NFS source live there.
`Pictures/originals` uses the gphoto-sync layout `YYYY/MM/DD` (renamed from `YYYY/YYYY-MM/YYYY-MM-DD` on 2026-08-21).

The previous pair of disks still has leftover `md127` superblocks from the old `/mnt/data`.
That was a 2×2 TB RAID1 (`md127` = `sda4`+`sdb4`, mdadm 0.90 metadata, ext4 labelled `/mnt/data`, 836G used, last file
mtime 2020-01).
The array is **stopped** and is not auto-assembled.
`/etc/mdadm/mdadm.conf` ignores it (`AUTO -all`).
Do not start it.
Superblocks not wiped.
`sda` is WDC WD2002FYPS-01U1B1 serial WD-WCAVY2846999 (SATA ata1), healthy.
`sdb` is the same model, serial WD-WCAVY2897319 (ata2), failing (295 pending sectors, 166 offline-uncorrectable, 0
reallocated, 10.8 years power-on) and unused.
It holds no live data.
Unique data from that old mirror (~61 GiB) was copied and checksum-verified 2026-12-03 to `/mnt/data/old-gatekeeper/` on
the live Btrfs: `home/` (nina, dub, sds including `sds.gramps`, markov), `photo/prints/`, `photo/originals/Friends/`,
old `var/` (MySQL), `config/`, and `multimedia/texts/`.
See the private `dubinsky/homelab` inventory for the exact trees.
The old disks have not been wiped.
Since 2026-12-03, `smartd` ignores `sda` and `sdb`.
Daily SMART mail only began when the Gmail root-mail relay started delivering on 2026-11-29.
The disks are still installed.
Removing them is a later planned clean host shutdown (stops all guests), not a replacement of a live array.
Match the serials on the drive labels.
Software cannot tell the bay.
Nothing in fstab references them, so boot is unaffected.

To read the old mirror, never assemble `md127`.
With 0.90 metadata the filesystem starts at offset 0, so use a read-only loop device on `sda4` and mount `ro,noload`.

`sde` (500G) is a separate old unused backup disk.
It is not mounted.
No vzdump/PBS jobs.
`/var/lib/vz/dump` is empty.
Later: scheduled `vzdump` of the Home Assistant VM, the Frigate VM, and the UniFi container (and the small LXCs if
wanted) onto that disk or PBS, not onto `local-lvm` next to the guests.
See [[Backup]].

## Mount

To [mount](https://pve.proxmox.com/wiki/Linux_Container#_bind_mount_points) a directory from the host in an LXC
container:
- in the ProxMox shell:
```shell
$ pct set <container id> -mp0 /path/on/host,mp=/path/in/container
```
For additional mounts use `-mp1` etc.

To [mount](https://woshub.com/proxmox-shared-host-directory/) a directory from the host in a virtual machine (see
[post](https://forum.proxmox.com/threads/proxmox-8-4-virtiofs-virtiofs-shared-host-folder-for-linux-and-or-windows-guest-vms.167435/)):
- in the ProxMox UI `Datacenter | Directory Mappings` add a mapping from name/tag to the path on the host
- in the settings of the virtual machine `Hardware | Virtiofs` pass it in
- in the guest virtual machine, create a mountpoint
- in the guest: `sudo mount -t virtiofs <tag> <mountpoint>`
- in the guest `/etc/fstab`, add: `<tag> <mountpoint> virtiofs defaults,nofail 0 0`
