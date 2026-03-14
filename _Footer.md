## Weave

[Weave](https://github.com/Ataraxy-Labs/weave) is an entity-level semantic merge driver. It parses code into semantic entities (functions, classes, methods) via tree-sitter, matches them across versions by identity, and merges at the entity level. Supports 20 languages including TypeScript, Python, Go, Rust, Java, C/C++, Ruby, C#, PHP, Swift, Kotlin, and more.
                                                                                                                                                                                                  
Install via Homebrew:                                           

```sh
brew install weave

Add to your jj config (jj config edit --user):

[merge-tools.weave]
program = "weave-driver"
merge-args = ["$base", "$left", "$right", "-o", "$output", "-l", "$marker_length", "-p", "$path"]
merge-conflict-exit-codes = [1]

Resolve conflicts with: jj resolve --tool weave

To set as default: jj config set --user ui.merge-editor "weave"
```