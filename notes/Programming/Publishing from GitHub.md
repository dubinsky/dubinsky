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
GitHub may append ` (#<number>)` to that line.
Chop that suffix off before comparing.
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

Reporting the approval wait is not the end of the release.
The run that reports it is finished, and that finished run does not resume.
An approval does not resume that run.
A later message starts a new Cloud Agent only after the publish run for a named repository and `x.y.z` succeeded, or
repo1 should be checked.
A message that the upload is still waiting on approval does not start that agent.
The prompt names the repository and `x.y.z`, and the skill uses that pair.
The version `x.y.z` is the version that message names.
The agent does not look for a tag when the message names the version.
If a message names the repository and not the version, the version is the newest annotated tag on `origin/master` whose
peeled commit subject, after chopping a trailing ` (#<number>)`, is `- release: <that version>;`.
The agent fetches `origin/master` first.
A tag counts when it is annotated, it is reachable from `origin/master`, and the peeled commit's first line, after
chopping a trailing ` (#<number>)`, is `- release: <that version>;`.
The version inside that subject is the version of that tag.
Newest means the peeled commit that is the latest on `origin/master`.
Every other such commit is its ancestor.
`master` is a straight line, so that commit is the one closest to the tip.
The agent stops if there is no such tag.
More than one tag is not a stop.
xml has `v0.1.0` through `v0.10.0`.
That set is not a reason to stop.
That run does not cut another version, push another tag, or upload again.
It does not dispatch a workflow, and it does not approve.

Before any GET, the agent reads the run of the workflow named in `publish-from-tag.yaml`, and `resolve` must not have
been skipped.
If the `resolve` job was skipped, nothing was uploaded, and the agent stops.
A green workflow with `resolve` skipped is a stop.
A skipped `resolve` can still leave the workflow conclusion green, and that conclusion is not the check.
If the run failed, the agent stops.
Central caller jobs are `upload` and `publish`.
`xml/.github/workflows/publish-from-tag.yaml` is that shape.
The Portal caller job is `portal`, not a job named `publish` on that workflow.
`scalajs-gradle/.github/workflows/publish-from-tag.yaml` has `resolve` and `portal`.
The called `publish-library.yaml` job id is also `publish`.
The agent does not look for a job named `publish` on the Portal caller.
A job still waiting on approval is a stop, not a poll.
If a caller job this library has is still waiting on the `publish` environment, the agent stops and does not poll.
A Central library requires `upload` and `publish` both succeeded.
A Portal plugin requires `portal` succeeded.
The agent does not require a job the caller workflow does not have.

The release commit does not change a consumer's pin.
The agent does not run the desktop upload tasks, and it does not use Upload for this check.
Upload does not apply on a Cloud Agent.
A Central library (`podvalCentral=true`) is on Maven Central only when each POM returns HTTP 200.
The Actions run succeeding is not the check.
The coordinates are read from the build files, not from the README, and not by running Gradle.
`gradle.properties` `version` is the version.
`build.gradle` `group` is the group.
`settings.gradle` `rootProject.name` and `project(...).name` are the project names.
A Maven publication that does not set `artifactId` uses the project name.
Each `gradlePlugin` plugin id adds the marker `<id>:<id>.gradle.plugin:<version>`.
The request is `https://repo1.maven.org/maven2/<group>/<artifactId>/<version>/<artifactId>-<version>.pom`, with each `.`
in the group turned into `/`.
A directory-name 404 does not wait.
A 404 from a path built out of a directory name is the wrong coordinate.
The agent stops and corrects the path.
A 404 on the correct coordinate waits.
Then at most 120 GETs per POM, 60 seconds between attempts, about two hours.
The agent does not sleep after the last attempt.
A failed request counts as one attempt.
The agent stops if any POM is not 200 after its 120th attempt, and reports that URL and the last status.
It does not start a watcher, a background sleep, or another process.
A later message runs this check again.
It does not republish.
A Portal plugin (the `com.gradle.plugin-publish` case, with no `podvalCentral=true`) has no repo1 POM.
Its check is the caller job `portal` succeeding, and `resolve` not skipped.
The agent does not call that job `publish`, and it does not GET repo1 for that plugin.
It then opens that plugin's pin pull requests the same way as a Central library.

The previous version is the next `## [a.b.c]` heading after `## [x.y.z]`, ignoring `## [Unreleased]`.
In file order that heading is below the release just cut.
`## [Unreleased]` is the heading above it, and it is not a version.
The previous version is not read from the README.
A hit is a same-line Maven coordinate or `id '…' version '…'` in a `*.gradle` file on the post-pull default branch.
A hit is one line whose coordinate is a Maven `group:artifactId` from the POM list, or a plugin id from that list, and
whose version on that same line is the previous version.
The plugin-id line is `id '<id>' version '<previous>'` in `settings.gradle` or `build.gradle`.
The search does not look for the marker artifact `<id>.gradle.plugin`.
A line with no version, such as `id 'org.podval.conventions'` with the version only on the settings plugin, is not a
hit.
Changelog prose and README examples are not hits.
`opentorah.org/CHANGELOG.md` still has old `Pin xml` bullets under `## [Unreleased]`.
Those are not hits.
These trees have no version-catalog pin and no `gradle.properties` indirection for these coordinates.
Same-line version only.
The search reads the working tree after the start pull.
Update stale builds is on and the threshold is 0, so that pull moves each clone to the current default-branch tip before
this search.
The agent does not read the Build snapshot SHA.
The clones are the checkouts under `/agent/repos`.
The agent does not clone a repository that is not already there, and it does not run the consumer's Gradle.
It does not search the library repository being released.
For xml `0.9.1` the hits were `implementation 'org.podval:org.podval.xml:0.9.1'` in `dubinsky/site-publisher`
`publisher/build.gradle` and `api 'org.podval:org.podval.xml:0.9.1'` in `opentorah/opentorah` `core/build.gradle`.
That pair is one shape.
Another shape is `id 'org.podval.conventions.settings' version '0.6.0'` and
`id 'org.podval.tools.site-publisher' version '0.13.0'`.
`podval-gradle` publishes plugin ids and no consumer pins its Maven module the way xml is pinned.
A pin of a different library is not this release.
One pull request per consumer may change every hit.

An infra repository gets a pull request only when it has a hit.
Podval infra, OpenTorah infra, and CognoMath infra are consumers when they have a hit, and they are not consumers when
they do not.
The agent does not skip them only because the library is not `org.podval.tools.pulumi`.
It does not open an infra pull request when the post-pull tree has no hit.
xml does not.
pulumi and podval-gradle do.
A pulumi release has `implementation 'org.podval.tools:org.podval.tools.pulumi:0.7.0'` in each infra `build.gradle`.
A podval-gradle release has `id 'org.podval.conventions.settings' version '0.6.0'` in each infra `settings.gradle`.
The agent opens one pull request per infra repository that has a hit.
Do not merge.
Merging runs `pulumi up --yes`.
That pull request's CI does not run `pulumi preview`.
The only besom exception is an `org.podval.tools.pulumi` line inside the pulumi repository.
`pulumi/domain-infra/besom` is inside the pulumi repository.
`pulumi/settings.gradle` does not `include` that sample.
The search already skips the library repository, so a pulumi release does not edit that line and does not edit any other
file under `besom`.
The release commit does not change that line, and the release commit does not change a consumer's pin.
A pin pull request in any other repository still edits every same-line hit under `besom`, including
`pulumi/domain-infra/besom/settings.gradle` when the library is podval-gradle.

Naming the consumers is not the end.
For each other repository whose post-pull default branch still has a hit, the agent sets this version on every such
line.
If the line is already this version, it skips that line.
If every hit in that repository is already this version, it does not open a pull request.
That is the duplicate guard.
An open pull request that already sets this version is a second reason not to open another.
It is not what protects xml `0.10.0`.
Those two pull requests are merged, and `origin` already has `0.10.0`.
If that consumer has `## [Unreleased]` in `CHANGELOG.md`, the pin commit adds one bullet `Pin <rootProject.name> x.y.z.`
under it.
The agent does not change the consumer's own version.
`<rootProject.name>` is `settings.gradle` `rootProject.name` of the library being released, not each artifact id.
One subject covers every line the pull request changes.
The subject is `- chore: pin <rootProject.name> x.y.z;`.
For xml, `rootProject.name` is `org.podval.xml`, so the subject is `- chore: pin org.podval.xml 0.10.0;`.
For site-publisher it is `site-publisher`, and that one subject covers both `org.podval.tools.publisher` and
`org.podval.tools.site-publisher`.
For podval-gradle it is `org.podval.conventions`, and that one subject covers the three plugin ids.
The branch is `pin-<rootProject.name>-x.y.z`.
The same branch name in two consumer repositories is fine.
The agent does not create that branch in the library repository.
This is not one includeBuild change, so it is not one shared feature branch across the library and the consumers.
The agent opens a pull request in that consumer.
The pull request title is the commit subject.
No merge.
No push of that repository's `master`.

Desktop still commits pins on the consumer's local master and does not push.

The signing key can be printed by the workflow on `master`.
That is accepted.
Revoking the token does not retire the key.
