Notes on dotfiles in general and tweaks specific to [[Omarchy]].
Notes on dotfiles in general and tweaks specific to [[Omarchy]]; my dotfiles repository is private:
[github.com/dubinsky/dotfiles](https://github.com/dubinsky/dotfiles).
The link opens when I am logged in to GitHub.

* TOC
* {:toc}
## Motivation

Around year 2000, I heard, saw, and - I vaguely recall - used myself a bare repository approach to store my
configuration files.
Since I change my desktop computer only every 6-7 years on the average, it did not make sense to formalize it.

Now that I use [[Omarchy]] on both my [[Framework Laptop 13]] and [[Desktop 2024]], maybe it is time to try again ;)

## Approach

The options I see are:

- [GNU stow](https://www.gnu.org/software/stow/): although recommended in the Omarchy Manual, its symlink-based approach
  does not appeal to me;
- bare GIT repository: there are many [guides](https://www.atlassian.com/git/tutorials/dotfiles), but I'd like something
  that helps with creating and maintaining the dotfiles repository;
- [yadm](https://yadm.io/) seems to be a thin enough wrapper around a GIT repository which does help with routine tasks;
- [chezmoi](https://www.chezmoi.io/) gets a lot of praise for better templating than `yadm`, but since I don't even
  understand what templating is, let alone need it, I am going to go with `yadm` for now :)

`yadm` arranges for the home directory to be the work tree of the dotfiles repository stored in
`.local/share/yadm/repo.git`.

| What | Where |
|---|---|
| Git directory | `~/.local/share/yadm/repo.git` |
| Work tree | `$HOME` (`/home/dub`) |
| Remote `origin` | `git@github.com:dubinsky/dotfiles.git` |
| Branch | `master` |
| Bootstrap | `~/.config/yadm/bootstrap` (runs `bootstrap.d/*`) |

There is **no** `~/.git`.
`$HOME` is not a Git repository.

Only a small explicit set is tracked (~60–70 files: shell, Hypr/Omarchy, yadm bootstrap, a few `.grok/skills`, rclone
helpers) — not the whole home directory.

`status.showUntrackedFiles = no`, so `yadm status` hides untracked files; `yadm ls-files` shows what is actually in the
repo.

## Installation

To install `yadm` on `Omarchy`:

```shell
$ sudo pacman -S yadm
$ yadm init
$ yadm remote add origin "git@github.com:dubinsky/dotfiles.git"
$ yadm add <file>
$ yadm commit -m "<message>"
$ yadm push
```

## Bootstrap

After checkout, `yadm` [runs](https://yadm.io/docs/bootstrap) `.config/yadm/bootstrap` executable; it can also be run
explicitly with

```shell
$ yadm bootstrap
```

I use a script at `.config/yadm/bootstrap`, copied from the `yadm` manual, which runs all the executables in
`.config/yadm/bootstrap.d/`.

AUR packages that `bootstrap.d` installs:

- `zotero-bin` — official Zotero Linux tarball.
  Do not use AUR `zotero`; it compiles from git/npm.
- `google-cloud-cli`, `oscar`, `jetbrains-toolbox`, `chirp-next`, `sdrpp-git`, `sdrsharp`

FreeCAD is official `freecad` plus `python-shapely`.
IfcOpenShell is not installed.

Grok Build (`grok`) is installed by `bootstrap.d/grok.sh`.
That script runs the unified installer at `https://x.ai/cli/unified/install.sh`, which is the 2.x CLI.
`~/.grok/config.toml` selects the `unified` channel, so later updates are `grok update`.
It is not a mise tool, not the npm package `npm:@xai-official/grok`, and not Grok Bot.
Grok Bot is not part of bootstrap.

Do not install the CLI from the Omarchy menu **Install → AI → CLI → Grok Build**.
That row installs the pacman package `grok-cli`, which puts a 1.0 binary at `/usr/bin/grok`.
Omarchy installed that package on 2026-12-07 while retiring its mise copy of the CLI.
It was removed on 2026-12-08.
The migration that installed it has already run, so `omarchy update` does not put the package back.
Choosing the menu row does.
**Install → Editor → Grok Build** is the desktop app (`cursor-bin`), not this CLI.

House skills live in `~/.grok/skills/` and are tracked in this dotfiles repo:

- `proxmox`
- `home-assistant`
- `frigate`
- `unifi`
- `house-notes`

`prose-pretty-print` and `release` are in the same directory.
They are not house skills.
A skill reads the public note for the setup.
Addresses and inventory are in the private repository `dubinsky/homelab`, checked out at `~/Podval/homelab`.
That repository is not a vault.
See [[Obsidian]].

## Readme

There are [ways](https://github.com/yadm-dev/yadm/issues/93) to add README to the `yadm` repository without polluting
the home directory: use `sparse checkout` or put `README` under `.github`.

My README is the note you are reading ;)

## Secrets

Traveling secrets (HA/UniFi API tokens, and the like) go through [`yadm encrypt`](https://yadm.io/docs/encryption), not
plaintext in the repo.

| What | Where |
|---|---|
| Patterns | `~/.config/yadm/encrypt` |
| Ciphertext | `~/.local/share/yadm/archive` (tracked) |
| Recipient | [[YubiKey]] OpenPGP `049DC4EF6FB97468` and `5643F2497D805A8B` (`yadm.gpg-recipient`) |
| Public key | `~/.config/yadm/yubikey-openpgp.asc` and `~/.config/yadm/yubikey-5nfc-openpgp.asc` |

Private material is **only** on the 5C and the 5 NFC.
The serial is not in these notes.
Decrypt needs the card, the User PIN, and a touch (`uif` decrypt=on).
The PIN is not written in these notes.
Encrypt uses the public key (no tap).

After changing a secret:

```shell
$ yadm encrypt && yadm add ~/.local/share/yadm/archive && yadm commit
```

On a new machine: import the `.asc` (bootstrap does this), then `yadm decrypt`.
Do not `yadm add` the matched plaintext files.

`.zotero/**/prefs.js` is in the repo exclude — API keys leaked there once.

Other approaches I considered and did not use:

- [git-crypt](https://github.com/AGWA/git-crypt)
- [transcrypt](https://github.com/elasticdog/transcrypt)
- [git-secret](https://github.com/sobolevn/git-secret)
- [SOPS](https://github.com/getsops/sops)

`yadm` supports `transcrypt` and `git-crypt` directly.

## Private repository

[yadm](https://yadm.io/docs/encryption) recommends a private repository when keeping confidential files, even though
they are encrypted.
The pattern file has to be committed so a new machine knows what to decrypt, and it lists every secret path.
The ciphertext archive is committed next to it.
The [[YubiKey]] is what protects the values: decrypt needs the card, the OpenPGP User PIN, and a touch.
A private repository is the additional boundary.
The pattern list and the archive are not on an anonymous clone, and a plaintext file added by mistake is not
world-readable.
History that was pushed while the repository was public stays on GitHub.
Making the repository private does not retract it.

## Clone

The repository is private, so clone over SSH.
On a new machine, load the FIDO key (`ssh-add -K`, then tap the [[YubiKey]]) and run:

```shell
$ yadm clone --bootstrap git@github.com:dubinsky/dotfiles.git
```

yadm does not change pre-existing files; they can be overwritten with

```shell
$ yadm checkout <file>
```

## Manual Tweaks

### IntelliJ IDEA

Enable native Wayland support: in `Help | Edit custom VM options` add

```
-Dawt.toolkit.name=WLToolkit
```

(see JetBrains
[support ticket](https://youtrack.jetbrains.com/articles/SUPPORT-A-1166/Linux-how-to-turn-on-off-native-Wayland-mode))

- to increase font size of both the user interface that the editor, set:
  * `Settings | Editor | Font | Size` to 22
  * `Settings | Appearance & Behavior | Appearance | Use custom font`  and `Size` to 22
  * `Setting | Tools | Terminal | Font Settings | Size` to 22

### Obsidian

- open the vault in `Podval/dub.podval.org`
- change Omarchy theme (this makes Omarchy theme available in Obsidian)
- set theme to `Omarchy` so that Obsidian follows Omarchy theme changes
- enable community plugins
- to increase font size of both the user interface that the editor, set:
  * `Settings | Appearance | Advanced | Zoom level` to 150% and
  * `Settings | Appearance | Font size` to 16
- **CLI / `user-flags.conf`:** Omarchy ships `~/.config/obsidian/user-flags.conf` with `-disable-gpu` (single dash).
  Arch's `/usr/bin/obsidian` appends those flags after `app.asar`, and Obsidian CLI (1.12+) treats single-dash tokens as
  commands (`Command "-disable-gpu" not found`) while stripping unknown `--switches`.
  Keep `--disable-gpu` (double dash).
  After `omarchy update`, or after `omarchy refresh config obsidian/user-flags.conf`, check that the file was not
  restored from `/usr/share/omarchy/config/obsidian/user-flags.conf`.

### Zotero

- bootstrap installs AUR [`zotero-bin`](https://aur.archlinux.org/packages/zotero-bin) (official binaries), not source
  `zotero`
- install [ZotMoove](https://github.com/wileyyugioh/zotmoov) plugin
- install [Better BibTex](https://retorque.re/zotero-better-bibtex/) plugin

### Chromium

- TODO what theme should I use to be able to change font size?
