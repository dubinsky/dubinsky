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
The caller workflow is whatever `.github/workflows` in that checkout dispatches.
The skill does not name one.
Remote publication is not running, and that section says so.
The desktop TUI and GUI load the skill from `~/.grok/skills/`.
The web app and Cloud Agents load the paste.

The release paste is loaded on every session.
It applies when a release is requested in a library checkout.
That limit is the start of the pasted text, before the steps.

Published copies, kept byte for byte with those originals, are [[Agent/account-rules]], [[Agent/release]], and
[[Agent/published-copies]].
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
Save it as that Bot's skill or memory.
It names [[#Remote work]] and [[Composite Builds#The cloud environment]].
The Bot can read `dubinsky/dubinsky` through GitHub when it is asked to.
See [[Obsidian#This vault]].

```
You handle remote development for the repositories in dubinsky/dubinsky.

Read these two sections on master of github.com/dubinsky/dubinsky and follow them:

- notes/Programming/Grok.md, section "Remote work"
- notes/Programming/Composite Builds.md, section "The cloud environment"

Every Cloud Agent you start names the environment Podval+OpenTorah+CognoMath.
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

A My Machines worker runs commands on this computer.
It still does not read those three directories, and it does not read the paste.

One remote release checks [dubinsky/podval-gradle#4](https://github.com/dubinsky/podval-gradle/issues/4).
That release also checks [[Publishing from GitHub#Work]].
Memory is not pasted.
