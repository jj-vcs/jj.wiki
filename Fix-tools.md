`jj fix` allows you to run a "fix tool" like a formatter, linter, etc., against every commit in a branch all at once.

# Protocol

- The tool must accept the original source code on standard input
- The tool must output the fixed source code on standard output
- The tool may output human-readable information on standard error, this will be displayed to the user
- The replacement variable `$path` may be used to pass the file name to the fix tool.
- The tool is executed with the workspace root as its working directory.

# Tools

## Biome

[Biome](https://biomejs.dev) is a JavaScript formatter and linter.

```toml
[fix.tools.biome]
command = ["biome", "check", "--stdin-file-path=$path", "--write"]
# run with npx:
#   command = ["npx", "@biomejs/biome", "check", "--stdin-file-path=$path", "--write"]
# run from node_modules:
#   command = ["$root/node_modules/.bin/biome", "check", "--stdin-file-path=$path", "--write"]

patterns = [
    "glob:'**/*.js'",
    "glob:'**/*.jsx'",
    "glob:'**/*.ts'",
    "glob:'**/*.tsx'",
    "glob:'**/*.json'",
    ]
```

## CSharpier

[CSharpier](https://csharpier.com/) is an opinionated formatter for C# files.

```toml
[fix.tools.csharpier]
command = ["dotnet", "csharpier", "--write-stdout"]
patterns = ["root-glob:'**/*.cs'"]
```

## fish_indent

[fish_indent](https://fishshell.com/docs/current/cmds/fish_indent.html) is the official indenter and prettifier shipped with fish shell.

```toml
[fix.tools.fish_indent]
command = ["fish_indent"]
patterns = ["glob:'**/*.fish'"]
```

## Gofmt, gofumpt

The trivial config works for many Go ecosystem tools.

```toml
[fix.tools.gofmt]
patterns = ["glob:'**/*.go'"]
command = ["gofmt"]

# [fix.tools.gofumpt]
# patterns = ["glob:'**/*.go'"]
# command = ["gofumpt"]
```

## ktfmt

[ktfmt](https://github.com/facebook/ktfmt) is a Kotlin formatter, based on google-java-format.

```toml
[fix.tools.ktfmt]
command = ["ktfmt", "--kotlinlang-style", "--stdin-name=$path", "-"]
patterns = ["glob:'**/*.kt'"]

# --meta-style        Use 2-space block indenting 
# --google-style      Google internal style (2 spaces)
# --kotlinlang-style  Kotlin language guidelines style (4 spaces)
```

## Prettier

[Prettier](https://prettier.io/) is a JavaScript formatter. It supports related languages as well, such as HTML, CSS, and Markdown.

```toml
[fix.tools.prettier]
command = ["prettier", "--stdin-filepath", "$path"]
# run with npx:
#   command = ["npx", "prettier", "--stdin-filepath", "$path"]
# run from node_modules:
#   command = ["$root/node_modules/.bin/prettier", "--stdin-filepath", "$path"]
patterns = [
    "glob:'**/*.js'",
    "glob:'**/*.jsx'",
    "glob:'**/*.ts'",
    "glob:'**/*.tsx'",
    "glob:'**/*.json'",
    "glob:'**/*.html'",
    "glob:'**/*.md'",
    "glob:'**/*.css'",
    ]
```

## Rubocop

[Rubocop](https://rubocop.org/) is a formatter and linter for Ruby files.

```toml
[fix.tools.rubocop]
command = ["rubocop", "--config", ".rubocop.yml", "--autocorrect", "--stdin", "$path", "--stderr"]
patterns = ["glob:'**/*.rb'"]
```

## ruff

[Ruff](https://astral.sh/ruff) is a linter and formatter for Python files

```toml
[fix.tools.ruff]
command = ["ruff", "-", "--stdin-filename=$path"]
patterns = ["glob:'**/*.py'"]
```

## Rustfmt

[Rustfmt](https://github.com/rust-lang/rustfmt) is a formatter for Rust files.

```toml
[fix.tools.rustfmt]
command = ["rustfmt", "--emit", "stdout", "--edition", "2024"]
patterns = ["glob:'**/*.rs'"]
```

## shfmt

[shfmt](https://github.com/mvdan/sh) is a formatter for bash/zsh scripts.

```toml
[fix.tools.shfmt]
command = ["shfmt", "--filename=$path"]
patterns = ["glob:'**/*.sh'"]
```

## Terraform

[Terraform](https://developer.hashicorp.com/terraform) is an Infrastructure-as-Code tool.

```toml
[fix.tools.terraform]
command = ["terraform", "fmt", "-"]
patterns = ["glob:'**/*.tf'"]
```

## yamlfmt

[yamlfmt](https://github.com/google/yamlfmt) formats YAML files.

```toml
[fix.tools.yamlfmt]
command = ["yamlfmt", "-in"]
patterns = ["glob:'**/*.yml'", "glob:'**/*.yaml'"]
```