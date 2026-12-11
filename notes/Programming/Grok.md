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

**Customize → Rules** gets two pastes.
Nothing copies a file into that box.
Replacing a paste is a manual edit there.

The whole file `~/.grok/rules/account-rules.md`.
The TUI reads that file.
The desktop GUI reads the file and the paste, so that text is loaded twice.

The body of `~/.grok/skills/release/SKILL.md`, except the `## Upload` section.
`## Upload` stays in the skill file.
The desktop TUI and GUI load the skill, and that section is the upload this machine runs.
The web app and Cloud Agents do not receive it.

The release paste is loaded on every session.
It applies when a release is requested in a library checkout.
That limit is the start of the pasted text, before the steps.

A committed `AGENTS.md` is not pasted.
It loads with the repository.

Grok Bot does not run Grok Build's rule and skill discovery.
Its skills are a private library saved from chat.
Its memory is per Bot.
Grok Bot is not given `account-rules.md` or the release paste.
A coding request is handed to a Cloud Agent.
That agent reads **Customize → Rules** and that repository's `AGENTS.md`.

A My Machines worker runs commands on this computer.
It still does not read those three directories, and it does not read the paste.

The tracker for this paste is [dubinsky/podval-gradle#4](https://github.com/dubinsky/podval-gradle/issues/4).
Memory is not pasted.
