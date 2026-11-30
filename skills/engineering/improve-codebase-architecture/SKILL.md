---
name: improve-codebase-architecture
description: Scan a codebase for deepening opportunities, present them as a visual HTML report, then grill through whichever one you pick.
disable-model-invocation: true
---

# Improve Codebase Architecture

Surface architectural friction and propose **deepening opportunities**: refactors that turn shallow modules into deep ones. The aim is testability and AI-navigability.

This command is _governed_ by the project's own architecture, then _informed_ by its domain model and a shared design vocabulary. In priority order:

- **`docs/agents/architecture.md` comes first.** It is the team's agreed architecture: exemplar modules, design patterns, practices to keep and avoid, and open questions. Bringing code in line with it outranks any general best practice. Generic deepening ideas are welcome only when they fit inside it. A candidate that contradicts it is treated like an ADR conflict.
- Call the Skill tool with "codebase-design" for the architecture vocabulary (**module**, **interface**, **depth**, **seam**, **adapter**, **leverage**, **locality**) and its principles (the deletion test, "the interface is the test surface", "one adapter = hypothetical seam, two = real"). Use these terms exactly in every suggestion, and don't drift into "component," "service," "API," or "boundary."
- The domain language in `GLOSSARY.md` gives names to good seams; ADRs in `docs/adr/` record decisions this command should not re-litigate.

## Process

### 0. Read the architecture doc before anything else

Before scoping, reading history, or spawning any sub-agent, read `docs/agents/architecture.md` in full. Then read `GLOSSARY.md` and any ADRs. Keep the doc's rules in front of you; everything that follows is judged against them.

If `docs/agents/architecture.md` doesn't exist, tell the user that the review will rely on general principles only, and suggest running `/setup-matt-pocock-skills` to derive one. Then continue.

### 1. Explore

**Scope before you scan: YAGNI.** Deepening a module pays off by making future changes to it easier, so put extra weight on the parts of the codebase that have recently changed. Decide *where* to look before you look:

- If the user named a direction (a module, a subsystem, a pain point), take it, and skip the inference below.
- Otherwise, walk back a good stretch of the commit history (`git log --oneline`) to find the codebase's hot spots, the files and areas that keep coming up, and let those paths pull your attention first. If the changes are scattered with no clear hot spot, widen the net.

Then spawn a sub-agent with a fresh context window to walk the scoped area. Give it the full text of `docs/agents/architecture.md`. It works in two passes, in this order, and reports them separately.

**Pass 1: architecture conformance (always first).** Check the scoped code against the doc:

- Code that uses a **practice to avoid**, or breaks a **practice to keep**.
- Modules that diverge from the shape of the nearest **exemplar module** (where the interface lives, how dependencies are taken, how it's tested).
- Places that bypass a listed **design pattern** (e.g. data access outside the pattern's module, a seam the doc names but callers route around).
- Code that touches an **open question**: report it, don't resolve it.

Each finding cites the exact rule from the doc it relates to.

**Pass 2: general deepening (only within the doc).** Explore organically and note where you experience friction. Drop any idea that contradicts the doc unless the friction is severe; then keep it, flagged as an architecture conflict.

- Where does understanding one concept require bouncing between many small modules?
- Where are modules **shallow**, with an interface nearly as complex as the implementation?
- Where have pure functions been extracted just for testability, but the real bugs hide in how they're called (no **locality**)?
- Where do tightly-coupled modules leak across their seams?
- Which parts of the codebase are untested, or hard to test through their current interface?

Apply the **deletion test** to anything you suspect is shallow: would deleting it concentrate complexity, or just move it? A "yes, concentrates" is the signal you want.

### 2. Present candidates as an HTML report

Write a self-contained HTML file to the OS temp directory so nothing lands in the repo. Resolve the temp dir from `$TMPDIR`, falling back to `/tmp` (or `%TEMP%` on Windows), and write to `<tmpdir>/architecture-review-<timestamp>.html` so each run gets a fresh file. Open it for the user (`xdg-open <path>` on Linux, `open <path>` on macOS, `start <path>` on Windows) and tell them the absolute path.

The report uses **Tailwind via CDN** for layout and styling, and **Mermaid via CDN** for diagrams where a graph/flow/sequence reliably communicates the structure. Mix Mermaid with hand-crafted CSS/SVG visuals: use Mermaid when relationships are graph-shaped (call graphs, dependencies, sequences), and hand-built divs/SVG when you want something more editorial (mass diagrams, cross-sections, collapse animations). Each candidate gets a **before/after visualisation**. Be visual.

For each candidate, render a card with:

- **Files**: which files/modules are involved
- **Problem**: why the current architecture is causing friction
- **Solution**: plain English description of what would change
- **Benefits**: explained in terms of locality and leverage, and how tests would improve
- **Before / After diagram**: side-by-side, custom-drawn, illustrating the shallowness and the deepening
- **Recommendation strength**: one of `Strong`, `Worth exploring`, `Speculative`, rendered as a badge
- **Architecture rule**: for conformance candidates, the rule from `docs/agents/architecture.md` being enforced, quoted; for general candidates, the exemplar or pattern the deepened module moves towards

Order the report in two groups: **Architecture conformance** candidates first, then **General deepening** candidates.

End the report with a **Top recommendation** section: which candidate you'd tackle first and why. Prefer a conformance candidate. Pick a general deepening candidate only when it clearly outweighs every conformance gap, and say why.

**Use GLOSSARY.md vocabulary for the domain, and the `/codebase-design` vocabulary for the architecture.** If `GLOSSARY.md` defines "Order," talk about "the Order intake module," not "the FooBarHandler," and not "the Order service."

**ADR and architecture-doc conflicts**: if a candidate contradicts an existing ADR or `docs/agents/architecture.md`, only surface it when the friction is real enough to warrant revisiting the ADR. Mark it clearly in the card (e.g. a warning callout: _"contradicts ADR-0007, but worth reopening because…"_). Don't list every theoretical refactor an ADR forbids.

See [HTML-REPORT.md](HTML-REPORT.md) for the full HTML scaffold, diagram patterns, and styling guidance.

Do NOT propose interfaces yet. After the file is written, ask the user: "Which of these would you like to explore?"

### 3. Grilling loop

Once the user picks a candidate, call the Skill tool with "grilling" to walk the decision tree with them: constraints, dependencies, the shape of the deepened module, what sits behind the seam, what tests survive.

Side effects happen inline as decisions crystallize; call the Skill tool with "domain-modeling" to keep the domain model current as you go:

- **Naming a deepened module after a concept not in `GLOSSARY.md`?** Add the term to `GLOSSARY.md`. Create the file lazily if it doesn't exist.
- **Sharpening a fuzzy term during the conversation?** Update `GLOSSARY.md` right there.
- **User rejects the candidate with a load-bearing reason?** Offer an ADR, framed as: _"Want me to record this as an ADR so future architecture reviews don't re-suggest it?"_ Only offer when the reason would actually be needed by a future explorer to avoid re-suggesting the same thing; skip ephemeral reasons ("not worth it right now") and self-evident ones.
- **Want to explore alternative interfaces for the deepened module?** Call the Skill tool with "codebase-design" and use its design-it-twice parallel sub-agent pattern.
