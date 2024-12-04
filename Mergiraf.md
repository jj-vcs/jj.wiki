[Mergiraf](https://codeberg.org/mergiraf/mergiraf) is a "syntax-aware git merge driver for a growing collection of programming languages and file formats", and it can be used as a merge tool with `jj` version 0.24.0 or higher.

## Using `mergiraf merge`

The currently-released version of Mergiraf as of 2024-12-03 (version 0.3.1) doesn't support a `-o`/`--output` flag, so you will need a pre-release version of Mergiraf to use this option. To use this option, add the following snippet to your `jj` configuration:

```toml
[merge-tools.mergiraf]
program = "mergiraf"
merge-args = ["merge", "$base", "$left", "$right", "-o", "$output"]
merge-conflict-exit-codes = [1]
conflict-marker-style = "git"
```

## Using `mergiraf solve`

This option relies on Mergiraf parsing `jj` conflict markers, so it is likely less reliable, but it should work as well. To use this option, add the following snippet to your `jj` configuration:

```toml
[merge-tools.mergiraf]
program = "mergiraf"
merge-args = ["solve", "$output"]
merge-tool-edits-conflict-markers = true
conflict-marker-style = "git"
```
