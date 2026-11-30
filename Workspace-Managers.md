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