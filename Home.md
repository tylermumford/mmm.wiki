Welcome to the mmm wiki!

The mmm project is (an idea for) a project command organizer. It's like Make, but way simpler.

(I'm contemplating ideas for making mmm a more holistic tool for managing the dev environment of a project. Think health checks, Git hooks, and maybe more. But that's considerably more scope than I was originally planning for.)

_Important: Right now, mmm is **just an idea**. I'm writing the documentation for the tool I want to create, but it **doesn't exist yet.**_

# Example

A basic `mmm.toml` file:

```toml
version = "0.1"
command.build  = "go build"
command.test   = "go test"
command.deploy = "git push"
```

This would be used by running `mmm build`, `mmm test`, and `mmm deploy`. For more examples, see [Recipes](./recipes).

# Installation

The mmm command is available via Homebrew and Scoop:

```
# macOS / Linux
brew tap tylermumford/mmm
brew install tylermumford/mmm/mmm

# Windows
scoop bucket add https://github.com/tylermumford/scoop-mmm
scoop install mmm
```

# Documentation

The mmm command is configured via an `mmm.toml` file. Much like Git and EditorConfig, mmm will search the current directory and parent directories until it finds its configuration.

## CLI

```
# Show the names of available commands that can be run
# (Unlike Make, this does not run a default target.)
mmm

# Run the "build" command from mmm.toml
mmm build

# Validate mmm.toml
mmm --validate

# Show the graph of commands and their prerequisites
mmm --graph

# Show the version of mmm
mmm --version
```

When running commands, mmm will set the current directory to the directory that contains `mmm.toml`.

## mmm.toml config