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
That is the published graph.
`master` CI is not that graph.
A feature branch is how the unpublished combination is proved.

## What is special here

The default branch is not a join key.
Bullet Train and the Azure fallback treat the default branch as the branch to use when the names do not match.
Here they do not match `master`.
`master` is not a join key.
Ordinary CI of the repository that is running is the source graph.
That graph is the consumer commit plus `origin/master` of each include, unless that include has the same non-master
branch on the canonical repository, in which case that branch tip wins.
A pull request whose branch exists only in the triggering repository builds against that `origin/master`, not against
the Maven pin.
`master` does the same.
A dependency is checked out at the join tip only when it has a branch of the same name, and that name is not `master`.
Otherwise it is checked out at `origin/master`.

The layout is the other special part.
Group directories are siblings.
Each repository is a direct child of one group.
The parent of the groups is the home directory.
On GitHub Actions that parent is `GITHUB_WORKSPACE`.
On this machine the groups are `Podval`, `OpenTorah`, and `CognoMath` under `/home/dub`.
`Devsy` and `HoTT` are further group directories on this machine, and they are outside this closure.
A path in the manifest is `group/name`.
The group and the name are not an allow-list.

`pluginManagement` in `settings.gradle` includeBuilds the conventions checkout, and the publisher or scalajs checkout
where the plugin id comes from the checkout.
`org.podval.conventions.settings` reads `.podval/composites.yml` and includeBuilds the library checkouts named there
when that directory contains `settings.gradle`.
It skips the conventions checkout and the scalajs checkout, because those are included from `pluginManagement`.
On this machine those properties are `podvalGradleDir`, `xmlDir`, `sitePublisherDir`, `pulumiDir`, and
`scalajsGradleDir`.
On this machine the directories exist, so every build substitutes the checkout.
CI of a composite caller checks the includes out at `origin/master`, or at the join tip.
The pins win when the mode is `pins`, when the release workflow checks out only the tag, when a Pages workflow uses
`actions/checkout` alone, and when a cloud session has one repository.
Besom is not an edge.
Its `settings.gradle` still includeBuilds the Pulumi root.

Each repository carries `.podval/composites.yml` listing its own path and its direct includes.
The file names the GitHub repository as well as the path, because the directory name can differ from the repository
name.
On this machine `dubinsky/dubinsky` lives at `Podval/dub.podval.org` and `opentorah/opentorah` lives at
`OpenTorah/opentorah.org`.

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
That directory is the parent of the groups.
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
How it is created, what the pull does, and how a run is placed on it is the section "The cloud environment".
A run on that environment can open a pull request in each repository the agent changes.
<https://docs.grok.com/build/agents-window/cloud-agent/setup#multi-repo-environments>

## What the platform does not do

Stock `actions/checkout` checks out the triggering repository only.
It does not know which Gradle composites that repository has.
That was ordinary CI before the re-pin.
After the re-pin, ordinary CI of the repository that is running uses the checkout Action and checks the includes out.
A library push still does not start another repository.
The `GITHUB_TOKEN` of a workflow cannot start a workflow in another repository, and it is not given a credential that
can.

`actions/checkout` will not place a second repository at `../../Podval/xml` when the first repository sits at the
workspace root.
That path leaves `GITHUB_WORKSPACE`.

The `GITHUB_TOKEN` of a workflow can read the repository that contains the workflow.
It cannot read the three private infra repositories from a workflow in public `podval-gradle`.

Grok Build prepares a Cloud Agent Build before the agent starts.
That Build is what this note means by the platform.
It is not GitHub Actions, and it is not `layout-composites`.

The Build clones the repositories selected for the environment, at their default branches, as sibling directories.
It does not create the group directories.
The product docs do not name the parent of those siblings, and they do not name how each directory is spelled.
On the listing Build of environment `Podval+OpenTorah+CognoMath` the parent was `/agent/repos/`.
A sibling directory cannot hold two checkouts of the same name.
Two of the selected repositories are both named `infra`, `opentorah/infra` and `cognomath/infra`.
On that Build the directories were `opentorah-infra` and `cognomath-infra`.
Grok Build chose those names.
`podval-gradle` does not.
`domain-infra/besom` is inside the `pulumi` checkout.
That Build's install working directory was `/agent`, and `HOME` was `/home/ubuntu`.

`layout-composites` does not look a clone up by the directory name Grok Build picked.
It walks `/agent`, the home directory, and the directory it was started in, for a `.git` next to a `settings.gradle`.
For each one it reads `git remote get-url origin` and turns that URL into `owner/name`.
`git@github.com:opentorah/infra.git` is `opentorah/infra` when the directory is `infra` and when it is `opentorah-infra`.
The manifest's `repo` is that same `owner/name`.
The manifest's `path` is the group layout, `OpenTorah/infra`, which is not the directory Grok Build created.

The script joins that group's relative path onto the consumer's real directory.
From `OpenTorah/infra` the relative path of `Podval/pulumi` is `../../Podval/pulumi`.
From `/agent/repos/opentorah-infra` that resolves to `/agent/Podval/pulumi`.
The clone whose origin is `dubinsky/pulumi` is `/agent/repos/pulumi`.
Those two paths differ, so the script writes `pulumiDir=/agent/repos/pulumi` into `$HOME/.gradle/gradle.properties`.
Gradle reads that file from any working directory.
The agent runs Gradle in the directory Grok Build created.

A symlink under `$HOME` is not on a relative path resolved from `/agent/repos/<name>`.
Two groups that both have a checkout named `infra` would also both want the one sibling `/agent/repos/infra`.
The absolute property is what the script writes.
That is the current behavior, not a change still to make.

The Build does not check a feature branch out in any repository except the one the task was started on.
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
The file is on `origin/master` and sets `install` to `/agent/repos/podval-gradle/bin/cloud-install`.
`bin/cloud-install` installs Temurin 25 at `/usr/lib/jvm/temurin-25-jdk-amd64` for Gradle's `/usr/lib/jvm` probe and
then runs `layout-composites`.
A Build must succeed before new agent VMs have that JDK.
A multi-repo environment reads the file only when the location points at it.
Saving starts a Build.
The Build clones the selected repositories as siblings.
How a renamed directory is still found is the section above.
The environment is ready when that Build succeeds.
<https://docs.grok.com/build/agents-window/cloud-agent/configuration-in-code#how-environments-read-environmentjson>

**Update stale builds** is on.
The staleness threshold is 0.
The product default is 24 hours.
`0` pulls the latest default-branch code on every start.
Off keeps the commit the Build recorded.

A Build is a disk snapshot.
It records the default-branch commit of each repository.
Recurring Builds move those commits forward when a default branch changes, and a failed Build leaves the last success in
place.
With **Update stale builds** on and the threshold at 0, a start pulls the latest default-branch code.

<https://docs.grok.com/build/agents-window/cloud-agent/builds#how-builds-handle-git-state>

The repository the task starts on, when the task names a feature branch, is checked out to that branch after the Build
starts.
The other clones are still the default branch.
They stay on the snapshot commit until this pull, or a newer Build, moves them.
A present checkout is substituted into every consumer in the workspace.
The pull runs on every start, so a substituted dependency is the default branch as of that start.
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
A comment that starts an agent, and does not name this environment, uses the resolution order above.
An `@cursor` mention on a pull request an agent already opened is a follow-up to that agent.
It keeps the environment of that start.
How a review comment reaches that agent is [[Grok#Reviewing the pull request]].
The implementation prompt in [[Grok#Implementation review]] subscribes the agent the Bot starts.
A later review comment then arrives with no `@cursor`.
A start whose prompt does not contain that paragraph still needs the mention.

## Cloud Agents API

A script that creates this environment, or starts an agent on it, uses a Cursor API key.
Create it at <https://grok.com/dashboard/api-keys>.
That page offers two kinds.
**Grok API** is a model key.
It starts with `xai-` and it calls `https://api.x.ai`.
`~/Podval/Keys/xai.key` is that kind, exported as `XAI_API_KEY`.
**Cursor** is the kind this script uses.
Give that key the **Agents** permission.
Leave **Cursor CLI and SDK** off.
That permission signs `cursor-agent` and the SDK in as you.
It does not sign in the `grok` terminal, and this desktop does not run either.
The key is not a Cursor session token, and it is not a GitHub token.

The host is `https://api.cursor.com`.
Send the Cursor key as the Basic username with an empty password, or as a Bearer token.
A Grok API key is rejected there.
The reference is [API keys](https://docs.grok.com/build/agents-window/security/api-keys) and
[Cloud Agents API](https://docs.grok.com/build/agents-window/cloud-agent/api/endpoints).

On this machine the file is `~/Podval/Keys/grok-build-api.key`, mode 600.
It is not a git checkout and not an `.envrc` export.
[[Keys]] lists it.
Do not paste it into **Customize → Rules**, into `account-rules.md`, or into the release skill.
A Cloud Agent does not need this key to be the agent.
The desktop reads the file when it calls the API.

`POST /v1/environments` creates the saved environment.
The body is either inline `environmentJson` or `repoFile` pointing at `podval-gradle/.cursor/environment.json`.
`POST /v1/agents` with `env.type` set to `cloud` and `env.name` set to `Podval+OpenTorah+CognoMath` starts an agent on
it and does not send the repository list.
The same key can start a Build.
A key whose text starts with `grok_` is rejected on the secrets endpoints (`403 key_not_supported`).
The key in this file is that form, so the script cannot set environment secrets with it.
Set those in the Cloud Agents dashboard.
It does not write **Customize → Rules**.
It does not create the GitHub environment `publish`.

## What the agent does

The platform will not join the repositories.
The agent does.

The instruction is the section "Composite builds" in the account rules.
The original is `~/.grok/rules/account-rules.md`.
The published copy is [[grok/rules/account-rules#Composite builds]].
That file is what gets pasted under **Customize → Rules** in the [web app](https://cursor.com/agents) and in the desktop
app.
The paste is the whole file, so the composite-build section is not the only text in the account rule.
Which programs read the file, and which read the paste, is [[Grok]].

Nothing copies the file into the paste.
Replacing the paste is a manual edit of **Customize → Rules**.

An `AGENTS.md` line that names a file outside the repository does not load that file.
Pointing every `AGENTS.md` at this note fails on a VM that has not opened `dubinsky/dubinsky`.
Repository `AGENTS.md` files do not each carry a copy.
The original is tracked with yadm in the private repository `dubinsky/dotfiles`.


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

CI does not substitute whatever commit happens to be on a developer's disk.
When that CI runs, it checks out `origin/master`, or the join tip.
A branch `foo` on `xml` changes CI of `site-publisher` only when `site-publisher` also has `foo`.
The feature tip is checked out only when the consumer has that branch.
A consumer that does not have the feature branch compiles `origin/master` of the dependency when that consumer's own CI
runs, not the published coordinate.
A library push does not start that CI.
"No automatic fan-out" is where the weekly alarm is the unattended sweep, documentation commits included, once a week,
and where a push does not start consumers.

So the agent branches a consumer only when that consumer's sources have to change, or when that consumer is the one
whose behavior is being proved.
It does not open `foo` on every site because `xml` changed.
It does not open the shared branch on every site because a library changed.

A compatible library change is a merge to the library only.
Consumers pick it up when their own source-graph CI next runs, on the desktop on the next detach or cloud pull, and on
the weekly sweep if nothing else has built them.
There is no pin bump.
There is no dispatch.
Their already-published releases stay valid when the pins-only gate of that older commit still passes.
The release skill is how a new consumer release proves the published graph.
Until that consumer runs, its last green check is stale.
That stale green is accepted.

A breaking library change still uses one feature-branch name.
The library and the consumers whose sources must change land close together.
GitHub joins that branch where it exists and uses `origin/master` where it does not, on the CI of the repository that is
running.
If the library merges first, a consumer that does not have the branch goes red on its next source-graph run: its own CI,
or the weekly sweep.
The library push does not start that run.
The red window, once a run happens, is accepted.
It ends when the consumer commits land, or when the library's break is reverted.
It is not papered over with a pin.
Consumers that do not need a source change are not branched.
The agent follows the library's `AGENTS.md` for the checked-out consumers of the change it is making.

The weekly issue is the unattended signal, including for site generation and the private infra repositories.
A red site leg there is a source-graph failure of site generation.
It does not fail the library's master CI and it does not fail the Pages deploy.

Nothing on the desktop, in the cloud, or on a push walks every consumer and rebuilds it.
`site-publisher`, `podval-gradle`, `pulumi`, `scalajs-gradle`, and `xml` each say in their own `AGENTS.md` which
checked-out consumers an agent runs before it calls a change done.
GitHub CI does not read those files.
"No automatic fan-out" is that weekly alarm, and a push does not start those consumers.

## No automatic fan-out

A library commit does not start a consumer's build.
That holds on the desktop, in the cloud, and on GitHub.

The agent making the change is the one who can read the library's `AGENTS.md`.
`podval-gradle` says a documentation-only change does not need the consumers.
`site-publisher` says a publisher-code change is not done until each checked-out site has run the gate in that site's
`AGENTS.md`.
`xml`, `pulumi`, and `scalajs-gradle` each name their own consumers and their own kind of change.
The agent runs those gates.
A push does not.

An automatic walk cannot tell those commits apart.
A documentation commit on `podval-gradle` would rebuild `scalajs-gradle`, about 25 minutes of `./gradlew build` with no
Gradle cache, and the other public compile consumers.
The same walk on the desktop or in the cloud would also rebuild the sites `site-publisher` names.

Once the checkout action resolves `origin/master`, a consumer's own CI compiles against that commit when that CI runs.
Until the consumer is pushed, or a pull request is opened there, its last green run is from before the library commit.
The weekly alarm is the unattended run that still builds every consumer against those masters, documentation commits
included, once a week.
That weekly cost is accepted.
The same cost on every library push is not.

Dispatching another repository's workflow would need a credential that can start Actions in `dubinsky` and `opentorah`
and cannot read `dubinsky/podval-infra`, `opentorah/infra`, or `cognomath/infra`.
That credential is not being created.
The `GITHUB_TOKEN` of a workflow cannot start a workflow in another repository, and it does not have to.

## Two resolutions

`includeBuild` and the published coordinate are two resolutions of one dependency.
One Gradle run proves one of them.

The source resolution compiles against the commit in the included checkout.
Substitution matches group and name.
The version on the dependency line is ignored.
Gradle does not consider published versions during resolution while that substitution is on.
A configuration can turn the substitution off with `resolutionStrategy.useGlobalDependencySubstitutionRules = false`.
This closure does not use that flag.
It omits the checkout instead, by pointing the `*Dir` property at a path that has no `settings.gradle`.
The release skill does that for the release gate and for the desktop upload.
<https://docs.gradle.org/current/userguide/composite_builds.html>

The published resolution is the coordinate written in the build.
The POM of a published consumer still names that coordinate.
A class file compiled against a method that exists only in the included checkout fails for a build that resolves the
published module.

A dependency commit is compatible with a consumer release when that consumer's gate passes with the checkout omitted.
A commit being ahead of the pin is not, by itself, an incompatibility.
A changelog line is not the test.

`includeBuild` substitutes the commit that is checked out.
That substitution is stronger than the published coordinate.
On the desktop, a dependency the agent is not editing is `origin/master`, or the shared non-master branch tip.
The agent does not move `refs/heads/master`.
The repository the task is editing stays on its branch, which may contain commits that are not on `origin/master`.
In the multi-repo cloud environment the included directory starts as the default-branch commit the start pulled.
The agent detaches it to the join tip only when `git ls-remote` prints that branch.
The staleness threshold is 0.
That is why the agent does not detach merely to recreate `origin/master`.
A one-repository cloud session has no sibling checkout, so the published coordinate wins.

## What the other layouts are buying

A monorepo that develops on one trunk makes the tip the only version of internal code.
There is no version number for an in-house dependency.
Google's live-at-HEAD and the monorepo description on trunkbaseddevelopment.com get that by sharing source instead of
linking a binary that was built earlier.
One commit can change a library and the callers together.
<https://trunkbaseddevelopment.com/monorepos/>

Two Sigma calls the same practice head-to-head: the tip of a component is built with the tip of what it depends on, and
with the tip of what depends on it.
Their write-up is why the break stays hidden when the two sides accumulate changes in separate repositories.
They use one repository so the integration is one commit.
<https://www.twosigma.com/insights/introduction-to-head-to-head-development-part-1>

Many repositories can follow the tip as well.
The reproduction key is then the set of commits the run resolved, not the consumer's commit alone.
Ittai Zeidman's BazelCon 2018 talk treats that recorded set as how a many-repo build stays reproducible while it depends
on HEAD.
<https://www.youtube.com/watch?v=2gNlTegwQD4>

Maven SNAPSHOTs are the repository-manager form of "latest."
HubSpot published internal libraries that way and set the snapshot update policy to always, so every build saw the
newest binary, and every build fetched snapshot metadata for every one of those libraries.
A released artifact that depends on a SNAPSHOT can change without a version change.
Central versions here cannot be replaced, and a push to `master` is not a release.
<https://product.hubspot.com/blog/speeding-up-maven-snapshots>

Join-by-branch-name is the stand-in for one commit while the work is unfinished.
Bullet Train and the Azure fallback use the default branch when the names do not match.
The fallback when the join names do not match is `origin/master` of the canonical dependency.
Pins stay for a release, a tag checkout, `pulumi up`, Pages `actions/checkout`, and a one-repository cloud session.

## What the pin fallback costs

The pin fallback is what keeps a consumer `master` publishable, and what keeps one library commit from reddening every
consumer with no commit of its own.
The price is that GitHub CI of `master`, and of a pull request whose branch is not on the dependency, does not compile
against a library change that is already on the library's `master`.
That price is what ordinary CI of the repository that is running no longer pays.

Following `origin/master` instead has four consequences.

There is no atomic commit across these repositories.
They sit in three GitHub organizations, and `dubinsky/podval-infra`, `opentorah/infra`, and `cognomath/infra` are
private.
A public workflow cannot check those three out.
If a breaking library change reaches `master` before the consumers that must change, the next run of those consumers is
red until their own commits land.
Nothing starts that run from the library push.
The weekly alarm is the run that still happens on its own.
The pin fallback would keep that window on the feature branch.

A consumer's own CI can stay green across a library push until that consumer runs again, or until the weekly alarm.
Starting the consumer from the library push was considered and rejected.
The reason is "No automatic fan-out".

A consumer commit stops being a complete description of the build.
Checking the same consumer out next week compiles it against a new dependency tip unless the run recorded the dependency
SHAs it resolved.
That recorded set is the reproduction key.
A lockfile commit on every library push would be a pin bump under another name.

A fork pull request has to keep resolving the canonical repositories.
A branch that exists only on the fork is not a checkout of the dependency.
Building the fork against the canonical `origin/master` is the same fallback as any other pull request.
Letting the fork choose the dependency SHA is not.

Three choices follow from that.

Published pins on GitHub, and the present checkout on the desktop and in the multi-repo cloud environment.
This is what the checkout action did for ordinary CI of the repository that is running.
`master` of a consumer stays a commit the pins-only release gate can publish.
Under that choice, GitHub does not see a finished library change until the pin moves.

`origin/master` on the CI of the repository that is running, with a same-named feature branch still winning, is what the
action does.
A library push does not start the other repositories.
The cost that is accepted is a stale green run on a consumer that has not itself been built since the library moved.
The cost that is not accepted is rebuilding every consumer on every library push.
A release stays on the published resolution, which the release skill already runs with the checkout omitted.
A pins-only failure does not fail `master` CI.
A source-resolution failure does not, by itself, forbid publishing an older consumer that still passes the pins-only
gate.

`origin/master` on the desktop and in the cloud, and published pins on GitHub, is not chosen.
Consumer `master` would stay publishable.
GitHub would stay behind the checkout.

Publishing a new Central or Portal version on every push to `master` was not chosen.
One repository for the closure was not chosen.

## Where the files are

| Piece | Path | State |
|---|---|---|
| Manifest | `.podval/composites.yml` in each repository of the closure | on origin/master |
| Checkout Action | `dubinsky/podval-gradle/.github/actions/composite-checkout` | on origin/master |
| Public weekly workflow | `dubinsky/podval-gradle/.github/workflows/composite-integration.yml` | on origin/master. The unattended sweep, including documentation commits, once a week. |
| Private weekly workflows | the same file name in `dubinsky/podval-infra`, `opentorah/infra`, `cognomath/infra` | on origin/master. The same unattended sweep. |
| Install script | `podval-gradle/bin/cloud-install` | on origin/master |
| Environment file | `podval-gradle/.cursor/environment.json` | on origin/master. The dashboard location points at this file. |
| Rule file | `~/.grok/rules/account-rules.md` | Tracked with yadm in private `dubinsky/dotfiles`. The paste under **Customize → Rules** is this file. The published copy is [[grok/rules/account-rules]]. |
| Cloud environment | `Podval+OpenTorah+CognoMath` | All sixteen closure repositories. Update stale builds is on, with a threshold of 0. |

Ordinary CI `uses:` lines are pinned to the source-graph commit once that commit is what the callers name.
Until those lines move, the old pin is still `pins` on `master`.

The install script lists each clone as `owner/name` and an absolute path.
It also searches `/agent`, because a Build that runs the script from `/agent/repos/podval-gradle` does not see those
clones under `HOME`.
The script reads `property` from each include, derives the relative path from `self` and `path`, and writes
`$HOME/.gradle/gradle.properties` only when that relative does not land on the clone.
How that comparison treats a directory Grok Build renamed is the section "What the platform does not do".
On the sibling layout the written names are still `podvalGradleDir`, `xmlDir`, `sitePublisherDir`, and `pulumiDir`, each
an absolute path under `/agent/repos`.
`scalajsGradleDir` stays unset.
On the desktop the script still leaves the file alone.
A key the script owns sits under a full-line comment `# layout-composites <key>`.
A key without that comment is left in place.
The nested `settings.gradle` under `pulumi/domain-infra/besom` is not an edge, because those relatives already land on
both layouts.
`.cursor/environment.json` sets `install` to `/agent/repos/podval-gradle/bin/cloud-install`.
`bin/cloud-install` installs Temurin 25 at `/usr/lib/jvm/temurin-25-jdk-amd64` for Gradle's `/usr/lib/jvm` probe and
then runs `layout-composites`.
A Build must succeed before new agent VMs have that JDK.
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

- Checking `master` of every dependency out on the CI of the repository that is running.
  This is not a rejection.
  The costs, and the fact that ordinary CI of that repository now pays them, are in "What the pin fallback costs".
  A library push does not start the other repositories.
- `me.champeau.includegit`.
  It does not work for `pluginManagement { includeBuild }`.
  <https://melix.github.io/includegit-gradle-plugin/latest/index.html>
- Git submodules.
  A submodule SHA is a second pin beside the Maven version.
- A meta-repository whose only job is `includeBuild`.
- Snapshots on GitHub Packages.
  A snapshot is a changing artifact under a fixed version.
  HubSpot's experience with an always-update policy is the cost, linked above.
  Central is not a cache of `master`.
- One monorepo.
  See [[Monorepo]].
  The closure is three GitHub organizations, public and private, with separate release cadences.
  Live-at-HEAD gets its atomic commit from one repository, as trunkbaseddevelopment.com and the Two Sigma note describe.
  That atomic commit is what this layout does not have.
