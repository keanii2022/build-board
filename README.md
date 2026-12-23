# Build Board

A Mac desktop widget that shows progress on my projects. It reads each project's PLAN.md. Claude Code can read it and tick off steps through an MCP server.

![Build Board on a desktop: a project bar with its steps, commits and streak on top, the 3D pet beside the board, the chest at the bottom](screenshot.png)

![Build Board live: the crew list up top, each project's step progress below, updating on its own](demo.gif)

## What it shows

- Steps done, today's commits and streak for each project.
- A pixel pet that gets fed when steps are ticked and code is committed.

## Install

Needs [Übersicht](https://tracesof.net/uebersicht/) and `python3`.

```bash
git clone https://github.com/keanii2022/build-board.git "$HOME/Library/Application Support/Übersicht/widgets/build-board"
```

Connect it to Claude Code (optional):

```bash
claude mcp add -s user build-board -- python3 "$HOME/Library/Application Support/Übersicht/widgets/build-board/server.py"
```

MCP tools: `board`, `steps`, `tick`, `pet`.

## Your projects

It reads the folders in `~/Projects`. Each one needs a `PLAN.md` with steps:

```md
- [x] **Step 1: Skeleton**
- [ ] **Step 2: Agent**
```

- Settings are in `SETTINGS` at the top of `index.jsx`.
- To hide a folder, add its name to a `.skip` file next to `board.py`.
- To track something without a repo, copy `tools.example.json` to `tools.json`.

Optional git hook that tells the widget about a push, per repo:

```bash
cp "$HOME/Library/Application Support/Übersicht/widgets/build-board/pre-push.hook" ~/Projects/my-repo/.git/hooks/pre-push && chmod +x ~/Projects/my-repo/.git/hooks/pre-push
```

## Built with

JavaScript (JSX), three.js, Python.

MIT.
