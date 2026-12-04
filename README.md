# grunt

[![CI](https://github.com/winndoze/grunt/actions/workflows/ci.yml/badge.svg)](https://github.com/winndoze/grunt/actions/workflows/ci.yml)
![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-blue)

A todo and memo manager for the terminal. Each item is a Markdown file in a git repository that you own. There is no database and no hosted service.

> [!NOTE]
> **This project is AI assisted.** An AI coding assistant helped to write the code, the tests, and the documentation. Examine the code before you trust it with important data.

![The grunt todo list, with columns for title, priority, due date, creation date and tags](docs/screenshot.svg)

## Features

- Separate tabs for todos and memos
- Priority, due date, done state, tags and description for each todo
- Tags and a free text body for each memo
- A calendar to select due dates
- Sort by priority, date or tags
- An archive for old items, because grunt has no delete command
- A git commit for each change, and a `git push` when you quit
- A command to add a todo without the full screen interface
- Eight color themes

## Requirements

- Python 3.11 or later
- git, with `user.name` and `user.email` set

CI tests grunt on Linux and macOS. Nobody tests it on Windows.

## Install

With [pipx](https://pipx.pypa.io/):

```bash
pipx install git+https://github.com/winndoze/grunt
```

With [uv](https://docs.astral.sh/uv/):

```bash
uv tool install git+https://github.com/winndoze/grunt
```

From a clone of the repository:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e .
```

## Quick start

1. Run `grunt`.
2. On the first run, enter the folder for your notes.
3. Press `n` to add an item.
4. Press `Ctrl+S` to save it.
5. Press `q` to quit.

You can also run `python -m grunt`.

### Add a todo from the command line

```bash
grunt "Buy oat milk"
grunt "Fix login bug" --priority high
grunt "Submit report" -p high -d 2026-03-01
```

| Flag | Short | Description |
|------|-------|-------------|
| `--priority` | `-p` | `high`, `medium` (default) or `low` |
| `--due` | `-d` | Due date as `YYYY-MM-DD` |

## Keys

### Main list

| Key | Action |
|-----|--------|
| `n` | New item |
| `Enter` | Edit the selected item |
| `x` | Mark a todo as done or not done |
| `a` | Archive or restore the selected item |
| `A` | Show or hide archived items |
| `s` | Select the next sort order |
| `1` / `2` | Go to todos or memos |
| `Tab` / `Shift+Tab` | Change tabs |
| `T` | Select the next color theme |
| `C` | Change the notes folder |
| `q` | Quit and push |

### Edit screen

| Key | Action |
|-----|--------|
| `Ctrl+S` | Save |
| `Escape` | Cancel |
| `Enter` (in the due date field) | Open the calendar |

### Calendar

| Key | Action |
|-----|--------|
| `←` / `→` | Previous or next day |
| `↑` / `↓` | Previous or next week |
| `,` / `.` | Previous or next month |
| `Enter` | Select the date |
| `Escape` | Cancel |

### Sort orders

| Tab | Orders |
|-----|--------|
| todos | priority, due date, created, tags → priority, tags → due date, tags → created |
| memos | created, updated, tags → created, tags → updated |

A tag sort uses the first tag of each item in alphabetical order. Items without tags come last.

## Your data

### Folder layout

```
<data_dir>/
├── .git/
├── todo/
│   └── buy-groceries.md
├── memo/
│   └── project-notes.md
└── archive/
    ├── todo/
    └── memo/
```

### File format

A todo has YAML frontmatter (a metadata block at the top), then the description:

```markdown
---
created: '2026-02-14'
done: false
due: '2026-02-20'
priority: high
tags:
- home
title: Buy groceries
type: todo
---

Optional description.
```

A memo has the same structure:

```markdown
---
created: '2026-02-14'
tags:
- work
title: Project notes
type: memo
updated: '2026-02-15'
---

Content.
```

### Sync with a remote

When you quit, grunt runs `git push` in the notes folder in the background. To use this, add a remote and set the upstream branch one time:

```bash
cd /path/to/notes
git remote add origin <your-remote-url>
git push -u origin HEAD
```

Make this first push after grunt made at least one commit. Use a private remote if your notes are private. grunt does not pull.

## Configuration

grunt stores its configuration in `~/.config/grunt/config.toml`:

```toml
data_dir = "/home/user/notes"
```

To change the notes folder, press `C` or edit this file. grunt creates the new folder and its git repository if necessary. It does not move your old notes.

## Limits

- grunt does not show git errors. If sync is important, examine `git log` and `git status` in the notes folder.
- grunt does not examine the format of a due date that you type.
- grunt does not keep the selected theme or sort order after you quit.

## Development

```bash
pip install -e ".[test,lint]"
ruff check .
pytest
```

CI runs on each push to `master` and on each pull request:

- `ruff check`
- the tests on Linux and macOS, with Python 3.11 to 3.14
- a package build, and an install test of that package

Dependabot opens monthly pull requests for dependency updates.

## License

[MIT](LICENSE)
