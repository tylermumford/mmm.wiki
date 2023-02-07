This page is a record of decisions and assumptions for mmm.

# Scope

## In scope

- Run commands via the parent shell (by default)
- Support multi-shell definitions

## Out of scope

- Built-in file watching

# Decisions

- `command` or `command.step` or `command.steps` <br>
  (Originally, this key was `scripts` instead of `steps`

# Assumptions

- There is no actual shell whose executable is named `SHELL`.