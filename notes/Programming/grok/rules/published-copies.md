# Published copies of the account rules, the release skill, and this rule

The originals are `~/.grok/rules/account-rules.md`, `~/.grok/skills/release/SKILL.md`, and `~/.grok/rules/published-copies.md`.
When `~/Podval/dub.podval.org` is checked out, the copies are:

- `notes/Programming/grok/rules/account-rules.md`
- `notes/Programming/grok/skills/release/SKILL.md`
- `notes/Programming/grok/rules/published-copies.md`

Keep each copy identical to its original, byte for byte, including YAML frontmatter.
Do not pretty-print a copy.
Do not edit a copy in place.
Edit the original, then copy it again.
Do not commit the vault unless asked.

A rule that the desktop and Grok Web or a Cloud Agent both follow is edited in `account-rules.md`.
Those surfaces read the **Customize → Rules** paste.
They do not read a file under `~/.grok/rules/`.
This file is desktop-only.
A Cloud Agent cannot update that paste, and it cannot update the vault checkout on this machine.
