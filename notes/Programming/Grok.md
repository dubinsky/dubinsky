The desktop TUI and the desktop GUI share rules, skills, and memory on this machine.
The web app, Cloud Agents, and Grok Bot do not.

## Desktop

The TUI is `grok`.
The GUI is the Grok Build editor (`cursor-bin`).

Both read and write:

- `~/.grok/rules/`
- `~/.grok/skills/`
- `~/.grok/memory-v2/`

A desktop session on 2026-12-10 loaded all three and wrote memory into that tree.
Switching from the TUI to the GUI and back is those files.

The chat stays in the program that started it.
TUI sessions are `~/.grok/sessions/`.
A desktop GUI session is under `~/.grok/agent-host/sessions/`.

`~/.agents/skills/` is on both.
`~/.cursor/skills/` is empty on this machine.

The TUI does not read account user rules under **Customize → Rules**.
The desktop GUI reads those and `~/.grok/rules/`.

## Web, Cloud Agents, and Grok Bot

These do not read `~/.grok/rules/` or this machine's memory.

The web app and Cloud Agents read the account user rules under **Customize → Rules**, and a committed `AGENTS.md` when
that repository is open.
An `AGENTS.md` line that names a file outside the repository does not load that file.
They do not read `~/.grok/rules/` or `~/.grok/skills/`.

## What is pasted

The web app is <https://cursor.com/agents>.
Open **Customize** in the sidebar, then **Rules**.
That box (<https://cursor.com/customize/rules>) is the account user rules.

The desktop app has the same box.
The web app and Cloud Agents read it.
The product's description of that box is [User rules](https://docs.grok.com/build/agents-window/rules#user-rules).
[Team rules](https://grok.com/dashboard/rules) are a different page, for a Team or Enterprise plan.

Paste two texts there.
Nothing copies a file into that box.
Replacing a paste is a manual edit there.

The whole file `~/.grok/rules/account-rules.md`.
The TUI reads that file.
The desktop GUI reads the file and the paste, so that text is loaded twice.
The filesystem section is in that file.
A Cloud Agent sees it when the paste is replaced with the file.

The whole file `~/.grok/skills/release/SKILL.md`.
`## Upload` applies on the desktop.
A library is `podvalCentral=true`.
A Portal plugin applies `com.gradle.plugin-publish` and does not set that.
The variables are the ones direnv already exported.
`## GitHub` applies to Grok Web and to a Cloud Agent.
Publication starts when the agent pushes the annotated tag.
`publish-tag.yaml` runs on that push and holds no secrets.
`publish-from-tag.yaml` is loaded from the default branch and does the upload.
The agent does not dispatch.
Remote publication is not running until a cloud agent completes one, and that section says so.
The desktop TUI and GUI load the skill from `~/.grok/skills/`.
The web app and Cloud Agents load the paste.

The release paste is loaded on every session.
It applies when a release is requested in a library checkout.
That limit is the start of the pasted text, before the steps.

Published copies, kept byte for byte with those originals, are [[grok/rules/account-rules]],
[[grok/skills/release/SKILL]], and [[grok/rules/published-copies]].
The desktop rule `~/.grok/rules/published-copies.md` copies them when this vault is checked out.
It does not pretty-print them, and it does not update the paste.

A Cursor API key for the Cloud Agents API is not one of those pastes.
Where it is created, where the file goes, and which calls it makes are [[Composite Builds#Cloud Agents API]].

A committed `AGENTS.md` is not pasted.
It loads with the repository.

Grok Bot does not run Grok Build's rule and skill discovery.
Its skills are a private library saved from chat.
Its memory is per Bot.
Grok Bot is not given `account-rules.md` or the release paste.
A coding request is handed to a Cloud Agent.
That agent reads **Customize → Rules** and that repository's `AGENTS.md`.

## Remote development Bot

Paste this into the Grok Bot that does remote development.
Send the paste by itself.
It names [[#Remote work]] and [[Composite Builds#The cloud environment]].
The Bot can read `dubinsky/dubinsky` through GitHub when it is asked to.
See [[Obsidian#This vault]].

The standing report for a publish environment wait is a Grok Bot routine, not this fence.
It covers Publish from tag and Publish on dubinsky/xml, dubinsky/site-publisher, dubinsky/podval-gradle,
dubinsky/pulumi, dubinsky/scalajs-gradle, and opentorah/opentorah.
The routine posts the repository, the run, the numeric job id, and the job, and links the run.
It does not approve.
It does not start the continuation in the block below.
A release-agent report starts the existing watch.
The continuation starts only when that watch sees the run ready, or when Leonid says the run succeeded, including when
the routine has also posted about the same run.
The routine is a separate paste from this block.
If the Bot's GitHub connection cannot be read-only, that connection can approve a pending deployment as dubinsky,
because prevent_self_review is false on these environments.
The routine's test must not add an approval.

```
Save this whole message as your skill or memory, replacing any earlier copy, and follow it instead of summarizing it.

You handle remote development for the repositories in dubinsky/dubinsky.

Read these two sections on master of github.com/dubinsky/dubinsky and follow them:

- notes/Programming/Grok.md, section "Remote work"
- notes/Programming/Composite Builds.md, section "The cloud environment"

Every Cloud Agent you start names the environment Podval+OpenTorah+CognoMath.
When a release agent reports that a caller job is waiting on the publish environment, watch that Publish from tag run until it finishes.
Do not ask Leonid to report the result.
A Portal run is ready when portal succeeded and resolve was not skipped.
A Central run is ready when upload and publish both succeeded.
When the run is ready, start a Cloud Agent on Podval+OpenTorah+CognoMath in that repository with a prompt that names the repository and x.y.z and tells it to continue that release from the GitHub section through the POM check and the consumer pin pull requests.
Do not start that agent while a job is still waiting on approval.
If the run failed, report the failure and stop.
When Leonid says the publish run for library <repository> version x.y.z succeeded, or that its repo1 POMs should be checked, start that same agent.
A message from the publish-environment routine is not a release-agent report.
Do not start the continuation from that message.
Do not approve.
A release-agent report still starts the existing watch of that run, even if the routine also posted about the same run.
Do not add a second watch.
```

## Remote work

`/design` and `/execute-plan` are skills on this desktop.
Grok Bot does not load them.

The remote loop is this section.
Decide the task with Grok Bot.
Start an agent to write the plan.
Discuss that plan.
Start an agent to implement it and open the pull requests.
Each of those starts names the environment `Podval+OpenTorah+CognoMath`.
How a start is placed on that environment is [[Composite Builds#The cloud environment]].

The Cloud Agent that plans or implements reads **Customize → Rules** and that repository's `AGENTS.md`.
The branch join is in that paste.
The Bot does not receive the paste.

Starting the agent yourself is the same loop when the start is that environment.
In Grok Build, open the environment in the Cloud Agents dashboard and start an agent from a Build.
On GitHub, an `@cursor` comment has no documented way to name the environment.
The Grok Build steps, and what a GitHub comment can name, are [[Composite Builds#The cloud environment]].

### Plan review

The plan start returns the plan and stops.
Discussion of that plan is the review.
The plan prompt does not ask for `/review`, a reviewer subagent, or revision until a reviewer reports nothing.
`/review` selects a code-review agent.
The built-in list is [Agent skills](https://docs.grok.com/build/agents-window/skills).
A revise-until-clean loop would settle open choices before the discussion.
`/design` runs that loop on the desktop with a separate reviewer.
The Cloud Agent does not load that skill.

### Implementation review

`/execute-plan` has a separate reviewer read the diff before a desktop run is finished.
A Cloud Agent that only writes the change and opens the pull request leaves that diff unreviewed.
The author rereading its own diff is a weaker check than a separate review agent.

Copy the following paragraph into the implementation agent's prompt.
Copy it as written.
The plan prompt does not contain it.
A release is not that prompt.
`Release <library>'s next version.` does not get this paragraph.
Do not run `/review` for a release commit.
Do not put a review write-up in that pull request.
A start from the Cloud Agents dashboard does not read this section.
That prompt contains the paragraph only when the paragraph is pasted into it.
An `@cursor` comment that starts an agent cannot name `Podval+OpenTorah+CognoMath`.
The paragraph is not added on that path.

```
Before opening the pull request, run /review so a separate review agent reads the diff.
Fix the bugs from that review.
Run /review once more.
Stop after that second /review.
Do not keep looping until the reviewer reports nothing.
Open the pull request, list that review's remaining findings in the body, and do not fix them.
After the pull request is open, watch it with /subscribe and address later review comments and CI on that same agent.
```

The second `/review` is the last one.
Bugs from the first review are fixed.
Anything still open after the second review is listed in the pull request body and left there.
`/execute-plan` has no such cap.
It also depends on local subagent personas, scratch files, and stack tooling, and the Cloud Agent does not load that
skill.

`/subscribe` after the pull request is open wakes that same agent for a later review comment or a CI result.
Opening the pull request does not subscribe.
`cursor review` and `bugbot run` post Bugbot's review on GitHub.
How a comment arrives is [[#Reviewing the pull request]].

The paragraph stays in this section.
**Customize → Rules** stays the account rules and the release skill.
Every web session, the desktop GUI, and every Cloud Agent loads that paste.
A repository `AGENTS.md` stays free of this paragraph.
The desktop Terminal UI loads `AGENTS.md` and already runs `/execute-plan`.
**Sync Skills for Cloud Agents** uploads `~/.cursor/skills/` only.
That directory is empty on this machine.
Synced skills load for agents the user starts, and an automation does not load them.

<https://docs.grok.com/build/agents-window/skills#use-personal-skills-with-cloud-agents>

## Reviewing the pull request

Grok Bot does not receive the GitHub comment.
The Cloud Agent that opened the pull request does.

A review comment, a submitted review, and a comment on the pull request stay on GitHub until the text contains `@cursor`.
The mention is the tag.
The environment name is not a tag, and the comment does not name `Podval+OpenTorah+CognoMath`.

Put `@cursor` in the inline review comment, or in a comment on the pull request conversation.
[My Machines](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/my-machines) reads the mention in an
issue, a pull request, or a review comment.
The [Cloud Agents](https://docs.grok.com/build/agents-window/cloud-agent) page is the same mention: comment `@cursor` on
the pull request or the issue.
A submitted review (Approve, Request changes, or Comment) is not named as that mention.
When the only instruction is the review body, put `@cursor` in a pull request comment or an inline review comment.

On a pull request an agent already opened, that mention is a follow-up to that agent.
A
[Cursor staff reply](https://forum.cursor.com/t/default-github-cursor-agent-comments-to-send-immediately-not-queue/167668)
says a GitHub `@cursor` comment is queued on the running session.
It runs when the agent is idle, or after the current step.
**Send now** is on that agent's page at <https://cursor.com/agents>.
The follow-up uses that agent's conversation and workspace, so it keeps the environment the start used.
It does not resolve a new environment.
There is still no `env=`.

A comment with no `@cursor` does not start that follow-up.

The exception is a subscription.
[Subscriptions](https://docs.grok.com/build/agents-window/cloud-agent/capabilities#subscriptions) deliver pull request
comments, reviews, and lifecycle changes to the same conversation when the prompt told the agent to watch that pull
request.
CI results on the branch do too.
That wake is still the same agent and the same environment, and the comment has no mention.
The product adds that subscription when the prompt describes the wait, or when the agent is told to use `/subscribe`.
Opening the pull request does not add it.

The implementation prompt in [[#Implementation review]] tells that agent to `/subscribe` after it opens the pull
request.
That subscription delivers later pull request comments, reviews, and CI results to the same conversation.
The delivered comment has no `@cursor`.
The plan start does not open a pull request and does not subscribe.
**Customize → Rules** is the account rules and the release skill.
Neither file tells an agent to subscribe.
A repository `AGENTS.md` in this closure does not either.
An agent whose prompt lacks the implementation paragraph does not subscribe to review comments, reviews, or the pull
request conversation.
A start from the Cloud Agents dashboard subscribes only when that paragraph was pasted into its prompt.

GitHub Actions failures on a pull request the agent created are still a separate automatic follow-up, on Teams and
Enterprise plans.
That follow-up is CI.
It is not the subscription, and it does not deliver a review comment.
`@cursor autofix off` on that pull request disables it.
`@cursor autofix on` enables it again.
[Fixing CI failures](https://docs.grok.com/build/agents-window/cloud-agent/capabilities#fixing-ci-failures) is that
path.
It is not a review comment.

`cursor review` and `bugbot run` ask Bugbot to review.
The result stays on GitHub.
It reaches the implementing agent when that agent subscribed in [[#Implementation review]], and then the comment needs
no `@cursor`.
Without that subscription, the result stays on GitHub until a comment contains `@cursor`.

An `@cursor` comment on an issue, or on a pull request no agent is attached to, starts an agent.
That start still has no `env=`.
Which environment it gets is the resolution order in [[Composite Builds#The cloud environment]].

A My Machines worker runs commands on this computer.
It still does not read those three directories, and it does not read the paste.

The checks are the checklist on [dubinsky/podval-gradle#4](https://github.com/dubinsky/podval-gradle/issues/4).
The last check is one remote release.
That release also checks [[Publishing from GitHub#Work]].
Memory is not pasted.
