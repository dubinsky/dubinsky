Publishing a library from GitHub belongs here.
Infra apply stays in [[Cloud Infrastructure]].
That note does not publish a library.
The Maven Central account is [[bintray-is-dead]].
The signing key is a file on this desktop for the reason in [[YubiKey#Maven Central]].

I publish these libraries from this desktop.
A release should be able to go out while the desktop is off.
The work to enable that is below.
The comparison in this note is why it gets enabled.
The tracker is [dubinsky/podval-gradle#4](https://github.com/dubinsky/podval-gradle/issues/4).

* TOC
{:toc}

## Repositories

All six are public.

| Repository | What a release publishes | Credential |
|---|---|---|
| `dubinsky/pulumi` | `org.podval.tools:org.podval.tools.pulumi` | Podval Central token, `dub@podval.org` signing key |
| `dubinsky/xml` | `org.podval:org.podval.xml` | same token, same key |
| `dubinsky/site-publisher` | `org.podval.tools` library and plugin, one Central deployment | same token, same key |
| `dubinsky/podval-gradle` | `org.podval.conventions` | same token, same key |
| `opentorah/opentorah` | `org.opentorah` | same Central token, OpenTorah signing key |
| `dubinsky/scalajs-gradle` | Plugin Portal (`org.podval.tools.scala` and the related plugin ids) | Portal key and secret |

The Podval signing key is `C0525CD6511BCEB1`.
It is the personal primary from 2003, and it is `user.signingkey`.
The OpenTorah key is the other armored key.
Gradle reads them as `signingKey` and `signingPassword`.
The Podval `.envrc` loads the Central token and the `dub@podval.org` key from `~/Podval/Keys`.
The OpenTorah `.envrc` loads that same token and the `dub@opentorah.org` key from `~/OpenTorah/Keys`.
Which file feeds which variable is [[Keys]].
A key that exists only on a YubiKey cannot be exported into those files.
See [[YubiKey#Maven Central]].

Central publishes are `USER_MANAGED`: `nmcpZipAggregation`, `publishAggregationToCentralPortal`, then
`nmcpPublishDeployment` for that deployment id.
The Portal publish is the task that repository already runs from the desktop.
A Central deployment counts as one release against the monthly free limit, and a version cannot be replaced.
A push to `master` is not a release.

The Podval Central user owns `org.podval` and `org.opentorah`.
`opentorah/opentorah` uses that token and the OpenTorah signing key.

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

GitHub bills each account on its own.
A plan on the personal account does not apply to an organization, and the two organizations do not share a plan.
The personal account `dubinsky` is Free.
The OpenTorah organization is Free.
The CognoMath organization is Team.
None of them is Enterprise.
Checked on 2026-12-10.
The organization plans are what the API returns.
Branch protection on private `dubinsky/podval-infra` is refused until that personal account is Pro.
The same call on private `opentorah/infra` is refused.
An organization on Free upgrades to Team for that feature, not to Pro.
`cognomath/infra` has branch protection.

A public repository, on Free as well as on Team, can require a reviewer before a job sees an environment secret.
That includes prevent-self-review and a wait timer.
On a private repository those three need Enterprise.

A private repository on Free cannot use an environment.
That is `dubinsky/podval-infra` and `opentorah/infra`.
A private repository on Team can put a secret in an environment limited to `master`, and the job still does not wait for
a reviewer.
That is `cognomath/infra`.
A merge to infra `master` runs `pulumi up --yes`.
See [[Cloud Infrastructure#Apply]].

The library repositories are public, so that reviewer gate is available on the plans these accounts have.

A fork's pull request does not receive secrets.
`pull_request` from a fork runs with a read-only `GITHUB_TOKEN`.
Public does not give a stranger that path.

A pull request opened as `dubinsky` is not a fork.
The workflow that runs is the workflow in the pull request.
Repository secrets are available to that run.
Environment secrets are not, when the environment's branch rule does not match `refs/pull/*/merge`.
`GITHUB_REF` for `pull_request` is `refs/pull/<number>/merge`.
A rule that allows only `master`, or only tags, refuses that ref.
Deployment branch rules exist on public repositories for every current plan.
On a private repository they need Pro or Team.
`cognomath/infra` has them.
The Free private repositories do not.

Prevent-self-review means the account that started the run cannot approve it.
The cloud agent acts as `dubinsky`.
That is the only account that can approve.
Prevent-self-review would then have nobody left to approve.
There is no second account.
With prevent-self-review off, `dubinsky` can approve a run that account started.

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

A copy of the keys on the homelab is readable.
The bot is root on Proxmox.
See [[Cloud Infrastructure]].

## Extra repository

One proposal was an extra public repository that does not exist.
A second GitHub account would own it.
I would not sign the agent in as that account.
The repository's only job would be to store the Central token and the signing key, and to run the publish.
`dubinsky` would not be able to push to it.
It would be public so that required reviewers and prevent-self-review exist on Free.
A private repository on these accounts would not have those rules.
The library repositories would have no publish secrets.
A request would name an allowlisted repository and an annotated tag `vX.Y.Z` that points at `master`.
The extra repository would check out that commit and run fixed tasks.
The library runner would never see the token or the key.
Central stays two approvals: the upload, then `nmcpPublishDeployment`.
The Portal release is one approval.
Publishing does not run `pulumi up`.
The release commit does not change a consumer's pin.
After repo1 serves the version, the release agent sets that version in each consumer.
On the desktop that commit is on local master, and it is not pushed.
A cloud agent opens a pull request and does not merge it.
Podval infra, OpenTorah infra, and CognoMath infra pin `org.podval.tools.pulumi`.
An infra pin bump is still what `pulumi up` compiles.
Merging infra without the pins-only compile is still forbidden.
Merging one of those pin changes runs `pulumi up --yes`.
That pull request's CI does not run `pulumi preview`.

That extra repository is more ceremony than the infra gate, for a smaller loss.
I am not building it as the way to turn remote publication on.
The public library repositories already have the reviewer gate it was for.
The signing key lives in the environment on the library repository.
A job that can see it can take it.

## Work

Remote publication is not running.
The desktop path is the one that publishes until the first GitHub release is on repo1.
A release is a chosen tag, not a push to `master`.
The tagged commit already has the changelog heading and the version.
The workflow does not change them.
Cutting that commit is part of the remote release.
The procedure has to live where the remote agent loads it.
That is [[Grok#Remote work]] on [dubinsky/podval-gradle#4](https://github.com/dubinsky/podval-gradle/issues/4).

The release commit is one commit on a branch.
Its subject is `- release: x.y.z;`.
A follow-up commit on that branch may have another subject.
The heading date is the calendar day in America/New_York.
The remote agent opens a pull request.
It does not push `master`, and it does not merge the pull request.
`master` is a straight line.
Merge commits are disabled on the closure repositories.
When the branch has one commit, rebase or squash lands that subject on a new SHA.
When the branch has more than one commit, the merge is a squash.
A rebase would put every commit on `master`.
The commit whose subject is `- release: x.y.z;` would then lack the follow-up, and that is the commit the tag points at.
The first line of the squash message is that subject.
A body that GitHub appends is not part of the subject.
A tag on the pull-request commit is not an ancestor of `master`, so the publish workflow refuses it.
After that commit is on `master`, the agent tags that SHA and pushes the tag.
The workflow does not create the tag.
Pushing the tag starts publication.
The agent does not dispatch a workflow.
A 403 from `workflow_dispatch` is not the result of the release.

`publish-tag.yaml` runs on the tag push.
It checks nothing out and holds no secrets.
A tag push runs the file stored in the tag, so that file is on `master` before the tag.
`publish-from-tag.yaml` runs when that workflow completes.
GitHub loads it from the default branch.
It calls one shared workflow in `dubinsky/podval-gradle`, pinned to a commit.
It checks out the annotated tag that points at the tagged commit.
`scalajs-gradle` calls the Portal publish.
The other libraries call the Central tasks.
Each of those jobs waits for approval on the `publish` environment.
The agent does not approve.

The Central token and the signing key are secrets on the environment `publish`.
The environment allows `master` only.
A pull request cannot read them.
`dubinsky` is the required reviewer.
There is no second account, so prevent-self-review stays off.
Admins do not bypass the rule.
A session that can act as `dubinsky` can approve a run that account started.
That is the same limit as an infra merge.

Central stays two jobs in that run.
The first runs `nmcpZipAggregation` and `publishAggregationToCentralPortal` and records the deployment id.
The second reads that id and runs `nmcpPublishDeployment`.
The Plugin Portal repository runs the one task it already runs from this desktop.

`dubinsky/pulumi`, `dubinsky/xml`, `dubinsky/site-publisher`, and `dubinsky/podval-gradle` share one token and the key
`C0525CD6511BCEB1`.
`opentorah/opentorah` uses that token and the OpenTorah signing key.
`scalajs-gradle` uses the Portal credential, not the Central token.

The environment secrets on the five Central repositories are `ORG_GRADLE_PROJECT_mavenCentralUsername`,
`ORG_GRADLE_PROJECT_mavenCentralPassword`, `ORG_GRADLE_PROJECT_signingKey`, and `ORG_GRADLE_PROJECT_signingPassword`.
Those are the environment variable names Gradle already reads.
On `opentorah/opentorah` the signing pair is the OpenTorah key.
On `scalajs-gradle` the secrets are `GRADLE_PUBLISH_KEY` and `GRADLE_PUBLISH_SECRET`.

Publishing does not run `pulumi up`.
The release commit does not change a consumer's pin.
After repo1 serves the version, the release agent sets that version in each consumer.
On the desktop that commit is on local master, and it is not pushed.
A cloud agent opens a pull request and does not merge it.
Podval infra, OpenTorah infra, and CognoMath infra pin `org.podval.tools.pulumi`.
An infra pin bump is still what `pulumi up` compiles.
Merging infra without the pins-only compile is still forbidden.
Merging one of those pin changes runs `pulumi up --yes`.
That pull request's CI does not run `pulumi preview`.

The signing key can be printed by the workflow on `master`.
That is accepted.
Revoking the token does not retire the key.
