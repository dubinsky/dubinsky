---
tags:
  - sysadmin
---
[Gramps Web](https://www.grampsweb.org/) is the genealogy app.
It runs on its own [[ProxMox]] container, LXC 108 `gramps`.
SSH is root with the [[YubiKey]] key.

## Guest

Debian 13, unprivileged, `onboot: 1`, tag `genealogy`, with `nesting`, `keyctl`, and `/dev/net/tun` so Tailscale can
open its tunnel.
2 cores, 4G RAM, 20G disk on `local-lvm`.
The address is `192.168.1.239/24`, outside the [[UniFi]] DHCP pool `.100-.199`, so there is no fixed-IP reservation.

ID 108 and `.239` were reused after the old cloud-infrastructure container was destroyed on 2026-11-18.
See [[Cloud Infrastructure]] and [[ProxMox]].

## Stack

Docker Compose in `/opt/gramps` runs the Gramps Web image and Valkey (Redis) for Celery.
`.env` (mode 600) holds the secret key.
The secret is not in these notes.
The tree name is `Dubinsky`.
Exact versions and the config copies are in the private repository `dubinsky/homelab` (`gramps.md`, `gramps/`,
`pve/lxc/108.conf`).

## Access

Since 2026-11-30 the LAN URL is plain HTTP: http://192.168.1.239.
Port 5000 is still published for old bookmarks and the Genealogy bot's SSH tunnel.
Travel is https://gramps.tailc87f26.ts.net, via `tailscale serve`, tailnet only.
`tailscale serve` still proxies to 127.0.0.1:5000.
The node uses `--accept-dns=false`.
Leave Tailscale Funnel off.
Funnel would publish that URL on the public internet.
The tree has data on living people, so this is not public.

The Grok bot's admin path is `ssh gramps`: `root@192.168.1.239`, with `ProxyJump pve`.
See [[Grok Bot Access]].

## Users

`dub` is admin (Leonid).
`genealogy` is an editor, used by the Genealogy Grok bot.
Editors cannot import, so imports are done with the Gramps CLI in the container.
Passwords are not in these notes.

No email is configured.
Root in the container can reset passwords.

## Backups

`gramps-export.timer` fires nightly at 21:45.
It exports Gramps XML and the users database to `/srv/gramps-backups` and keeps 14.
That path is a host bind mount of `/mnt/data/apps/gramps/backups`.
Media files are not backed up yet.
The bind mount means `pct snapshot` does not work.
No vzdump.

## Import

Imported 2026-11-29 from a MyHeritage GEDCOM: 191 people and 67 families.
2 alternate names, about 30 census/draft citation lines, and the 28 media files did not come through.
