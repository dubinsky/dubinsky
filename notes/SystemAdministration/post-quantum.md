---
tags:
  - sysadmin
---

Checked 2026-12-03.
This is the house inventory of algorithms that a later quantum computer could break, and of the ones that already have a
hybrid replacement.
Shor's algorithm breaks RSA, DSA, ElGamal, ECDSA, Ed25519, and X25519.
AES-256 and SHA-256 do not fall to it.
No secret values are written here.

## House

| Item | Algorithm | Status | Action |
|---|---|---|---|
| Proxmox sshd | `mlkem768x25519-sha256` first, then NTRU Prime and X25519 | OpenSSH 10.0p2 on Debian 13. The running daemon offers the hybrid. | None. |
| Frigate sshd and Home Assistant sshd | `mlkem768x25519-sha256` | OpenSSH 10.0p2 or newer, checked earlier the same day. | None. |
| UniFi OS sshd (LXC 105) | `mlkem768x25519-sha256` first | OpenSSH 10.0p2 Debian-7+deb13u4, OpenSSL 3.5.9. `ssh -Q kex` includes the hybrid, and `sshd -T` offers it. | None. Reached with `pct exec 105` from Proxmox. |
| Jump host sshd (LXC 106) | `mlkem768x25519-sha256` | OpenSSH 10.0p2 Debian-7+deb13u4. A client session negotiated that group. | None. |
| Tailscale on LXC 107 and LXC 108 | ML-KEM-768 in the WireGuard handshake (Noise `IKhfs`), from Tailscale 1.106.3 | Upgraded from 1.104.7 earlier the same day. | None. |
| Tailscale on LXC 106 | ML-KEM-768 in the WireGuard handshake (Noise `IKhfs`), from Tailscale 1.106.3 | Upgraded from 1.104.7 on 2026-12-03. The node came back online and the advertised route was unchanged. | None. Ran from Proxmox with `pct exec 106`, on an SSH session that does not arrive through this container. |
| Tailscale on Aluminum | 1.104.2 | Older than 1.106.3. | Do not change. |
| Tailscale on the Framework 13 | unknown; last seen 307 days ago | Offline since before 1.106.3 existed (1 Dec 2026). | Do not change. Out of date whenever it next connects. |
| Tailscale on the Pixel 10 | unknown; Android; last seen 36 days ago | Offline since about 28 Oct 2026, before 1.106.3. | Do not change. Out of date. |
| Postfix on Proxmox | TLS 1.2-or-later curves `X25519 X448 prime256v1 secp384r1 secp521r1` | Postfix 3.10.13, `compatibility_level = 2`, OpenSSL 3.5.9. `smtp_tls_security_level = encrypt`. The curve list is the 3.10 default, not a local override. | Do not edit `main.cf`. |
| Gmail submission from Proxmox | `X25519MLKEM768`, `TLS_AES_256_GCM_SHA384` | `openssl s_client -starttls smtp -connect smtp.gmail.com:587 -groups X25519MLKEM768` negotiated the hybrid. Peer certificate is ECDSA P-256. | None for the probe. Postfix itself does not offer that group. |
| Postfix 3.10 versus 3.11 | 3.11 (5 Mar 2026) changes the OpenSSL 3.5 default of `tls_eecdh_auto_curves` so the hybrid is announced with a delayed key share (`?X25519MLKEM768`) | 3.10.13 on Debian 13 does not do that. Naming the hybrid without the delayed share makes the SMTP ClientHello larger than one TCP segment. | Leave the relay on 3.10. The gap is real for stored mail, and the safe fix is Postfix 3.11, which Debian 13 does not ship. No snippet change in homelab. |
| Cloudflare TLS | `X25519MLKEM768` | Already served on the public names. The zone code only sets a TLS 1.2 floor, so a classical handshake is still allowed. | None. |
| DNSSEC | ECDSA P-256, algorithm 13 | On for the Podval, OpenTorah, and CognoMath zones. Cloudflare holds the keys. | None. Shor forges later answers. It does not decrypt old ones. |
| yadm archive in `dubinsky/dotfiles` | OpenPGP algorithm 18, cv25519, to `049DC4EF6FB97468` and `5643F2497D805A8B` | Confirmed from `yadm.gpg-recipient` and from the archive's two encryption packets (subkeys `8BD10C868ABCEFAA` and `797167E5CBC83624`). GnuPG here is 2.4.9. The repository is private. The ciphertext is still exposed to later decryption. | Keep as is. A symmetric `gpg -c` passphrase would drop both cards. An ML-KEM-768 + X25519 subkey needs GnuPG 2.5, and the post-quantum half would live on disk, so the cards alone could not open the archive. |
| Jump-host root login | `sk-ssh-ed25519` for both YubiKeys | The 5 NFC was rejected and the 5C was accepted. The 5 NFC public key is now installed, and a login with only that key succeeded. | Done. Backup of the previous `authorized_keys` is on the container. |
| eScriptorium container root (LXC 107) | `sk-ssh-ed25519` | Had only the 5C. The 5 NFC public key is now installed. | Done. |
| Home Assistant, Frigate, Proxmox, and UniFi root | `sk-ssh-ed25519` for both YubiKeys | Already present. Not modified. | None. |
| Gramps container root (LXC 108) | `ssh-ed25519`, not a YubiKey | Neither YubiKey is authorized. | Left unchanged. |
| Proxmox root | RSA key commented `root@proxmox`, plus the grokbot `ssh-ed25519` key | Both still authorized beside the two YubiKeys. | Leave them. Removing the RSA key is a separate decision. |

## Repositories

Scanned `dubinsky` (a user account), `opentorah`, and `cognomath` on 2026-12-03.
No deploy keys.
No JWT `alg` of our own, no HMAC, and no Java keystore in the trees.
GitHub Actions secrets that exist are bearer tokens (Cloudflare, Gradle Plugin Portal, GCP JSON).
Their values were not read.
Checked again on 2026-12-09.
`opentorah/opentorah` has `GRADLEPLUGINPORTALKEY` and `GRADLEPLUGINPORTALSECRET`, set on 2020-08-19.
No workflow in that repository reads them.
The publish repositories `dubinsky/pulumi`, `dubinsky/xml`, `dubinsky/site-publisher`, `dubinsky/podval-gradle`, and
`dubinsky/scalajs-gradle` have no Actions secrets.
Org-level secret lists were denied to this token.

| Item | Algorithm | Status | Action |
|---|---|---|---|
| Maven Central signatures for the Podval Gradle plugin | OpenPGP DSA-1024, key id `C0525CD6511BCEB1` | `ConventionsPublishPlugin` signs with `signing.useInMemoryPgpKeys`. The published `.asc` uses this DSA key. The cert also has an ElGamal-1024 encrypt subkey and an Ed25519 sign subkey that is not the published signer. | Highest priority to replace. Not rotated here. DSA-1024 is weak now, and Shor breaks it later. |
| OpenTorah Gradle signing key | Ed25519 primary, cv25519 encrypt subkey, no expiry | Used when `podvalCentral=true`. Wrapped with AES-128 and SHA-1. | Shor-vulnerable. Leave it until a replacement cert is chosen. |
| DKIM for `podval.org`, `opentorah.org`, and `cognomath.org` | RSA-2048 (`k=rsa`, selector `google._domainkey`) | Public key is in each infra program. The private key is Google Workspace's. | Rotation is a Workspace change, not a code edit. |
| GCP service-account JSON keys | RSA-2048 PKCS#8 | Long-lived files under each `Keys/` directory. The `grok-bot` JSON is the secret stack output `grokBotKey`, which I write into `Keys/`. Not in git. | Prefer a short-lived federation later. Do not copy the files into a repository. |
| GitHub and house SSH | resident `sk-ssh-ed25519` on both YubiKeys | No on-disk private key. | None. Ed25519 is Shor-vulnerable. The touch requirement is the control that matters today. |
| TLS certificates on the public sites | ECDSA P-256 or RSA-2048 leaves, about 90 days | Key agreement on the probed names was `X25519MLKEM768`. | None. The leaf is classical. The hybrid group covers stored traffic. |

## What was not changed

Tailscale on Aluminum, the Framework, and the Pixel was not upgraded.
Postfix `main.cf` was not edited.
The yadm archive was not re-encrypted.
LXC 106's Tailscale package was upgraded from 1.104.7 to 1.106.3.
`dubinsky/homelab` `configs.md` is unchanged because no copied config file changed.
