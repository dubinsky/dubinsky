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
Wait for the version, and for a yes on the push and the upload, before editing.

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

Annotated tag on that commit.
The tag name is `vx.y.z`.
The tag message is `x.y.z` and nothing else.

```
git tag -a vx.y.z -m x.y.z
```

## Publish

Push the commit and the tag.

## Branches

After that push, delete every branch whose tip is already in the pushed commit or in `master`.

A tip is contained when `git merge-base --is-ancestor <tip> <commit>` succeeds.
Check `HEAD` and `master`.
On `origin`, check the pushed `HEAD` and `origin/master` only.
A local `master` that has not been pushed does not make an `origin` branch safe.
A squash merge does not contain the old tip, so that branch stays.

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
List coordinates that still pin the previous version, and wait.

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

When the caller exists, dispatch it.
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
