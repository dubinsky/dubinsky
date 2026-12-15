The Cloud Infrastructure Grok Bot runs Pulumi for Podval, OpenTorah, and CognoMath on its own computer.
It runs only `pulumi preview`, and `pulumi preview --refresh` for drift checks.
A push to an infra repository's `master` runs `pulumi up --yes`.
I run refresh, import, and state surgery on this desktop, with the `terraform` keys.
Code changes go through pull requests.
Domain and DNS state stays in [[Domains]].
The library stays in [[Pulumi]].

For a while, what Grok Bot does now on its own computer happened in a dedicated container in the homelab.
It was more complex and it was not safer, so it was destroyed.
Do not make another one.
This includes a guest with no account for the bot, and a guest left off the jump host's `permitopen` list.
Grok Bot logs in to the Proxmox host as root, and root there can enter any guest and read its disk.
See [[Grok Bot Access]] and [[ProxMox]].
A laptop session would not use that guest either.
The write keys are in the yadm archive, and the programs are the `pulumi` and infra repositories.
The laptop decrypts the archive with the YubiKey and runs Pulumi itself.

* TOC
{:toc}

## Changes

When I ask the cloud Grok Bot for a change, it has a Cursor cloud agent open a pull request.
The pull request is in the library or an infra repo.
The repos are `dubinsky/podval-infra`, `opentorah/infra`, and `cognomath/infra`.
The library is `dubinsky/pulumi`.
Each commit uses that org's identity.
The name is Leonid Dubinsky.
Podval and the `dubinsky/pulumi` library use `dub@podval.org`.
OpenTorah uses `dub@opentorah.org`.
CognoMath uses `dub@cognomath.org`.
I review and merge.
Merging to an infra repository's `master` runs `pulumi up --yes`.
I publish the library to Maven Central myself.
The other libraries go out the same way, from this desktop.
Publishing a release from GitHub is [[Grok]].
The manual's threat model is in `dubinsky/podval-gradle`.
A library pull request has to merge, and the infra pin has to name that published version, before an infra change that
depends on it.
The bot does not run `pulumi up`.

## Apply

Merging an infra pull request applies it, including while this desktop is off.
The cloud bot shows me `pulumi preview` before I merge.
That is the diff I read.
There is no preview job on the pull request and no approval after the merge.
The push to `master` runs `pulumi up --yes`.
The result of that run is the Resources report at the end of the `pulumi up` step log.
The dropped alternatives are a second preview on the pull request, an environment approval after the merge, Workload
Identity Federation, and a homelab guest.
The guest is the container described above.
On a private repository, required reviewers and prevent-self-review need GitHub Enterprise.
None of these accounts is on Enterprise.
GitHub bills each account on its own.
The personal account `dubinsky` is Free, and the OpenTorah organization is Free.
The CognoMath organization is Team.
A private repository on Free cannot use an environment.
That is `dubinsky/podval-infra` and `opentorah/infra`.
A private repository on Team can put a secret in an environment that only `master` can use.
That is `cognomath/infra`.
A `pull_request` job then cannot read that secret.
A push to `master` still applies, and nobody is prompted.
Prevent-self-review means the account that started the run cannot approve it.
The cloud agent acts as `dubinsky`, so that approver would be a second GitHub account the agent is not signed in as.
That account is out of scope for this apply path.
Paying for GitHub does not change root on Proxmox.

The preview and the apply build the published library.
A push to `master` uses the composite checkout in pins mode, which is what CI does on `master`.
The default branch is not a join key, so `pulumi` and `podval-gradle` are not checked out.
Gradle resolves `org.podval.tools:org.podval.tools.pulumi:0.7.0` from Maven Central.
An infra change that needs a newer library waits until I have published the library and bumped that pin.
See [[Grok]].
The manual's environment steps are in `dubinsky/podval-gradle`.
On this desktop a sibling `pulumi` checkout is substituted in, and that preview is a different program from the one the
job applies.
The preview I merge on is the one that does not substitute it.

The called workflow is on `master`.
The three callers are on `master`.

The steps live once, in `dubinsky/pulumi/.github/workflows/pulumi-up.yaml`.
That file is `on: workflow_call` only.
A push to the library does not apply.
Each infra repository has a short caller, also named `.github/workflows/pulumi-up.yaml`.
The caller runs on a push to `master` only.
Its `permissions` is `contents: read`, which the called workflow cannot widen.
There is no `pull_request` trigger and no `workflow_dispatch`.
The caller pins a commit, the way CI pins the composite checkout.
A `@master` reference would let a push to the library change how all three organizations apply.
The caller passes `TERRAFORM_GOOGLE_CREDENTIALS` and `CLOUDFLARE_API_TOKEN` by name.
It does not use `secrets: inherit`.
`cognomath/infra` also has `TERRAFORM_KEY`, from 2022-08-29.
The caller does not pass it.

Inside the called workflow the `github` context is the caller's, and the composite checkout checks out the caller.
The step passes `mode: pins`.
A push to `master` would also resolve the action's default mode to pins, because the called workflow sees the caller's
event and ref name.
Passing pins keeps a different ref from checking `pulumi` out.
`TERRAFORM_GOOGLE_CREDENTIALS` and `CLOUDFLARE_API_TOKEN` are `required: true` on `workflow_call`.
A missing secret fails the run before `pulumi up`.
One run at a time per repository.
The concurrency group is on the called job only, and it includes the repository, so the three organizations do not share
one queue.
The same group on the caller and the called job deadlocks.
The caller holds the group while the called job waits for it.
A run in progress is not cancelled.
Cancelling an up can leave the stack locked.
The job times out at 45 minutes.
Re-running the failed job on GitHub runs the same commit again.

Java is Temurin 25, then the Gradle setup CI uses.
The Pulumi CLI is `3.278.0`, the version on this desktop.
The job pins that version.
It checks sha256 `bc1b25c6ae82793ba1f0b890b2a6c0d380652694e42e8a2556736071eda9f583` of
`pulumi-v3.278.0-linux-x64.tar.gz` before putting the binary on `PATH`.
The Scala language plugin is `0.5.2`, from `github://api.github.com/VirtusLab/besom`.
`pulumi up` builds this Gradle project through that plugin and downloads the GCP `9.0.0` and Cloudflare `6.20.0`
providers the program names.

The step sets `PULUMI_CONFIG_PASSPHRASE` to empty in the shell before any Pulumi command.
An empty value in the workflow `env` map is dropped, and an unset passphrase makes the CLI prompt.
The called workflow assigns `TERRAFORM_GOOGLE_CREDENTIALS` to `GOOGLE_CREDENTIALS` and to `GOOGLE_CLOUD_KEYFILE_JSON`.
Those two names are what the Google client and the Pulumi GCP provider read, and `.envrc` exports the same pair from the
key file.
The CLI reads `GOOGLE_CREDENTIALS` for the `gs://` backend.
The job does not write a key file.
The stack is `organization/<name>/dev`, and `<name>` is the `name` in `Pulumi.yaml`.
The backend URL is the one in that file.
A fresh runner has no saved stack.
The job runs `pulumi stack select organization/<name>/dev`, then `pulumi up --yes`, in the infra directory.
The project backend is enough, so the job does not run `pulumi login`.
It does not pass `--refresh` or `--target`.

I set the secrets from this desktop with `gh` on 2026-12-08, before either workflow file existed.
The first applies, on 2026-12-09, changed no resources.
Merging the called workflow is not an apply.
`gh` cannot read the values back.
`TERRAFORM_GOOGLE_CREDENTIALS` is the key file.
The token secret is the file read in a command substitution, which drops the trailing newline, the way `.envrc` reads
it.

```shell
gh secret set TERRAFORM_GOOGLE_CREDENTIALS --repo dubinsky/podval-infra < ~/Podval/Keys/terraform-podval-infra.json
gh secret set CLOUDFLARE_API_TOKEN --repo dubinsky/podval-infra --body "$(cat ~/Podval/Keys/podval-cloudflare-api-token.txt)"

gh secret set TERRAFORM_GOOGLE_CREDENTIALS --repo opentorah/infra < ~/OpenTorah/Keys/terraform-opentorah-infra.json
gh secret set CLOUDFLARE_API_TOKEN --repo opentorah/infra --body "$(cat ~/OpenTorah/Keys/opentorah-cloudflare-api-token.txt)"

gh secret set TERRAFORM_GOOGLE_CREDENTIALS --repo cognomath/infra < ~/CognoMath/Keys/terraform-cognomath-infra.json
gh secret set CLOUDFLARE_API_TOKEN --repo cognomath/infra --body "$(cat ~/CognoMath/Keys/cognomath-cloudflare-api-token.txt)"
```

A failed or half-finished up is repaired on this desktop or a laptop, with the local key.
The job does not run `pulumi cancel`.
Import, state rename, state delete, and a targeted replace stay that shell.
A targeted up here uses the sibling `pulumi` checkout when that directory is present.
The JSON key stays on this desktop for that repair shell.

This does not hide those write credentials from the bot.
The pull requests are opened as `dubinsky`.
A pull request on an infra repository can change that repository's caller and read a secret before I merge.
The secret is usable when it is stored.
A pull request on `dubinsky/pulumi` does not change the apply until a caller pin moves.
A lock that this account can open is not a lock.
The homelab is already in that set: the bot is root on Proxmox.
Putting the keys in Actions adds write access to the three cloud accounts.
The merge is the review step, because it is convenient.
The bot keeps the read-only credentials and still does not run `pulumi up`.
The caller file is not a limit on what the job can run.
A pull request can replace that file, and the replacement can run any Pulumi command the keys allow.
The passphrase on the stack secrets is empty.
The write keys can read the state buckets, so those secrets are included: `grokBotKey`, the Gramps tunnel token, and the
Google OAuth client secrets.
See [[Pulumi#Secrets]].
The GCP KMS issue, [dubinsky/podval-infra#7](https://github.com/dubinsky/podval-infra/issues/7), gives `terraform@` a
standing decrypt grant.
It does not ask me before a decrypt, and a job that is allowed to decrypt can print the plaintext.
An approval that holds comes from an identity the agent does not have.
GitHub's prompt for that, on these private repositories, is the Enterprise reviewer above.
That prompt still hands the secret to the workflow in the commit that was approved.
A holder that the agent cannot change keeps the secret off the runner.
The holder checks the repository, the ref, and the commit, waits for that identity, and mints a short-lived token.
Workload Identity Federation is the GCP half of such a holder.
It was dropped for this apply path.
It removes the long-lived JSON key, and it still does not ask me.
Cloudflare has no federation, so that token would stay in the holder.
The holder cannot be a homelab guest, because root on Proxmox can read the guest.
The YubiKey gates this desktop.
It cannot sign inside a GitHub runner unless a machine with the key in it is on and waiting.
The publish plan needs an identity the agent does not have.
This apply path does not.

## Credentials

`.envrc` in each infra repo uses `terraform-<project>.json` and `<org>-cloudflare-api-token.txt` when those files are
present.
That is this desktop.
Otherwise it falls back to `grok-bot-<org>-infra.json` and `grok-bot-<org>-cloudflare-api-token.txt`.
That is the bot's computer.
`<org>` is `podval`, `opentorah`, or `cognomath`.
On this desktop the files are in `~/<Org>/Keys/`.

| Org | Desktop, when present | Bot fallback |
|---|---|---|
| Podval | `terraform-podval-infra.json`, `podval-cloudflare-api-token.txt` | `grok-bot-podval-infra.json`, `grok-bot-podval-cloudflare-api-token.txt` |
| OpenTorah | `terraform-opentorah-infra.json`, `opentorah-cloudflare-api-token.txt` | `grok-bot-opentorah-infra.json`, `grok-bot-opentorah-cloudflare-api-token.txt` |
| CognoMath | `terraform-cognomath-infra.json`, `cognomath-cloudflare-api-token.txt` | `grok-bot-cognomath-infra.json`, `grok-bot-cognomath-cloudflare-api-token.txt` |

The program no longer writes `grok-bot-<org>-infra.json`.
That file is the secret stack output `grokBotKey`.
After a `pulumi up` that includes the library, and again after a key rotation, I regenerate it on this desktop:

```shell
pulumi stack output --show-secrets grokBotKey > ~/<Org>/Keys/grok-bot-<org>-infra.json
```

The bot uses the file.
It does not produce it.
See [[Pulumi#Secrets]].

The desktop runs Pulumi as `terraform@<project>.iam.gserviceaccount.com`.
The bot runs as `grok-bot@<project>.iam.gserviceaccount.com`.
At org level, `grok-bot` has only `roles/browser`, `roles/iam.securityReviewer`, `roles/iam.serviceAccountViewer`,
`roles/serviceusage.serviceUsageViewer`, `roles/billing.viewer`, and `roles/storage.bucketViewer`.
On the state bucket it also has `roles/storage.objectViewer`.
It has no `roles/iam.serviceAccountKeyAdmin` on itself.
State is in `gs://state.podval.org`, `gs://state.opentorah.org`, and `gs://state.cognomath.org`.

The grok-bot Cloudflare token on each account is read-only.
The grants are Zone, DNS, Zone Settings, and Single Redirect Read.
Write attempts were verified to be denied.
On the Podval account the read-only token also has Read on Cloudflare One Connector: cloudflared, Access: Apps, Access:
Policies, Access: Identity Providers, and Access: Organizations.
That is what `pulumi preview` of the [[Gramps]] tunnel and Access application needs.
The Pulumi token on that account has Edit on the same policies.
OpenTorah and CognoMath do not.

Each org's `grok-bot` service account has the Google Workspace Groups Reader admin role.
`grok-bot@podval-infra.iam.gserviceaccount.com` is assigned in the podval.org Workspace,
`grok-bot@opentorah-infra.iam.gserviceaccount.com` in opentorah.org, and
`grok-bot@cognomath-infra.iam.gserviceaccount.com` in cognomath.org.
Each org's own service account is assigned in that org's own Admin console, under Account > Admin roles > Groups Reader >
Admins assigned > Assign service accounts.
The role may take a few minutes to take effect.
With it, `direnv exec . pulumi preview --refresh` runs clean on all three dev stacks.

The desktop installs `pulumi-language-scala` 0.5.2 from `github://api.github.com/VirtusLab/besom`.
GCP is pinned to `9.0.0`, the plugin in `besom-gcp_3:9.0.0-core.0.5`.
Cloudflare is pinned to `6.20.0`, the plugin in `besom-cloudflare_3:6.20.0-core.0.5`.
Each stack config sets `gcp:version` and `cloudflare:version` to those versions.
The shared program sets the same version on the provider, on each resource, and on the GCP invokes, because the
resources use the default provider.
The desktop has Cloudflare `6.20.0` and GCP `9.0.0`.
The selected stack is not stored in git.
On a new checkout, `pulumi stack select organization/<project>/dev` once.

## Besom provider update

A newer Pulumi plugin binary is not a Besom upgrade.
The Besom jar's `plugin.json` names the plugin the program was generated for.
`besom-gcp_3:9.0.0-core.0.5` asks for GCP `9.0.0`.
`besom-cloudflare_3:6.20.0-core.0.5` asks for Cloudflare `6.20.0`.
Those were the newest jars on Maven Central on 2026-11-11.
Upstream plugins can be newer and still have no Besom jar.

Bump `besom-core_3`, `besom-gcp_3`, and `besom-cloudflare_3` together in `~/Podval/pulumi` and in each infra
`build.gradle`.
The infra builds also depend on published `org.podval.tools.pulumi`.
`includeBuild` of `~/Podval/pulumi` replaces that when the checkout is present.

Change the version literals in `gcpResourceOptions` and `cloudflareResourceOptions`.
Besom accepts a string literal there and rejects a `val`.
Set `gcp:version` and `cloudflare:version` in each `Pulumi.dev.yaml` to those same versions.
The resources use the default provider, so the version has to be on each resource.
The provider resource option alone leaves the old `default_<version>` provider in state.
GCP lookups use `gcpInvokeOptions`.
There are no Cloudflare lookups.

Install that plugin on this desktop with `pulumi plugin install resource <name> <version>`.
`direnv exec . pulumi preview` for Podval, OpenTorah, and CognoMath.
Merging that infra change to `master` runs `pulumi up` for that diff.
A GCP provider upgrade can replace groups.
`Group.initialGroupConfig` is ignored for that reason.

State stays in the buckets.
The bot does not run `pulumi up`.
Remove an old plugin only after state no longer names it.
A stack that still records the old version makes the next preview download that plugin again.

## Tunnels

The [[Gramps]] tunnel is running.
The old tunnel container was destroyed.
See [[ProxMox]].

The library can create a remotely-managed tunnel, proxied DNS to it, and a self-hosted Access application.
`podval-infra` publishes [[Gramps]] at `gramps.podval.org` that way.
`cloudflared` runs on the Gramps guest.
Relatives sign in with Google.
The allow list starts with me.
Sessions last 24 hours.
It was applied on 2026-12-05.
I verified it end to end on 2026-12-06.
A later change is a push to infra `master`.
The bot does not run `pulumi up`.
The Podval grok-bot token has Read on the tunnel and Access policies.
See [[Pulumi]], [[Domains#API tokens]], and [[Gramps]].
How that compares with Tailscale Funnel is in [[Tailscale]].
