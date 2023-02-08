For many projects, npm scripts may be better than using mmm. They're kept nicely in `package.json`, and you don't need any extra tooling to run them.

👍

For some projects, though, mmm may make sense.

- mmm is easier to use for multi-line commands
- mmm is more flexible for projects that don't just use Node -- for example, if the backend is written in another language
- mmm supports multiple shells more easily than npm scripts