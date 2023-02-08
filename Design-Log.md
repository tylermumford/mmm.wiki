This page is a record of decisions and assumptions for mmm.

# Scope

## In scope

- Run commands via the parent shell (by default) as opposed to direct invocation
- Support multi-shell command definitions
- Give command exit codes directly to the user
- Support parallel execution, such as for ongoing commands
- Support macOS, Linux, and Windows
- Distribution via Homebrew, Scoop, and single-binary-in-PATH
- Always restore the user's current directory, even if a command fails in another directory
- Support for command chains (prerequisites)

## Out of scope

- Built-in file watching
- In-config variables
- Auto-convert Makefiles into mmm.toml files (may revisit this)
- Support for cmd.exe
- Overly complicated mechanisms for detecting the parent shell (think < 50 LOC)
- Distribution via other package managers
- Telemetry
- Plugins/extensions (would need lots of user feedback first)
- Support for "if input files haven't changed, skip this command" (mixed feelings; this might be in scope)
- Support for "only run this command if a certain Git branch is checked out" (could create a recipe for this idea)

# Decisions

- Use `command` or `command.step` or `command.steps` <br>
  (Originally, this key was `scripts` instead of `steps`)
- Support dynamic behavior via environment variables, not string substitution
- Write the implementation in Go


# Assumptions

- There is no actual shell whose executable is named `SHELL`