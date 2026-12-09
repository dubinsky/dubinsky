---
tags:
  - publishing
---
The story of migration of my notes from [[Roam]] to [[Obsidian]] is in [[publishing-notes-on-web]].

On [[2026-04-13]], bought Obsidian Sync - and now I have my notes on my phone too!

- [ ] buy Obsidian Publish to compare my Site Publisher to it.

- [ ] pay for the Catalyst privileges

- [ ] once my publisher is working, get rid of the title-inserting plugin and redundant titles (they were needed for
      Jekyll); also, clean up repetitive author and empty tags.

## This vault

This repository is my Obsidian vault.
It is `dubinsky/dubinsky`, checked out at `~/Podval/dub.podval.org`, and it is what gets published at dub.podval.org.
Obsidian Sync keeps the vault in sync.
The desktop opens it from `Podval/dub.podval.org`.
See [[dotfiles]] for the theme and the CLI flag.

Grok Bot reads these notes through GitHub.
It edits only by opening a pull request, which I review.
It does not commit to `master`.

## Tasks

On [[2026-12-09]] the `[[TODO]]` / `[[DONE]]` backlink list became ordinary checkboxes.
A task stays in the note it belongs to.
The vault is the list.

[Tasks](https://github.com/obsidian-tasks-group/obsidian-tasks) is enabled (`obsidian-tasks-plugin` 8.7.0; the id is not
`obsidian-tasks`).
Its manual is [publish.obsidian.md/tasks](https://publish.obsidian.md/tasks/).

```bash
obsidian plugin:install id=obsidian-tasks-plugin enable vault="dub.podval.org"
```

Dates use the emoji form (`📅`, `✅`).
There is no global filter, so every checkbox in the vault is a task.

The bar widget is [Obsidian Tasks](https://github.com/m1kode/obsidian-tasks) (`m1kode.obsidian-tasks`), in the
center-end of the bar.
It scans this vault.
Where it sits, and the `shell.json` keys, are in [[Omarchy]].
A task typed in the bar is appended to `Inbox.md` at the vault root.
That file is only the capture inbox.
The tasks that already lived in notes stayed there.
The name stays `Inbox.md` for that reason: `Tasks.md` would read as the whole list, and it is not.

The popup has no manual order.
Dated tasks come first, soonest first.
Undated tasks follow, higher priority first, then A–Z on the task text.
`Inbox.md` is not pinned to the top.
Changing that means editing the widget's `Panel.qml`, and `omarchy plugin update` would replace that edit.

A priority emoji goes at the end of the line, before a due date if there is one.
The popup sorts by that mark and shows the words.
`e` loads the words.
The glyph stays on the line, and saving the edit leaves it there.
Typing a second glyph keeps both, and the higher rank is the one that sorts.
Change the mark in the note.

| Emoji | Priority |
| --- | --- |
| 🔺 | Highest |
| ⏫ | High |
| 🔼 | Medium |
| *(none)* | Normal |
| 🔽 | Low |
| ⏬ | Lowest |

In Obsidian, Search lists them: `task-todo:` for open checkboxes, `task-done:` for finished ones, `task:` for both.
The Tasks plugin also renders a `tasks` code block in a note (Live Preview or Reading view), for example a block whose
only line is `not done`.
The published site shows that block as code.
Site search does not treat `task-todo:` as an operator.
That gap is [site-publisher #26](https://github.com/dubinsky/site-publisher/issues/26).

One `[[TODO]]` is still in [[Anarcho-capitalism]], with no words of its own, above its reference list.
Prose that only mentions the old marker was left as written.

Grok took me from a vague desire to a working solution that incorporates Obsidian, a contributed Obsidian plugin, and a
contributed Omarchy widget.
