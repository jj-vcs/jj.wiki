## JJ-FZF

[JJ-FZF](https://github.com/tim-janik/jj-fzf) is a text UI for `jj` based on `fzf`, implemented as a bash shell script. The main view centers around `jj log`, providing previews for the diff or obslog of every revision. Several key bindings are available to quickly perform actions such as squashing, swapping, rebasing, splitting, branching, committing, or abandoning revisions. A separate view for the operations log enables fast previews of old commit histories or diffs between operations, making it easy to undo any `jj` operation. The available hotkeys are always displayed onscreen for simple discoverability.

## FZF-JJ (revset selection)

_Having trouble remembering useful revsets?_

[fzf-jff](https://gist.github.com/fzakaria/25a3e5cd0005d96e9a69a3496ecbee7f) is a simple script to help discover a collection of useful revsets. This is difference than JJ-FZF which is a more comprehensive TUI.

> Note: Once `jj util exec` is released this can be powered by `jj` directly via an alias like `jj rlog`

<img width="2512" alt="Screenshot 2024-12-03 at 11 51 56 AM" src="https://github.com/user-attachments/assets/6c8b2a2b-54c9-48c8-b47a-0243f7d31623">

## VJJ

A `jj` TUI based on fzf: https://github.com/noahmayr/vjj

A fish completion script using fzf, allowing you to select a revision and insert its id in the command you are currently typing: https://gist.github.com/tdaron/f5d0985687d8aed06714c8901dfb5fcb