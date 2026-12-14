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
Each shell command starts in the workspace directory.
A `cd` in one command does not affect the next.
Git for another checkout is `git -C <path>`, or `cd <path> &&` on that same command.
`BUILD SUCCESSFUL` or `UP-TO-DATE` from any other checkout is not a result for this one.
When more than one checkout changed, run the suite in each of them.

`build/` is gitignored generated output and can be very large.
Do not read it.

## Default branch

The default branch is `master`, not `main`.
Do not create or check out `main`.

## History

`master` is a straight line.
Do not create a merge commit.
A pull request lands by rebase or by squash.
Merge commits are disabled on the GitHub repositories in this closure.
Leave that setting as it is.
Rebase and squash each put a new commit SHA on the default branch.
A tag on the pull-request commit does not point at that SHA.

## Cloud Agent result

A Cloud Agent opens a pull request.
It does not push `master`.
Pushing an annotated tag is not pushing `master`.
The VM is ephemeral, so a commit that stays only on that VM is discarded.
The desktop procedure that lands a finished change on local `master` is not in this file.
Do not follow that procedure on a Cloud Agent.

## Composite builds

When a change spans more than one repository on a Gradle includeBuild edge, use one branch name in every repository you
change.
Do not use master as that name.

At the start of a feature-branch task, in the repository the task was started on, check that HEAD is that branch.
If HEAD is the default branch and a feature branch was requested, check the feature branch out before editing.

Gradle includeBuild substitutes the checkout that is present and ignores the version.
A dependency this task is not editing must resolve to origin/master, or to the shared branch when that branch exists
on origin.
master is not a join key.
Do not check local master out to mean current source.

A Gradle run in a checkout that includeBuilds a sibling is this task.
That includes the checkout's own gate and a consumer gate.
The checkout whose sources this task changes stays where it is.
Every other included checkout is a dependency this task is not editing.

For each such dependency, stop if git status --porcelain is non-empty.
Report the path and the status.
Do not stash, reset, or clean.
That stop is a hard stop.
git fetch origin +refs/heads/master:refs/remotes/origin/master
That refspec does not move refs/heads/master.
If the shared name is not master, git ls-remote origin refs/heads/<branch>.
A non-zero exit is a failure, not an absent branch.
When ls-remote prints one SHA, fetch +refs/heads/<branch>:refs/remotes/origin/<branch> and the target is
origin/<branch>.
Otherwise the target is origin/master.
The local branch of the target is master when the target is origin/master, and <branch> when the target is origin/<branch>.
Report the path, the previous branch or the detached SHA, and the target.
Do that even when HEAD is already the target.
If the previous position is a branch whose tip is the target, leave that branch checked out.
If HEAD is detached and the local branch of the target already points at the same SHA, git switch that branch.
That switch does not move the ref.
If a branch is checked out and its tip is not the target, remember the branch name and git switch --detach <target> before the Gradle run.
After the Gradle run, git switch the remembered branch.
Do that when the run fails too.
That switch does not move the ref.
If HEAD was already detached at a SHA other than the target, git switch --detach <target> before the Gradle run.
After that run, git switch the local branch of the target if that branch already points at the detached SHA.
If it does not, leave HEAD detached and report the path and the SHA.
Do not run git merge, git reset, or git pull.
Do not run git checkout or git switch to choose the commit includeBuild compiles.
Unpushed commits stay on their branch.
Do not leave a branch, or a local master that differs from origin/master, checked out while includeBuild compiles.

Do not run layout-composites on the desktop.
The relative path in settings.gradle already names this checkout.
A second worktree does not contain that relative path.
When a command runs in a second worktree, pass `-P<property>=<absolute path of the sibling checkout>` for every includeBuild property on that command.
That is the only way that worktree compiles the sibling.
Do not write `~/.gradle/gradle.properties`.
The detach rules above still apply to each sibling that path names.

Create the shared branch in a second repository only when you are about to commit a change there.
If origin/<branch> exists and the local branch does not, git switch -c <branch> --track origin/<branch>.
If the local branch exists and its SHA equals origin/<branch>, git switch <branch>.
If the local branch is ahead of or behind origin/<branch>, stop and report both SHAs.
Do not merge, rebase, or reset it.

Landing a consumer that calls an API present only on the dependency's master is allowed.
GitHub CI of that consumer compiles the source graph.
Publishing that consumer still waits on the pins-only release gate.
Pushing waits until Leonid asks.
When he says the feature is done, the repositories to push are the ones the feature changed.
A dependency that was only compiled against does not need a commit, and does not need a pin bump, before that push.
Do not push by yourself.

A library commit does not start a consumer's build.
That holds on the desktop, in the cloud, and on GitHub.
Do not dispatch another repository's workflow.
Follow that library's AGENTS.md for which checked-out consumers to run.
A design, a plan, a compaction summary, or workspace memory does not replace that file.
Run the gate it names, and run the consumers it names.
A push does not run that walk.

A push of dubinsky/podval-infra, opentorah/infra, or cognomath/infra runs pulumi up.
That workflow stays mode pins.
Before that push, from the infra checkout, run:

./gradlew clean build -PpodvalGradleDir=/pins-only-absent -PpulumiDir=/pins-only-absent

Do not create /pins-only-absent.
Do not push if that command fails.
A green infra CI.yaml does not count.
A green ./gradlew build or ./gradlew check without those -P flags does not count, because a present sibling is
substituted.
Do not run pulumi up as the check.

On the cloud environment Podval+OpenTorah+CognoMath the start has already pulled the latest default branch.
The staleness threshold is 0.
Do not set it.
Do not detach a clone merely to recreate origin/master.
In each other clone, and only when the shared name is not master, stop if git status --porcelain is non-empty.
Report the path and the status.
Do not stash, reset, or clean.
git ls-remote origin refs/heads/<branch>.
A non-zero exit is a failure, not an absent branch.
Empty output means the branch is absent.
Leave the clone on the default branch the platform checked out.
When ls-remote prints one SHA, report the path, the previous branch or detached SHA, and the target
origin/<branch>.
git fetch origin +refs/heads/<branch>:refs/remotes/origin/<branch>
git switch --detach origin/<branch>.
Do not git switch the local branch.
Do not merge or reset.
Do not move refs/heads/master.
Do not run layout-composites again.
A one-repository cloud session has no siblings.
includeBuild does not run, and the pins win.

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
