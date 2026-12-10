Publishing a library from GitHub belongs here.
Infra apply stays in [[Cloud Infrastructure]].
That note does not publish a library.
The Maven Central account is [[bintray-is-dead]].
The signing key is a file on this desktop for the reason in [[YubiKey#Maven Central]].

I publish these libraries from this desktop.
A release should be able to go out while the desktop is off.
The workflow that does that is the next plan.
The comparison below is why that plan enables publication.
The tracker is [dubinsky/podval-gradle#9](https://github.com/dubinsky/podval-gradle/issues/9).

* TOC {:toc}

## Repositories

All six are public.

| Repository | What a release publishes | Credential |
|---|---|---|
| `dubinsky/pulumi` | `org.podval.tools:org.podval.tools.pulumi` | Podval Central token, `dub@podval.org` signing key |
| `dubinsky/xml` | `org.podval:org.podval.xml` | same token, same key |
| `dubinsky/site-publisher` | `org.podval.tools` library and plugin, one Central deployment | same token, same key |
| `dubinsky/podval-gradle` | `org.podval.conventions` | same token, same key |
| `opentorah/opentorah` | `org.opentorah` | OpenTorah signing key. Same Central user only if that user owns the `org.opentorah` namespace |
| `dubinsky/scalajs-gradle` | Plugin Portal (`org.podval.tools.scala` and the related plugin ids) | Portal key and secret |

The Podval signing key is `C0525CD6511BCEB1`.
It is the personal primary from 2003, and it is `user.signingkey`.
The OpenTorah key is the other armored key in `~/.gradle/gradle.properties`.
Gradle reads them as `signingKey` and `signingPassword`.
A key that exists only on a YubiKey cannot be exported into that file.
See [[YubiKey#Maven Central]].

Central publishes are `USER_MANAGED`: `nmcpZipAggregation`, `publishAggregationToCentralPortal`, then
`nmcpPublishDeployment` for that deployment id.
The Portal publish is the task that repository already runs from the desktop.
A Central deployment counts as one release against the monthly free limit, and a version cannot be replaced.
A push to `master` is not a release.

`opentorah/opentorah` has `GRADLEPLUGINPORTALKEY` and `GRADLEPLUGINPORTALSECRET`, set on 2020-08-19.
No workflow in that repository reads them.
Delete them.
Do not copy that pattern.
The other five repositories had no Actions secrets on 2026-12-10.

## Public repositories

Checked against GitHub's documentation on 2026-12-10:
[Managing environments for deployment](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments),
[Deployments and environments](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments),
and
[Using secrets in GitHub Actions](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets).

Public does not make a repository safer against the account that owns it.
A session acting as `dubinsky` is that account.
The library repositories are already public.
The infra repositories are private.

What public adds, on Free, Pro, and Team, is an environment gate a private repository does not have: required reviewers,
prevent-self-review, and a wait timer.
On a private repository those three need Enterprise.
Pro and Team can still put an environment, its secrets, and a deployment branch rule on a private repository.
This account is Pro.
OpenTorah and CognoMath are Team.
That is why infra cannot wait for a reviewer, and a merge to infra `master` runs `pulumi up --yes`.
See [[Cloud Infrastructure#Apply]].

These library repositories can use that gate without Enterprise, and without a second repository, because they are
public.

A fork's pull request does not receive secrets.
`pull_request` from a fork runs with a read-only `GITHUB_TOKEN`.
Public does not give a stranger that path.

A pull request opened as `dubinsky` is not a fork.
The workflow that runs is the workflow in the pull request.
Repository secrets are available to that run.
Environment secrets are not, when the environment's branch rule does not match `refs/pull/*/merge`.
`GITHUB_REF` for `pull_request` is `refs/pull/<number>/merge`.
A rule that allows only `master`, or only tags, refuses that ref.
Deployment branch rules exist on these public repositories, and on private repositories for Pro and Team.
They are not the part that is public-only.

Prevent-self-review means the account that started the run cannot approve it.
The cloud agent acts as `dubinsky`, so that account cannot approve its own job.
The approver is a second GitHub account.
I do not sign the agent in as that account.

Approval hands the secret to the job that was approved.
That job is the workflow in the commit.
It can print the secret.
The gate is a wait, and then it is the workflow that was approved.

Logs on a public repository are world-readable.
A secret printed there is public.
A private repository hides the log from the world.
It does not hide the log from `dubinsky`.

## Damage

A rogue session that changes infrastructure can do more than one that publishes a library or rewrites a GitHub
repository.
Nobody uses these artifacts but me.
A bad publish is a new version.
It does not replace a version already on Maven Central.
I would have to choose to depend on it.

The write credentials for Google and Cloudflare are already GitHub Actions secrets on the infra repositories.
Merging to an infra repository's `master` runs `pulumi up --yes`, including while this desktop is off.
That run can change DNS and the Google projects.
Keeping the Central token and the signing key off GitHub protects a smaller loss than the one already accepted for
infra.

The signing key is the part that is not a bad version.
`C0525CD6511BCEB1` keeps signing after the Central token is revoked.
A job that can see the Gradle copy can take the private key.
That key is not a yadm recipient.
The archive opens with the YubiKey keys in [[dotfiles]].
The DSA-1024 publishing signature is marked for replacement in [[post-quantum]].

## What does not work

Repository secrets on a repository `dubinsky` can push to are readable by a pull request that account opens, before the
merge.
Environment secrets limited to `master` or to tags are not available to that pull request.
The cloud agent opens pull requests as `dubinsky`.

The Podval Central token publishes every Podval namespace that user owns.
A workflow whose jobs name only `dubinsky/pulumi` does not change that, once the workflow can be edited or the token can
be read.

Cloud KMS, including [dubinsky/podval-infra#7](https://github.com/dubinsky/podval-infra/issues/7), is a standing decrypt
grant.
It does not ask before a decrypt.
A job allowed to decrypt can print the key.
See [[Pulumi#Secrets]].

An environment reviewer on these public repositories makes the job wait.
The approved job is still the workflow in that commit, and that workflow can print the secret.

A holder on the homelab is readable.
The bot is root on Proxmox.
See [[Cloud Infrastructure]].

## Holder

The previous proposal kept the credentials on a public repository owned by a second GitHub account, one the agent is not
signed in as.
`dubinsky` cannot push to that repository.
It is public so that required reviewers and prevent-self-review exist without Enterprise.
A private holder would not have those rules.
The library repositories would have no publish secrets.
A request names an allowlisted repository and an annotated tag `vX.Y.Z` that points at `master`.
The holder checks out that commit and runs fixed tasks.
The library runner never sees the token or the key.
Central stays two approvals: the upload, then `nmcpPublishDeployment`.
The Portal release is one approval.
Publishing does not run `pulumi up`.
After the artifact is on Central, the infra pin is bumped and that pull request is merged.

That holder is more ceremony than the infra gate, for a smaller loss.
I am not building it as the way to turn remote publication on.
The public library repositories already have the reviewer gate the holder was for.
Where the signing key lives is part of the next plan, because a job that can see it can take it.

## Next

Remote publication is not running.
The desktop path is the one that publishes.
A release is a chosen tag, not a push to `master`.
The first real use from GitHub is the next Podval release, because a version already published cannot be published
again.
