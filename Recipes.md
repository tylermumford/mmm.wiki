Because mmm runs commands, it can do anything commands can do. Here are some ideas to get you started.

# Basic Go project

```toml
version = "0.1"
command.build = "go build"
command.test  = "go test"
command.run   = "go run ."
```

# Node backend and SPA frontend

```toml
version = "0.1"
command.install = "npm install"
command.lint    = "npx eslint"
command.build   = "npx parcel build"
[command.serve]
execution = "parallel"
steps     = [
    "parcel client/index.html",
    "node backend/index.js"
]
```

# Multi-shell adaptation

```toml
version = "0.1"

# This defines a three-step script.
# The first step runs differently if pwsh is installed.
# "SHELL" refers to the SHELL environment variable.
[[command.release.steps]]
SHELL = "git tag (cat VERSION)"
pwsh  = "git tag (Get-Content VERSION)"
[[command.release.steps]]
SHELL = "git push --tags"
[[command.release.steps]]
SHELL = "gh release create --verify-tag"
```

(I would like to express this as follows, but TOML's inline tables aren't allowed to have multiple lines in them.)

```toml
version = "0.1"
default-shell = "zsh"

[command.release]
steps = [
    # INVALID TOML
    {
        pwsh = "git tag (Get-Content VERSION)",
        '*'  = "git tag (cat VERSION)"
    },
    "git push --tags",
    "gh release create --verify-tag"
]
```

# Command prerequisites

```toml
version = "0.1"
command.clean   = "git clean -f"
command.install = "npm install"
[command.build]
depends_on = ["clean", "install"]
steps = "npx parcel build"
```

# Multi-line string

```toml
version = "0.1"
command.tar = """
(cd backend && go build)
(cd frontend && parcel build)
tar -czf release.tar.gz backend/backend frontend/dist
"""
```

Since the configuration is written in TOML, you can just write multi-line strings directly in the file.