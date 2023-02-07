Because mmm runs commands, it can do anything commands can do. Here are some ideas to get you started.

## Basic Go project

```toml
version = "0.1"
command.build = "go build"
command.test  = "go test"
command.run   = "go run ."
```

## Node backend and SPA frontend

```toml
version = "0.1"
command.install = "npm install"
command.lint    = "npx eslint"
command.parcel  = "npx parcel"
[command.serve]
execution = "parallel"
scripts   = [
    "parcel client/index.html",
    "node backend/index.js"
]
```

## Multi-shell adaptation

```toml
version = "0.1"

# This defines a three-step script.
# The first step runs differently if pwsh is installed.
# "SHELL" refers to the SHELL environment variable.
[[command.release.script]]
SHELL = "git tag (cat VERSION)"
pwsh  = "git tag (Get-Content VERSION)"
[[command.release.script]]
SHELL = "git push --tags"
[[command.release.script]]
SHELL = "gh release create --verify-tag"
```

(I would like to express this as follows, but TOML's inline tables aren't allowed to have multiple lines in them.)

```toml
version = "0.1"
default-shell = "zsh"

[command.release]
scripts = [
    # INVALID TOML
    {
        pwsh = "git tag (Get-Content VERSION)",
        '*'    = "git tag (cat VERSION)"
    },
    "git push --tags",
    "gh release create --verify-tag"
]
```