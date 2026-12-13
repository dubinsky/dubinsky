---
name: release
description: >
  Cut a release of one of Leonid's libraries: changelog, version, annotated tag,
  push, and Maven Central or the Gradle Plugin Portal. Then delete branches
  already contained in that commit or in master.
  Use when a release is requested in a library checkout, or /release is run.
metadata:
  short-description: "Cut a library release"
---

# Release a library

This applies when a release is requested in a library checkout.
Run it in that checkout.
A library has `CHANGELOG.md` and `podvalCentral=true` in `gradle.properties`, or it applies `com.gradle.plugin-publish`.
If neither is true, stop and say this checkout has no release path.

Leave existing tags and release commits as they are.
Leave older changelog headings as written.
This procedure is the next release only.

## Before editing

Read `CHANGELOG.md`, the version property, `git status`, and the publish notes in this repo's README or
`settings.gradle`.

Stop if `## [Unreleased]` has no bullets.
Stop if the worktree is dirty.

Fetch `master` from `origin` and rebase the local commits onto it.

```
git fetch origin master:refs/remotes/origin/master
git rebase origin/master
```

If the fetch is not a fast-forward, or the rebase conflicts, stop.

A sibling checkout ahead of the coordinate this repo declares is not a reason to stop.
The pins-only gate is the compatibility test.

Propose the next minor version and quote any `Breaking:` lines.
Wait for the version before editing.
On the desktop, also wait for a yes on the push and the upload.
On Grok Web or a Cloud Agent, also wait for a yes on the pull request and the dispatch.

## Cut

Set the version property.
That is `version` in `gradle.properties`, unless the build assigns `version = version_plugin`, in which case set
`version_plugin`.

Insert a blank line and `## [x.y.z] - YYYY-MM-DD` under `## [Unreleased]`.
The date is the day of the release.
Leave `## [Unreleased]` with no bullets.
The bullets that were under it belong to the new heading.

Bump every README coordinate or plugin id that this repo's readme-version check requires.
Read that check task.

Run the gate named in this repository's `AGENTS.md` with composite substitution off.
When that file names another checkout, run that command from that checkout.
Collect the includeBuild properties from the checkout where the command runs.
Read its `settings.gradle` and its `.podval/composites.yml`.
Each `gradleProperty` name that chooses an includeBuild directory, and each `property` in the manifest, is one of them.
Pass every such property as `-P<property>=/pins-only-absent`.
Do not create `/pins-only-absent`.
A command-line property overrides `gradle.properties` and `~/.gradle/gradle.properties`.
`includeBuild` runs only when that path is a directory containing `settings.gradle`, so the missing path leaves the published coordinate in place.

When at least one such property is passed, the gate is a single `./gradlew clean <gate>` invocation with those flags.
`clean` discards class files already compiled against a sibling checkout.
When the checkout has no includeBuild property, run the gate as named.

If the gate fails, stop and report the failure.
Do not publish.

Commit subject, exactly:

```
- release: x.y.z;
```

On the desktop, that commit is the one that will be on `master`.
Create the annotated tag on it now.
The tag name is `vx.y.z`.
The tag message is `x.y.z` and nothing else.

```
git tag -a vx.y.z -m x.y.z
```

On Grok Web or a Cloud Agent, do not create the tag in this step.
Rebase and squash each land a new SHA.
A tag on the pull-request commit is not an ancestor of `master`.
The GitHub section creates the tag after the release commit is on the default branch.
Do not add the pin commit on that path.

On the desktop, when `.github/workflows/publish-library.yaml` exists, record the workflow pins before any push.
A caller named `publish.yaml` is not this step.
`HEAD` is still the tagged commit.

```
PIN=$(git rev-parse "vx.y.z^{}")
test "$(git rev-parse "vx.y.z^{commit}")" = "$PIN"
git tag --points-at "$PIN" | grep -qx "vx.y.z"
```

Do not run `git diff --name-only vx.y.z^{} HEAD` before the pin commit.
That compares the tag to itself and prints nothing.

Under the changelog heading just cut, add this paragraph and a yaml fence.
The fence keeps pretty-print from wrapping the `uses` lines.
Order is publish, then dependency-updates, then composite-checkout.

````
Workflow pins for tag `vx.y.z`. The commit is `vx.y.z^{}` = `<PIN>`. Copy these lines. Do not pin a later commit that only updated this changelog.

```yaml
uses: dubinsky/podval-gradle/.github/workflows/publish-library.yaml@<PIN> # vx.y.z
uses: dubinsky/podval-gradle/.github/workflows/dependency-updates.yml@<PIN> # vx.y.z
uses: dubinsky/podval-gradle/.github/actions/composite-checkout@<PIN> # vx.y.z
```
````

In `README.adoc`, the first follow-up is the one whose pinning section still starts a block with "Until that changelog block exists".
Delete that block, including its single dependency-updates example, through the end of that example.
It ends before "The shape of those three lines".
Replace it with the same three lines.
Add one sentence that the comment is valid only when the SHA is `vx.y.z^{}`.
Add one sentence that the README inside the tag still shows the previous pin, so copy from `master`, not from
`git checkout vx.y.z`.
On the weekly caller skeleton, change only the `dependency-updates.yml` `uses` line to `<PIN> # vx.y.z`.
Leave that skeleton as one job.

A later follow-up does not search for the `v0.6.0` block.
Replace the three pinning-section lines whose comment is the previous tag, and that one skeleton line.
Leave the `<peeled>` shape example as written.
The changelog fence replaces the previous three changelog lines the same way.
Keep the sentence that `master` is the page to copy.

Do not add another `id 'org.podval.conventions…' version '…'` line.
The plugin-id lines stay on the version the release commit set.

Pretty-print `CHANGELOG.md` and `README.adoc` with `/home/dub/Podval/site-publisher/bin/pretty-print`.
Run `./gradlew checkReadmeVersion` once.

Before the commit, `git diff --name-only vx.y.z^{}` and `git status --porcelain` may name only `CHANGELOG.md` and `README.adoc`.
Commit subject, exactly:

```
- release: x.y.z pins;
```

After the commit, the worktree is clean, and `git diff --name-only vx.y.z^{} HEAD` prints exactly those two names.
Desktop upload builds `HEAD`.
The GitHub workflow builds the tag.
This commit must not change anything the jar, the POM, or the plugin marker contains.

## Publish

This section applies on the desktop.
When the pin commit from Cut exists, push the release commit, the pin commit, and the tag together.
Otherwise push the release commit and the tag.
Do not push the tag before the pin commit.
Do not move the tag onto the pin commit.
Do not amend the tagged commit.
A Cloud Agent does not push `master`.
The GitHub section is that path.

## Branches

After that push, delete every branch whose tip is already in the pushed commit or in `master`.

A tip is contained when `git merge-base --is-ancestor <tip> <commit>` succeeds.
Check `HEAD` and `master`.
On `origin`, check the pushed `HEAD` and `origin/master` only.
A local `master` that has not been pushed does not make an `origin` branch safe.
A squash, or GitHub's rebase-and-merge, does not contain the pull-request tip, so that branch stays.

Never delete the current branch, `master`, or `origin/HEAD`.

Local: `git branch -d <name>`.
When the tip is in `master` but not in `HEAD`, `-d` can refuse.
`git branch -D <name>` is then allowed for that proven ancestor only.
When the branch is checked out in another worktree, leave it and report the path.

On `origin`: `git push origin --delete <name>` for each safe name that exists there.
When that name is also a tag, that command fails because the destination matches both.
Delete the branch with `git push origin :refs/heads/<name>`.
Skip a missing name.

## Upload

This section applies on the desktop.
direnv has loaded the group `.envrc`, and that file has exported the secrets.
Use those variables.
Do not open a key file and do not choose among keys.
Do not run these tasks in a Cloud Agent VM or in GitHub Actions.
The GitHub path is the next section.

`gradle.properties` is already read for the version.
`podvalCentral=true` in that file means this checkout publishes a library to Maven Central.
Gradle reads `ORG_GRADLE_PROJECT_mavenCentralUsername`, `ORG_GRADLE_PROJECT_mavenCentralPassword`,
`ORG_GRADLE_PROJECT_signingKey`, and `ORG_GRADLE_PROJECT_signingPassword`.
The group `.envrc` is what put the signing key in those variables.
Another group uses the same variable names for its own signing key.

Upload with the same `-P` flags as the gate.
A Gradle invocation without them substitutes a present sibling and can publish jars that require unpublished code.

```
./gradlew nmcpZipAggregation
./gradlew publishAggregationToCentralPortal
```

Publishing type is `USER_MANAGED`.
The upload is not yet a Central release.
Stop and report the deployment id.
A Central status of `Deployment components info not found` while the deployment is `PUBLISHING` or `PUBLISHED` is
normal, including when `purls` is empty.
Report the deployment state.
repo1 returning the artifacts is the check that the version is on Maven Central.
Run `./gradlew nmcpPublishDeployment -PnmcpDeploymentId=…` only after a release of that deployment is requested.

A build that applies `com.gradle.plugin-publish`, and whose `gradle.properties` has no `podvalCentral=true`, publishes
a Gradle plugin to the Plugin Portal.
It reads `GRADLE_PUBLISH_KEY` and `GRADLE_PUBLISH_SECRET`.
Publish with `./gradlew publishPlugins` and the same `-P` flags as the gate.
Do not run the nmcp tasks there.

The changelog and the annotated tag are the release record.
List coordinates that still pin the previous version.
Also list `uses` lines under `/home/dub/Podval`, `/home/dub/OpenTorah`, and `/home/dub/CognoMath` that reference
`dubinsky/podval-gradle/.github` and do not show this tag's peeled SHA.
Wait.
Do not edit those repositories.

## GitHub

This section applies to Grok Web and to a Cloud Agent.
It does not apply on the desktop.
The desktop path is the previous section.

Look in this checkout's `.github/workflows`.
More than one file can include `workflow_dispatch`.
The release caller is the one that calls one reusable workflow and checks out the annotated tag `vX.Y.Z` that points at a commit on the default branch.
It does not run a workflow file from inside the tag.
Read that file.
Its name is the workflow to dispatch, and its `workflow_dispatch` inputs are the inputs to pass.
Do not pass a workflow name or an input name from memory.
If that caller is not on the default branch, remote publication is not set up.
Do not invent a workflow file, and do not run the desktop upload tasks.
The dispatched workflow checks out this repository only.
It does not include sibling checkouts, so that build is already pins-only.
Do not add `-P` flags to the dispatch.

The release commit is one commit on a branch.
The subject is `- release: x.y.z;`.
Open a pull request.
Do not push `master`.
Do not merge the pull request.

`master` is a straight line.
Merge commits are disabled.
Rebase lands that subject on a new SHA.
Squash lands a new SHA too.
The squash message has to be exactly `- release: x.y.z;`.

Wait until that commit is on `origin/master`.
Fetch `master` with `git fetch origin master:refs/remotes/origin/master`.
That does not move `refs/heads/master`.
Find the commit on `origin/master` whose subject is exactly `- release: x.y.z;`.
Stop if there is not exactly one.
Read the version property on that commit and stop if it is not `x.y.z`.
Create the annotated tag on that commit.
The tag name is `vx.y.z`.
The tag message is `x.y.z` and nothing else.
Push the tag.
Do not push `master`.
Do not move a tag that already exists.
Do not add the workflow-pin commit.
That commit is the desktop step in Cut.

```
git fetch origin master:refs/remotes/origin/master
git tag -a vx.y.z <sha> -m x.y.z
git push origin vx.y.z
```

When the caller exists, and the tag is on `origin/master`, dispatch it.
A Central library (`podvalCentral=true`) is two dispatches.
The first runs `nmcpZipAggregation` and `publishAggregationToCentralPortal` and records the deployment id.
The second runs `nmcpPublishDeployment` for that id.
A Portal plugin (the `com.gradle.plugin-publish` case above) is one dispatch.

The secrets live on the GitHub environment `publish`.
That environment allows the default branch only.
A Central library's secrets are the four `ORG_GRADLE_PROJECT_*` names above.
A Portal plugin's secrets are `GRADLE_PUBLISH_KEY` and `GRADLE_PUBLISH_SECRET`.
The values are the ones the group `.envrc` exports for that checkout.
Dispatch does not select a key file.
