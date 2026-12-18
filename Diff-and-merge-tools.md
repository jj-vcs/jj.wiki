Jujutsu uses diff and merge tools for three purposes:

- **Diff viewing**.
- **Diff editing** edits a revision or selects a subset of changes from a revision. This is used for most `--interactive` modes.
- **Merging** resolves a merge conflict.

## Beyond Compare

[Beyond Compare](https://www.scootersoftware.com/home) is neither free as in freedom nor free as in beer. Only the "Pro" edition seems usable for version control.

They do have a generous free trial. It's "30 days", but this only counts the days you actively use the program.

Beyond Compare can (mostly) substitute for `meld` for [3-pane diff editing](https://martinvonz.github.io/jj/latest/config/#experimental-3-pane-diff-editing).

Here are some decent configs for Linux.

```toml
[merge-tools.bc] 
program = "bcompare" # On MacOS, this should be "bcomp".
edit-args = ["$left", "$right", "-ro1", "-expandall"]
merge-args = ["$left", "$right", "$base", "$output", "-automerge", "-reviewconflicts"]

[merge-tools.bc-3]
# Alternative config similar to `meld-3`.
program="bcompare"  # On MacOS, this should be "bcomp".
edit-args = ["$left", "$right",  "-expandall", "-mergeoutput=$right", "-ro1", "-ro2"]
# Optionally, can copy `merge-args` from the above example
```

For MacOS, see the comment: you need to use `bcomp` instead of `bcompare`.

On Windows, the configuration should be similar but use `/blah` instead of `-blah` for options:

```toml
[merge-tools.bc]
program = "bcomp"  # You may need to provide a full path to BComp.exe
edit-args = ["$left", "$right", "/leftreadonly", "/expandall"]
merge-args = ["$left", "$right", "$base", "$output", "/automerge", "/reviewconflicts"]

[merge-tools.bc-3]
program = "bcomp"  # You may need to provide a full path to BComp.exe
edit-args = ["$left", "$right", "/expandall", "/mergeoutput=$right", "/leftreadonly", "/rightreadonly"]
```

## Mergiraf

[Mergiraf](https://codeberg.org/mergiraf/mergiraf) is a "syntax-aware git merge driver for a growing collection of programming languages and file formats".

Since `jj` 0.27.0, you can use `jj resolve --tool mergiraf` without any additional configuration required. For reference, here is the default configuration:

```toml
[merge-tools.mergiraf]
program = "mergiraf"
merge-args = ["merge", "$base", "$left", "$right", "-o", "$output", "-l", "$marker_length", "--fast"]
merge-conflict-exit-codes = [1]
```

Currently, the `--fast` flag often gives the best results because the structural merge algorithm doesn't always maintain comments and spacing in the merge output (even parts without conflicts), but you can remove it if you want to use a full structural merge. Older versions of `jj` or Mergiraf may not support the `-l $marker_length` flag, so it may need to be removed if you are not using the latest versions of both tools.

## Weave   

[Weave](https://github.com/Ataraxy-Labs/weave) is an entity-level semantic merge driver. It parses code into semantic entities (functions, classes, methods) via tree-sitter, matches them across versions by identity, and merges at the entity level. Supports 20 languages including TypeScript, Python, Go, Rust, Java, C/C++, Ruby, C#, PHP, Swift, Kotlin, and more.
                                                                                                                                                                                                  
Install via Homebrew:                                           

```sh
brew install weave
```

Add to your jj config (jj config edit --user):
```
[merge-tools.weave]
program = "weave-driver"
merge-args = ["$base", "$left", "$right", "-o", "$output", "-l", "$marker_length", "-p", "$path"]
merge-conflict-exit-codes = [1]
merge-tool-edits-conflict-markers = true
conflict-marker-style = "git"
```
Resolve conflicts with: ```jj resolve --tool weave```

To set as default: ```jj config set --user ui.merge-editor "weave"```

## triad

[triad](https://github.com/lookbusy1344/triad-merge) is a fast GPUI merge and diff tool for Jujutsu, with syntax highlighting for 20 programming languages and translations for 14 spoken languages. It is written in 100% safe Rust and GPUI, and runs on macOS, Linux and Windows. Features include:

- 3-way merge and diff
- resolve a conflict in a commit below @
- split @ into commits
- absorb edits into a stack
- read the history of a file from the operation log

It has full git support for core features, and opens a merge of one million lines x10 faster than VS Code.

To configure your jj installation just use:

```sh
triad-merge install --jj --diff-editor
```

It writes all the necessary settings to your jj user config for merging and diffing.

Direct commands include:

```sh
# Split
triad-merge split                    # open Split into commits on @
triad-merge split src/               # only the changes under src/
triad-merge split -r @-              # split the parent of @

# Absorb
triad-merge absorb                   # window: each hunk goes to the commit that last changed its lines
triad-merge absorb src/ --into @-    # only these paths, only into @-
triad-merge absorb --from @-         # absorb the hunks of @- in place of @

# Diff
triad-merge diff                     # changed files in @ against @-, in a list
triad-merge diff src/lib.rs          # one file against @-; edits save to the working copy
triad-merge diff --rev 'trunk()'     # changed files against trunk()

# Merge (resolve conflicts)
triad-merge resolve                  # each conflicted file in @, in turn
triad-merge resolve src/lib.rs       # one file
triad-merge resolve src/lib.rs -r xyz          # a conflict in commit xyz; @ does not move
```

See the [users guide](https://github.com/lookbusy1344/triad-merge/blob/main/docs/USER-GUIDE.md).
