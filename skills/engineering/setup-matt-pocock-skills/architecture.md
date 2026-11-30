# Architecture

How this codebase is built, and how the engineering skills should treat that when designing, writing, or reviewing code. It was derived from the code during `/setup-matt-pocock-skills`; where the code was inconsistent or worrying, the team's answer is recorded instead.

Architecture vocabulary (**module**, **interface**, **depth**, **seam**, **adapter**) follows the `codebase-design` skill. Domain names follow `GLOSSARY.md`.

## Before designing or writing code, read this file

- **Model new code on the exemplars.** When a module needs adding or reshaping, open the nearest exemplar below and match its shape: where its interface lives, how it takes dependencies, how it is tested.
- **Use the design patterns and follow the practices to keep.** They are how this codebase already works; don't propose alternatives unless the task is explicitly about changing them.
- **Don't copy the practices to avoid**, even where existing code still uses them. Code nearby that does is not a precedent.
- **Don't settle open questions on your own.** If your work depends on one, ask the user.
- **Flag conflicts, don't override silently.** If your output has to break a rule here, say so explicitly: _"Breaks the 'no direct DB access outside repositories' rule in `docs/agents/architecture.md`, because..."_.

If this file says something the code plainly contradicts, trust the code for facts (paths, names) and this file for intent, and mention the drift.

## Map

[A short orientation, a few lines at most: how the code is organised (by feature, by layer, by package), where entry points live, and the dependency direction between the big areas. Point at paths rather than describing their contents.]

## Design patterns

[The patterns the code uses on purpose. For each: its name, where it lives, and an example path.]

- **[Pattern]**: [where and how it is used], e.g. `<path/to/example>`

## Exemplar modules

[One to three modules that best embody the patterns and practices here. For each: its path, and one or two lines on what makes it the model (e.g. small interface, dependencies passed in, tested through its interface, single reason to change).]

- **`<path/to/module>`**: [why this is the shape to copy]

## Practices to keep

[The conventions the code follows consistently, plus any the team chose to keep when asked. One line each, concrete enough to check in a diff.]

- [e.g. Modules take their dependencies as arguments; only the composition root constructs adapters.]

## Practices to avoid

[Patterns that exist in the code but should not spread. For each, the preferred alternative, and whether existing instances should be migrated or simply not copied.]

- [e.g. Route handlers calling the database directly. Go through the feature's repository module instead. Existing handlers: migrate when touched.]

## Where new code goes

[Rules for placing new modules and their tests: which folder, naming, and where tests sit relative to the code they cover.]

## Open questions

[Concerns the team hasn't decided yet. For each: what the code does today, with an example path. Leave this section out when there are none.]
