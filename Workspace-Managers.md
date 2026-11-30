## jjwt

[jjwt](https://github.com/endoze/jjwt) is a workspace manager for jj. Its config
format comes from [worktrunk](https://github.com/max-sixty/worktrunk), a git
worktree manager.

`jj workspace add` gives you a bare checkout at whatever path you pass it. None
of your ignored files come along (`node_modules`, `target/`, `.env`), so the
first build starts from scratch. When you're done, `jj workspace forget` leaves
the directory on disk. jjwt does those parts for you:

- New workspaces go to a path set in the config. `jjwt remove` forgets the
  workspace and deletes the directory.
- Hooks run when a workspace is created, switched to, or removed. I use them to
  install dependencies, give each workspace its own dev server port, and start
  or stop a database per workspace.
- `jjwt step copy-ignored` copies ignored files over from an existing
  workspace, with copy-on-write where the filesystem supports it, so a new
  workspace doesn't start from a cold build.

A project config (`.config/wt.toml`) that does all three:

```toml
worktree-path = ".worktrees/{{ branch | sanitize }}"

[[pre-start]]
copy = "wt step copy-ignored"

[[pre-start]]
# one port per workspace so dev servers don't collide
env = "echo 'export PORT={{ branch | hash_port }}' > .envrc.local"
deps = "npm install"
```

```command
$ jjwt switch --create feat/login
$ jjwt list
$ jjwt remove feat/login
```

Install with `cargo install jjwt` or `brew install endoze/tap/jjwt`. The README
has the full command list.

## Moontors

[Moontors](https://moontors.com) is a desktop app for macOS, Windows and Linux
that runs coding agents (Claude Code, Codex, Gemini CLI, Grok Build and
OpenCode) side by side, each session a card on one board. In a jj repository
colocated with Git, a session given a worktree of its own gets a jj workspace:

- It runs `jj workspace add` under `~/.moontors/worktrees/`, as a new change on
  the commit the session starts from. A branch name you give becomes a
  bookmark on that change.
- Archiving the session asks what to remove with the workspace and its
  bookmark. Moontors has jj take the workspace in first, so a commit made there
  with Git becomes a jj change too and nothing committed is lost, then has jj
  forget the workspace.
- Its Git view runs jj in such a repository: Commit is `jj commit`, Fetch all
  is `jj git fetch`, Push pushes the bookmark with `jj git push`, and a
  commit's menu can push it as a new bookmark or move a bookmark to it.

It needs jj 0.46 or later on your PATH and Git 2.42 or later. A jj repository
with no Git beside it runs sessions in its own folder only. Free and
proprietary. See
[In a Jujutsu repository](https://moontors.com/docs/worktrees/#in-a-jujutsu-repository).