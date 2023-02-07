I don't want to just bash Make. It's an amazing tool. I use it and wish I knew how to use it better. But I do have some specific problems with Make, which I'll write about here (and perhaps I'll duplicate this on my blog). These problems come into play as soon as you try to use Make in a project that it isn't designed for (and it's really only designed for C and C++ projects).

(For context, I'm coming from Make as described here: [GNU Make Manual](https://www.gnu.org/software/make/manual/).)

The biggest issue with Make is that it's about target files first. This makes sense in a project where compiling is slow, but many modern languages aren't even compiled (JavaScript, Python, Ruby) or have very fast compilers (Go). And other popular compiled languages have their own toolchains for incremental compilation (TypeScript, Rust). Make's intelligent only-build-what's-needed approach simply doesn't help in these projects, and it gets in the way. Make targets that don't produce actual output files need to use `.PHONY` to be reliable, and that's a tedious hack.

Most projects I've encountered aren't so much about target files, but about standard procedures:

- Install dependencies
- Build
- Build more (assets, code generation, frontend/backend, etc.)
- Build and watch for changes
- Run unit tests
- Run more tests
- Lint
- Format
- Tie all of this together before pushing/merging
- Deploy infrastructure
- Deploy the code

Make can handle all of this, but it's not *designed* to handle this.

The Makefile syntax is invisible and obscure. Tabs, not spaces, even though they look the same in 98% of people's editors. Intimidating symbols: `$^` and `$+` and `$?` and `$*` and `$@` and `$(@D)`. There's a pattern to these names, but they're totally inscrutable to a newcomer, and typing them is a pain in the back.

The docs have a section called, "Functions for String Substitution and Analysis." The "Index of Concepts" (great idea, by the way), is over 1,000 entries long.

Make is complicated.