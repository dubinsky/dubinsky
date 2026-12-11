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

The web app and Cloud Agents read the account user rules and a committed `AGENTS.md`.
An `AGENTS.md` line that names a file outside the repository does not load that file.

Grok Bot does not run Grok Build's rule and skill discovery.
Its skills are a private library saved from chat.
Its memory is per Bot.
Coding it hands to a Cloud Agent is what picks up that repository's `AGENTS.md`.

A My Machines worker runs commands on this computer.
It still does not read those three directories.

How the desktop copies of the rules and skills named in
[dubinsky/podval-gradle#4](https://github.com/dubinsky/podval-gradle/issues/4) reach the web app, Cloud Agents, and Grok
Bot is that issue.
Memory is not part of it.
