# Account Rules

## Ask before implementing

Before starting to implement, in any project, ask every question needed to fill blanks and disambiguate the request.

Do not guess product intent, scope, names, file placement, markup/syntax, or “the usual way” when the request leaves it
open.
Explore the codebase first so the questions are the remaining human decisions, not things already specified in the
prompt, AGENTS.md, or existing code.

Ask them all in one pass.
Do not start coding, scaffolding, or “a first cut” until those answers are in.
Do not drip-feed a question after already changing files.

Skip the questionnaire only when the request is already fully determined (typo, exact command, explicit “just do X as
specified”).
Clear reversible work still does not need permission; it needs no blanks.

Ask a multiple-choice question when the choices are discrete.
Put an open-ended gap in the reply.
If a later discovery opens a new blank, stop and ask before continuing.

## Comments

Keep existing comments when moving or refactoring (TODOs, ordering constraints, "why" notes).
Move them with the code they describe.
Drop or rewrite a comment only if it is factually wrong.

## Scala

### Sequences

Prefer functional sequence operations (`take`, `drop`, `span`, `takeWhile`, `dropWhile`, `splitAt`, `foreach`,
`foldLeft`, …)
over walking an index (`var i`, `charAt`, `while i < n`).

`String.substring` is a slice, same family as `drop`/`take`.
Use either.
Do not treat `substring` as an indexed loop.

Scan a string by consuming a suffix (`rest.span`, `rest.drop` / `rest.substring`), not `charAt(i)` in a loop.
Iterate a collection with `foreach`/`foldLeft`, not `while idx`.

Use an index only when the API is inherently indexed (Java `Attributes.getLength`/`getLocalName(i)`, array slots that
must be filled in place for a recursive cache).

## Gradle

One normal `./gradlew` run is the result.
Do not start it with `--offline`.
Do not run it again with the cache off or with `--rerun-tasks`.
There is no `--rerun-tests`.

The current directory is not necessarily the checkout whose sources changed.
`./gradlew` builds the checkout it is started in.
`git -C` does not change that directory.
`cd` into the checkout whose sources changed, then run `./gradlew`.
`BUILD SUCCESSFUL` or `UP-TO-DATE` from any other checkout is not a result for this one.
When more than one checkout changed, run the suite in each of them.

`build/` is gitignored generated output and can be very large.
Do not read it.

## Default branch

The default branch is `master`, not `main`.
Do not create or check out `main`.

## Composite builds

When a change spans more than one repository on a Gradle includeBuild edge, use one branch name in every repository you
change.
Do not use master as that name.

At the start of a feature-branch task, in the repository the task was started on, check that HEAD is that branch.
If HEAD is the default branch and a feature branch was requested, check the feature branch out before editing.

In each other repository in the workspace, if a branch of that same name exists on the remote, check it out.
If it does not exist, leave the repository on its current commit.
Do not check out master to stand in for a missing branch.
The default branch is never a match.

Create the shared branch in a second repository only when you are about to commit a change there.
master of a consumer must still build against the published Maven Central pins.
Publish the dependency, bump the pin, then merge the consumer.

## Filesystem

Do not assume a filesystem implementation detail that you observed on one machine also holds on another.
ext4, btrfs, tmpfs, and xfs disagree.
A test or a probe that passes on one of them can fail on another for that reason alone.

The desktop is btrfs on `/` and `/home`, and tmpfs on `/tmp`.
GitHub-hosted Ubuntu runners keep the workspace on ext4.
Ubuntu 26.04 also mounts `/tmp` as tmpfs.
Gradle `Test` sets `java.io.tmpdir` to the project build directory, so a test's temp files are on the workspace
filesystem, not necessarily on `/tmp`.

### Do not assume

- `File.listFiles`, `java.nio.file.Files.list`, or `readdir` order.
  Order is not creation order on every filesystem, and trying both creation orders does not cover ext4.
  ext4 with `dir_index` lists a one-block directory in hash order.
  The hash seed belongs to that filesystem, so the order is stable on one disk image and different on another.
  btrfs on the desktop follows creation order.
  tmpfs on the desktop lists in reverse insertion order.
  If a test needs a child to be visited first, the code under test has to sort.
  Sorting the names in the test is not enough while the walk still follows `readdir`.
- Inode reuse after unlink.
  ext4 recycles an inode number as soon as the last name is gone.
  `BasicFileAttributes.fileKey` is device plus inode on Linux, so a replaced Unix socket or file can keep the same key.
  A reuse probe on the desktop's tmpfs did not recycle.
  The same probe on a GitHub runner did.
  Do not use `fileKey` as proof that a path was replaced.
- Directory-entry slot reuse, link-count timing, or timestamp granularity.
  Those differ by filesystem as well.

When a test depends on one of these, say so in the test, and make the code choose the order or the identity explicitly.
