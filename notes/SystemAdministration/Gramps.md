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
On the Internet it is https://gramps.podval.org, since 2026-12-05.
The tree has data on living people.
See [[#Internet access]].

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

## Desktop Gramps

Desktop Gramps can edit the same tree.
Do not open the SQLite file in the container.
The web app and Celery keep that file open, and a second writer can corrupt it.
The file is a Docker volume, not a host mount.

The way in is the third-party addon [GrampsWebApiDb](https://gramps-project.org/wiki/index.php/Addon:GrampsWebApiDb)
(beta).
It needs desktop Gramps 6.0, the same major line as the server.
Install it from Edit → Addon Manager, then Tools → Utilities → Generate Gramps Web API key.
The server URL is `https://gramps.tailc87f26.ts.net/api`, with the `dub` account.
Name the family tree `dub@gramps.tailc87f26.ts.net`.
The addon keeps a local SQLite copy and sends each edit to the server as you make it.
The browser sees those edits, and the desktop picks up edits made in the browser.
The key is a refresh token with the full rights of that account.
Treat it as a password.
The LAN address works too, but the key would travel in clear text.

A one-way copy is the other option.
Import a nightly Gramps XML export from [[#Backups]] into a local tree.
Edits stay on that copy until you export them and import them back with the web containers stopped.

Desktop Gramps is the place for work the web app does not expose.
Preferences → Genealogical Symbols can replace the death mark.
The web app only switches the whole set between the dagger (`†`) and `d.`.
After the MyHeritage import, the desktop tools are the duplicate finder, merge, Verify the Data, and Check and Repair
Database.
Reports and books, bulk editing, the clipboard, custom filters, and name and date formats are there too.
So is most of the addon set.
For looking people up, the web app is enough.

## Import

Imported 2026-11-29 from a MyHeritage GEDCOM: 191 people and 67 families.
2 alternate names, about 30 census/draft citation lines, and the 28 media files did not come through.

## Internet access

Since 2026-12-05 the public URL is https://gramps.podval.org.
I verified that path end to end on 2026-12-06.
On the LAN it is http://192.168.1.239.
On the tailnet it is https://gramps.tailc87f26.ts.net, via `tailscale serve` to `127.0.0.1:5000`.
Funnel is off.
That is deliberate.
The tree holds data on living people.
The house rule is in [[Tailscale]].

### Tailscale Funnel

`tailscale funnel` on this node would publish https://gramps.tailc87f26.ts.net to the whole Internet.
The certificate would be valid.
The router would not change.

That is the wrong gate for this tree.
Funnel has no auth layer in front, so the only gate would be the Gramps login.
It is against the house rule.
The name would put the tailnet's `ts.net` name on the public Internet.
Traffic goes through Tailscale's relay, and that path has bandwidth limits.
Funnel only serves ports 443, 8443, and 10000.
There is no WAF and no rate limiting.

### Cloudflare Tunnel

`podval-infra` publishes this app at `gramps.podval.org`.
The tunnel is named `gramps`.
It is remotely managed.
Pulumi in `podval-infra` defines it.
It was applied on 2026-12-05.
`cloudflared` runs on this guest as `cloudflared-gramps.service` and dials out.
The package comes from Cloudflare's apt repository.
The unit reads the connector token from a root-only file with `--token-file`.
It holds 4 connections to two nearby Cloudflare edge locations, for redundancy.
On 2026-12-06 those were `bos01`, `bos03`, `ewr15`, and `ewr16` (Boston and Newark).
Those names are Cloudflare data centers.
It forwards to `127.0.0.1:5000`.
No new port opens on the router.
Cloudflare Access is the edge gate.
Only an allow-listed Google account reaches this guest.
Sign-in is Google only, and the browser is sent straight to Google.
The allow list is the inline policy `allow-emails` on the Access application.
It starts with me.
The Access application session in code is 24 hours.
The Zero Trust organization has its own session length.
Gramps has a third, in its own config.
A stranger does not reach Gramps.
See [[Pulumi]] and [[Cloud Infrastructure]].

Cloudflare terminates TLS.
The service depends on Cloudflare.
The Google OAuth clients are created once in the console.
See [[Pulumi#Google OAuth clients]].

### Gramps Web sign-in

Gramps then does its own Google OIDC, which is how a Google account becomes a Gramps user.
OIDC is on.
`GRAMPSWEB_BASE_URL` is https://gramps.podval.org.
Self-registration is off.
Local password login stays.
The `genealogy` editor, used by the Genealogy Grok bot, needs it.
There is no group or role mapping.
Passwords are not in these notes.

Google sign-in in Gramps works only on the public URL.
The LAN and tailnet URLs keep working with password login.

### Adding a relative

Add their Google email to the Access allow list in Pulumi.
They sign in with Google twice: Cloudflare, then Gramps.
Gramps creates a disabled account `google_<email>`.
An owner activates it in Settings → Administration → Manage users.
The role is read-only.

My own Google login creates a separate account, unless I first link Google to my local account under User Settings → Linked sign-in methods.

### Verdict

Tunnel plus Access is the gate for this tree.
Funnel stays off.
See [[Tailscale]].
