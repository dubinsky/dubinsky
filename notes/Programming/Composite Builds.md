Desktop checkouts under `~/Podval`, `~/OpenTorah`, and `~/CognoMath` are included with `includeBuild` when the directory
exists.
This note says which part of that is ordinary Gradle and ordinary CI, which part is local, what the platforms leave
undone, and what an agent does itself.
The state of each piece is in "Where the files are".
When one of those files changes, update that table.

* TOC
{:toc}

## What everybody does

Gradle composite builds substitute a project for a Maven module with the same group and name.
The version on the dependency line is ignored.
Gradle's description is [Composite builds](https://docs.gradle.org/current/userguide/composite_builds.html).

If the directory is absent, resolution uses the published module.
That is the normal way to depend on a released library.

Gradle once sketched source dependencies, which would have selected source that matched the requested version.
That stayed incubating.
An included build is a module you are editing, not a second spelling of the pin.
<https://blog.gradle.org/introducing-source-dependencies>

Several CI setups already check a second repository out at the branch name of the first, when that branch exists.
Bullet Train calls the paired pull requests "join PRs":
<https://github.com/bullet-train-co/checkout-repo-with-matching-branch>.
Azure Pipelines users ask for the same match, and fall back to the default branch:
<https://stackoverflow.com/questions/75749580/checkout-matching-branch-in-different-repo-if-it-exists-or-fallback-to-main>

Publishing the library, then bumping the pin in the consumer, is how a released jar sees the change.
A feature branch is how the unpublished combination is proved.

## What is special here

The default branch is not a join key.
Bullet Train and the Azure fallback treat the default branch as the branch to use when the names do not match.
Here they do not match `master`.
A pull request whose branch exists only in the triggering repository builds against the Maven Central pin.
`master` does the same.
A dependency is checked out only when it has a branch of the same name, and that name is not `master`.

The desktop layout is the other special part.
`pluginManagement` in `settings.gradle` includeBuilds `podval-gradle`, and `site-publisher` or `scalajs-gradle` where
the plugin id comes from the checkout.
`org.podval.conventions.settings` reads `.podval/composites.yml` and includeBuilds the library checkouts (`xml`,
`pulumi`, and the `site-publisher` library child) when that directory contains `settings.gradle`.
It skips `podval-gradle` and `scalajs-gradle`.
The paths are overridable with `podvalGradleDir`, `xmlDir`, `sitePublisherDir`, `pulumiDir`, and `scalajsGradleDir`.
On this machine the directories exist, so every build substitutes the checkout.
CI checks out one repository, so the directories are missing and the pins win.
Besom is not an edge.
Its `settings.gradle` still includeBuilds the Pulumi root.

Each repository carries `.podval/composites.yml` listing its own path and its direct includes.
Paths are relative to a root that stands in for `/home/dub`.
The file names the GitHub repository as well as the path, because `dubinsky/dubinsky` lives at `Podval/dub.podval.org`
and `opentorah/opentorah` lives at `OpenTorah/opentorah.org`.

```yaml
repo: opentorah/opentorah
self: OpenTorah/opentorah.org
includes:
  - repo: dubinsky/podval-gradle
    path: Podval/podval-gradle
    property: podvalGradleDir
  - repo: dubinsky/site-publisher
    path: Podval/site-publisher
    property: sitePublisherDir
  - repo: dubinsky/xml
    path: Podval/xml
    property: xmlDir
```

A repository lists only its direct includes.
The checker-out walks those files and clones each GitHub repository once.
`podval-gradle` has an empty list, spelled `includes: []`.

The checker-out is a composite Action in `dubinsky/podval-gradle`, next to `dependency-updates.yml`.

`actions/checkout` can write only under `GITHUB_WORKSPACE` (`/home/runner/work/<repo>/<repo>/`).
That directory is the synthetic `/home/dub`.
The triggering repository is checked out at `self`, dependencies at `path`, and `./gradlew` runs with
`working-directory` set to `self`.
From `OpenTorah/opentorah.org`, `../../Podval/xml` is `Podval/xml`.
From `Podval/site-publisher`, `../xml` is `Podval/xml`.
The settings plugin derives those relatives from the manifest.
`pluginManagement` paths stay in `settings.gradle`.

A weekly run builds every consumer against `master` of every included repository and keeps one GitHub issue,
`Composite build drift`, while that is red.
It is a drift alarm.
It is not the pull-request gate.
`dubinsky/podval-infra`, `opentorah/infra`, and `cognomath/infra` are private.
The public workflow cannot read them with the default token, so each of those three runs its own weekly job and comments
on the same issue.
The other thirteen repositories in the closure are public.
The workflows are on `master`.
`PODVAL_GRADLE_ISSUES_TOKEN` is an Actions secret on `dubinsky/podval-infra`, `opentorah/infra`, and `cognomath/infra`.
The public workflow does not use it.

One saved environment contains the whole closure.
How it is created, what the 24-hour pull does, and how a run is placed on it is the section "The cloud environment".
A run on that environment can open a pull request in each repository the agent changes.
<https://docs.grok.com/build/agents-window/cloud-agent/setup#multi-repo-environments>

## What the platform does not do

GitHub Actions checks out the triggering repository only.
It does not know which Gradle composites that repository has.

`actions/checkout` will not place a second repository at `../../Podval/xml` when the first repository sits at the
workspace root.
That path leaves `GITHUB_WORKSPACE`.

The `GITHUB_TOKEN` of a workflow can read the repository that contains the workflow.
It cannot read the three private infra repositories from a workflow in public `podval-gradle`.

A cloud Build clones the repositories selected for the environment, at their default branches.
The docs do not name those directories.
Listing Build on environment `Podval+OpenTorah+CognoMath` cloned the sixteen repositories as siblings under
`/agent/repos/`.
The two repositories named `infra` were checked out as `opentorah-infra` and `cognomath-infra`.
`domain-infra/besom` is inside the `pulumi` checkout.
That Build's install working directory was `/agent`, and `HOME` was `/home/ubuntu`.
It does not arrange `Podval/`, `OpenTorah/`, and `CognoMath/`.
It does not check a feature branch out in any repository except the one the task was started on.
The other clones stay on the snapshot commit.
<https://docs.grok.com/build/agents-window/cloud-agent/builds#how-builds-handle-git-state>


`repositoryDependencies` in `.cursor/environment.json` does not clone anything.
It adds git credentials only for the same GitHub owner as the primary repository.
An OpenTorah repository does not get credentials for `dubinsky/xml` that way, and a clone made only by a script is
outside the pull-request path.
<https://docs.grok.com/build/agents-window/cloud-agent/setup#repository-dependencies>

`.cursor/environment.json` is applied on its own only for a single-repo run.
A multi-repo environment uses it only when the environment's location points at that file.
<https://docs.grok.com/build/agents-window/cloud-agent/setup#environment-resolution-order>

The install script runs when the Build is prepared, before anyone has asked for a feature branch.
It cannot check the shared branch out, because it does not know the name.

## The cloud environment

Create the environment in the [Cloud Agents dashboard](https://grok.com/dashboard/cloud-agents).
**New environment**, then select the sixteen repositories listed under "Where the files are".
The saved name is `Podval+OpenTorah+CognoMath`.
A new environment starts with **environment.json location** at **None (skip environment.json)**.
Set that location to `podval-gradle/.cursor/environment.json`.
The file is on `origin/master` and sets `install` to `/agent/repos/podval-gradle/bin/layout-composites`.
A multi-repo environment reads the file only when the location points at it.
Saving starts a Build.
The environment is ready when that Build succeeds.
<https://docs.grok.com/build/agents-window/cloud-agent/configuration-in-code#how-environments-read-environmentjson>

**Update stale builds** is on.
The staleness threshold is 24 hours.
That is also the product default.
`0` pulls on every start.
Off keeps the commit the Build recorded.

A Build is a disk snapshot.
It records the default-branch commit of each repository.
Recurring Builds move those commits forward when a default branch changes, and a failed Build leaves the last success in
place.
With **Update stale builds** on, a start whose snapshot is older than the threshold pulls the latest default-branch
code.

<https://docs.grok.com/build/agents-window/cloud-agent/builds#how-builds-handle-git-state>

The repository the task starts on, when the task names a feature branch, is checked out to that branch after the Build
starts.
The other clones are still the default branch.
They stay on the snapshot commit until this pull, or a newer Build, moves them.
A present checkout is substituted into every consumer in the workspace.
The pull is what keeps that substituted `master` inside a day of the default branch.
It does not check a feature branch out in the other repositories.
The install script has already run.

A run uses this environment when the start names `Podval+OpenTorah+CognoMath`.
The [API](https://docs.grok.com/build/agents-window/cloud-agent/api/endpoints) sends that name as `env.name` and does
not also send a repository list.
Slack and Teams send `env=`, or the name in the message.
`env` takes precedence over a repository in the same message.
A Slack routing rule can map a keyword to the environment.

The [dashboard defaults](https://docs.grok.com/build/agents-window/cloud-agent/settings) are the model, the repository,
and the base branch.
There is no default environment to set.
One custom environment does not become that default.

A start that does not name an environment resolves a personal saved environment, then a team saved environment, then
`.cursor/environment.json` on a single-repository run.
Slack, GitHub, Linear, and automations use that order.
A personal environment for a repository can be that match.
A multi-repo environment is reused for later runs and automations that use the same repository group.

<https://docs.grok.com/build/agents-window/cloud-agent/configuration-in-code#environment-resolution-order>

<https://docs.grok.com/build/agents-window/cloud-agent/windows>

<https://docs.grok.com/build/agents-window/cloud-agent/setup#multi-repo-environments>

An agent start can create the first saved environment for one repository from the committed file.
That environment is the one repository, and the pins win.
Grok Bot does not send the name.
The prompt that tells that Bot to read this section is [[Grok#Remote development Bot]].
After a run, hover the repository name on the agent page to see which environment it used.

<https://docs.grok.com/build/agents-window/cloud-agent>

Start the agent yourself when the start is this environment.
In the [Cloud Agents dashboard](https://grok.com/dashboard/cloud-agents), open `Podval+OpenTorah+CognoMath`, open
**Builds**, and start an agent from a Build.
That start is this environment.
In the desktop app, **Cloud** under the agent input starts a cloud run.
The [web app](https://cursor.com/agents) and the Agents Window choose a repository in the project picker, under
**Cloud**.
The product docs do not name a control in that picker that selects this environment.
On GitHub, comment `@cursor` on the issue or pull request.
The documented comment options are `worker=` and `machine=` for My Machines, and `pool=`, `self_hosted=true`, and `sh=1`
for a pool.

<https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/my-machines>

<https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool>

A GitHub comment has no documented `env=`.
A comment that does not name this environment uses the resolution order above.

## What the agent does

The platform will not join the repositories.
The agent does.

The instruction is the section "Composite builds" in `~/.grok/rules/account-rules.md`.
That file is what gets pasted under **Customize → Rules** in the [web app](https://cursor.com/agents) and in the desktop
app.
The paste is the whole file, so the composite-build section is not the only text in the account rule.
Which programs read the file, and which read the paste, is [[Grok]].

Nothing copies the file into the paste.
Replacing the paste is a manual edit of **Customize → Rules**.

An `AGENTS.md` line that names a file outside the repository does not load that file.
Pointing every `AGENTS.md` at this note fails on a VM that has not opened `dubinsky/dubinsky`.
Repository `AGENTS.md` files do not each carry a copy.
The file is tracked with yadm in the private repository `dubinsky/dotfiles`.

This is the text of that section:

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


## A library with many consumers

`podval-gradle` is includeBuilt by almost every repository in the closure.
`site-publisher` is includeBuilt by the sites.
`xml` is includeBuilt by `site-publisher` and by `opentorah.org`.
`pulumi` is includeBuilt by the three infra repositories.
A change in one of those is not a change in every consumer.

On the desktop, and in the cloud environment once the clones exist, a present checkout is substituted into every
consumer in that workspace.
That includes consumers the agent is not editing.
The agent's edit of a site is compiled against the library checkout, which may be ahead of the pin.

CI does not do that.
A branch `foo` on `xml` changes CI of `site-publisher` only when `site-publisher` also has `foo`.
The other consumers stay on the published pin.
Their `master` must keep compiling against that pin until the library is published and the pin is bumped.

So the agent branches a consumer only when that consumer's sources have to change, or when that consumer is the one
whose behavior is being proved.
It does not open `foo` on every site because `xml` changed.
The weekly alarm is the run that builds every consumer against `master` of the library.
A break shows up there as the one drift issue, not as a red pull request on every consumer.

The order for a breaking library change is: the library branch, the same branch on only the consumers that must change,
prove those pull requests, publish the library, bump the pins, then merge the consumers.
Merging a consumer that does not compile against the old pin turns `master` red, and it should.

## Where the files are

| Piece | Path | State |
|---|---|---|
| Manifest | `.podval/composites.yml` in each repository of the closure | on origin/master |
| Checkout Action | `dubinsky/podval-gradle/.github/actions/composite-checkout` | on origin/master at `5d3ea32356ac650c652d9db8ed2af362a95b4270` |
| Public weekly workflow | `dubinsky/podval-gradle/.github/workflows/composite-integration.yml` | on origin/master, pinned at `5d3ea32356ac650c652d9db8ed2af362a95b4270` |
| Private weekly workflows | the same file name in `dubinsky/podval-infra`, `opentorah/infra`, `cognomath/infra` | on origin/master, pinned at `5d3ea32356ac650c652d9db8ed2af362a95b4270` |
| Install script | `podval-gradle/bin/layout-composites` | on origin/master, in `6956d6df106959b95762a7635c450b334ca1bdc3` |
| Environment file | `podval-gradle/.cursor/environment.json` | on origin/master. The dashboard location points at this file. |
| Rule file | `~/.grok/rules/account-rules.md` | Tracked with yadm in private `dubinsky/dotfiles`. The paste under **Customize → Rules** is this file. |
| Cloud environment | `db97a754-f2ae-11f1-b7dd-16e7ca6d3c6c` | Saved as `Podval+OpenTorah+CognoMath`, with all sixteen closure repositories. Update stale builds is on, with a threshold of 24 hours. |

The install script lists each clone as `owner/name` and an absolute path.
It also searches `/agent`, because a Build that runs the script from `/agent/repos/podval-gradle` does not see those
clones under `HOME`.
The script reads `property` from each include, derives the relative path from `self` and `path`, and writes
`$HOME/.gradle/gradle.properties` only when that relative does not land on the clone.
On the sibling layout the written names are still `podvalGradleDir`, `xmlDir`, `sitePublisherDir`, and `pulumiDir`, each
an absolute path under `/agent/repos`.
`scalajsGradleDir` stays unset.
On the desktop the script still leaves the file alone.
A key the script owns sits under a full-line comment `# layout-composites <key>`.
A key without that comment is left in place.
The nested `settings.gradle` under `pulumi/domain-infra/besom` is not an edge, because those relatives already land on
both layouts.
`.cursor/environment.json` sets `install` to `/agent/repos/podval-gradle/bin/layout-composites`.
The multi-repo environment uses that file only after its environment.json location points at it.
That location points at this file.
The file is on origin/master.
<https://docs.grok.com/build/agents-window/cloud-agent/builds>

The closure is every git repository on an `includeBuild` edge.

Podval, under `dubinsky/`: `podval-gradle`, `xml`, `site-publisher`, `scalajs-gradle`, `pulumi`, `cross-compile-example`,
`gphoto-sync`, `dubinsky` (the `dub.podval.org` checkout), `www.podval.org`, `podval-infra`.

OpenTorah, under `opentorah/`: `opentorah`, `alter-rebbe.org`, `chumashquestions.org`, `infra`.

CognoMath, under `cognomath/`: `mathworlds-site`, `infra`.

Outside the closure: `homelab`, the facsimile trees, `htrpipe`, and `Keys`.

`site-publisher` does not includeBuild `opentorah`.
Only `cross-compile-example` includeBuilds `scalajs-gradle`.

## Rejected

- Checking `master` of every dependency out on every pull request.
  An unpublished `podval-gradle` commit would change every consumer's CI while those consumers still pin `0.5.0`.
- `me.champeau.includegit`.
  It does not work for `pluginManagement { includeBuild }`.
  <https://melix.github.io/includegit-gradle-plugin/latest/index.html>
- Git submodules.
  A submodule SHA is a second pin beside the Maven version.
- A meta-repository whose only job is `includeBuild`.
- Snapshots on GitHub Packages.
- One monorepo.
  See [[Monorepo]].
