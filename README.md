# Sameh

I work on Roblox games, Luau tooling, and browser games. I focus on game QA and accessibility, with an emphasis on reproducible bugs and tests that catch regressions.

## Selected work

### Orbit Workbench

[Browse Orbit Workbench](https://github.com/samehmp4/orbit-workbench), an offline portfolio demo with a playable browser maze, a sample staff case queue, and a campaign dashboard.

### roblox-ts compiler

A patch for [issue #3071](https://github.com/roblox-ts/roblox-ts/issues/3071) removes comments attached to TypeScript statements that disappear during compilation. It preserves Luau directives and standalone comments in the generated code.

[Review upstream pull request #3131](https://github.com/roblox-ts/roblox-ts/pull/3131). The patch passed 14 emission tests, 243 compiler project checks, and 874 Lune runtime tests.

A second fix corrects how callbacks capture variables declared in `for` loop initializers. [Review upstream pull request #3132](https://github.com/roblox-ts/roblox-ts/pull/3132).

## Technical focus

- **Roblox and Luau** — game systems, creator tooling, and Studio workflows
- **Game QA** — bug reproduction, regression testing, and playtest verification
- **Web games** — keyboard controls, accessible interfaces, and browser verification
