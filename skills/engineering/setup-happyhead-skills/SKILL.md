---
name: setup-happyhead-skills
description: "Configure this repo for the engineering skills: set up its issue tracker, triage label vocabulary, domain doc layout, and an agreed architecture doc. Run once before first use of the other engineering skills."
disable-model-invocation: true
---

# Setup Happy Head Skills

Scaffold the per-repo configuration that the engineering skills assume:

- **Issue tracker**: where issues live (GitHub by default; local markdown is also supported out of the box)
- **Triage labels**: the strings used for the five canonical triage roles
- **Domain docs**: where `GLOSSARY.md` and ADRs live, and the consumer rules for reading them
- **Architecture**: the team's agreed picture of how this codebase should be built (its exemplar modules, the practices to keep, the practices to avoid), written to `docs/agents/architecture.md` for the skills that design, write, and review code

This is a prompt-driven skill, not a deterministic script. Explore, present what you found, confirm with the user, then write.

## Process

### 1. Explore

Look at the current repo to understand its starting state. Read whatever exists; don't assume:

- `git remote -v` and `.git/config`: is this a GitHub repo? Which one?
- `AGENTS.md` and `CLAUDE.md` at the repo root: does either exist? Is there already an `## Agent skills` section in either?
- `GLOSSARY.md` and `GLOSSARY-MAP.md` at the repo root, and the legacy `CONTEXT.md` / `CONTEXT-MAP.md`. If a legacy file exists, offer to `git mv` it to its `GLOSSARY` name and rewrite those names in `docs/agents/domain.md`.
- `docs/adr/` and any `src/*/docs/adr/` directories
- `docs/agents/`: does this skill's prior output already exist?
- `.scratch/`: a sign that a local-markdown issue tracker convention is already in use
- Is the `triage` skill installed? (a `triage` skill folder alongside this one, or `triage` in your available skills.) This decides whether Section B runs at all.
- Monorepo signals: a `pnpm-workspace.yaml`, a `workspaces` field in `package.json`, or a populated `packages/*` with its own `src/`. These are present only in a genuinely large multi-package repo; their absence means single-context, which is almost every repo.
- `docs/agents/architecture.md`: does an agreed architecture doc already exist? Also note any existing architecture or standards docs (`ARCHITECTURE.md`, `CODING_STANDARDS.md`, `CONTRIBUTING.md`, ADRs) that Section D should start from rather than re-ask.
- Is there application code at all? An empty or docs-only repo has no architecture to survey, which decides whether Section D runs.

### 2. Present findings and ask

Summarise what's present and what's missing. Then take the sections in order. One section, one answer, then the next.

Lead each section with the recommended answer so the user can accept it in a word. Give a one-line explainer only when the choice genuinely branches; skip the section entirely when exploration already settled it (Section B when `triage` isn't installed, Section C when there's no monorepo, Section D when there's no application code yet).

**Section A: Issue tracker.**

> Explainer: The "issue tracker" is where issues live for this repo. Skills like `to-tickets`, `triage`, and `to-spec` read from and write to it. They need to know whether to call `gh issue create`, write a markdown file under `.scratch/`, or follow some other workflow you describe. Pick the place you actually track work for this repo.

Default posture: these skills were designed for GitHub. If a `git remote` points at GitHub, propose that. If a `git remote` points at GitLab (`gitlab.com` or a self-hosted host), propose GitLab. Otherwise (or if the user prefers), offer:

- **GitHub**: issues live in the repo's GitHub Issues (uses the `gh` CLI)
- **GitLab**: issues live in the repo's GitLab Issues (uses the [`glab`](https://gitlab.com/gitlab-org/cli) CLI)
- **Local markdown**: issues live as files under `.scratch/<feature>/` in this repo (good for solo projects or repos without a remote)
- **Other** (Jira, Linear, etc.): ask the user to describe the workflow in one paragraph; the skill will record it as freeform prose

Record the choice in `docs/agents/issue-tracker.md`. The GitHub and GitLab templates carry a "PRs as a request surface" flag, defaulted **off**. Leave it off and don't raise it: a user who wants external PRs in the triage queue can flip the flag in the file later.

A GitHub or GitLab tracker needs a reachable repo. When the user picks one and no `git remote` points at that host, get the repo URL from them and wire it up (`git init` if needed, `git remote add origin <url>`) before going further. Done when `gh repo view` / `glab repo view` prints the project from inside this directory; if it can't, stop and tell the user what's missing.

**Section B: Triage label vocabulary.** Skip this section entirely if the `triage` skill isn't installed (exploration told you), since an uninstalled skill needs no labels.

If it is installed, ask exactly one question:

> Do you want to keep the default triage labels? (recommended: **yes**)

The defaults are the five canonical roles, each label string equal to its name: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. On **yes**, write them as-is. Only if the user says no, usually because their tracker already uses other names (e.g. `bug:triage` for `needs-triage`), collect the overrides so `triage` applies existing labels instead of creating duplicates.

**Section C: Domain docs.** Default to **single-context** (one `GLOSSARY.md` + `docs/adr/` at the repo root). This fits almost every repo; write it without asking.

Offer **multi-context** (a root `GLOSSARY-MAP.md` pointing to per-context `GLOSSARY.md` files) only when exploration found monorepo signals. Then confirm which layout they want.

**Section D: Architecture.** Skip it when the repo has no application code yet. If `docs/agents/architecture.md` already exists, ask one question first: _"Keep the existing architecture doc as-is? (recommended: **yes**)"_. Run the rest of this section only on **no**, starting from the existing doc rather than from scratch.

> Explainer: The skills that design, write, and review code (`codebase-design`, `improve-codebase-architecture`, `implement`, `implement-spec`, `tdd`, `code-review`, `to-spec`, `to-tickets`) read `docs/agents/architecture.md` to learn what a well-built module looks like *here*. Without it, they copy whatever code sits nearest, good or bad.

The architecture that exists is a fact; the architecture the team wants is a decision. Find the first yourself, and put only the second to the user.

1. **Survey.** Call the Skill tool with "codebase-design" for the vocabulary, and use its terms exactly in the survey and the doc. Then dispatch a sub-agent with a fresh context window to survey the codebase, giving it that vocabulary and the existing docs exploration found. Dispatch it as soon as step 2 begins, so the survey runs while you work through Sections A to C. It reports, with file paths:
   - **Map**: how the code is organised (by feature, by layer, by package), the entry points, and the dependency direction between the big areas.
   - **Recurring practices**: how modules take dependencies, reach data and external services, handle errors and configuration, and where and how tests sit. Note where the codebase is consistent and where it splits into competing ways of doing the same thing.
   - **Exemplar candidates**: two or three modules that look properly built (deep, with a small interface at a clean seam, dependencies passed in, tested through that interface) and why.
   - **Anti-pattern candidates**: up to three patterns that look worth stopping (shallow pass-throughs, leaky seams, logic only testable past its interface), with an example path for each.
2. **Grill.** Call the Skill tool with "grilling" and grill the user over the survey a round at a time, each question with your recommended answer drawn from the survey. The tree to cover:
   - Is the map right? Correct anything the survey got wrong before building on it.
   - Which module is properly built, the one new code should copy? Offer the exemplar candidates; the user may name a different one. Ask what makes it the model, in their words.
   - For each recurring practice, and for each split where the codebase does the same thing two ways: keep it, or stop it? For each one stopped, what replaces it, and should existing code be migrated or simply not copied?
   - Where does new code go, and where do its tests sit?
   Stop when every practice the survey found is either kept, stopped, or explicitly left open. Record open ones as open; don't invent a rule the team hasn't agreed.
3. **Draft** `docs/agents/architecture.md` from the [architecture.md](./architecture.md) seed template. Point at paths rather than describing code, so the doc doesn't rot; keep each practice to a line concrete enough to check in a diff. It goes into the step 3 review with the other drafts.

A rule the user settled with a load-bearing, hard-to-reverse reason may also deserve an ADR. Offer one only then, by calling the Skill tool with "domain-modeling"; most rules belong in the architecture doc alone.

### 3. Confirm and edit

Show the user a draft of:

- The `## Agent skills` block to add to whichever of `CLAUDE.md` / `AGENTS.md` is being edited (see step 4 for selection rules)
- The contents of `docs/agents/issue-tracker.md`, `docs/agents/domain.md`, `docs/agents/triage-labels.md` (only when `triage` is installed), and `docs/agents/architecture.md` (only when Section D wrote a new draft)

Let them edit before writing.

### 4. Write

**Pick the file to edit:**

- If `CLAUDE.md` exists, edit it.
- Else if `AGENTS.md` exists, edit it.
- If neither exists, ask the user which one to create; don't pick for them.

Never create `AGENTS.md` when `CLAUDE.md` already exists (or vice versa); always edit the one that's already there.

If an `## Agent skills` block already exists in the chosen file, update its contents in-place rather than appending a duplicate. Don't overwrite user edits to the surrounding sections.

The block:

```markdown
## Agent skills

### Issue tracker

[one-line summary of where issues are tracked]. See `docs/agents/issue-tracker.md`.

### Triage labels

[one-line summary of the label vocabulary]. See `docs/agents/triage-labels.md`.

### Domain docs

[one-line summary of layout: "single-context" or "multi-context"]. See `docs/agents/domain.md`.

### Architecture

[one-line summary naming the exemplar module(s)]. Read `docs/agents/architecture.md` before designing, writing, or reviewing code.
```

Include the `### Triage labels` sub-block, and write `docs/agents/triage-labels.md`, only when `triage` is installed and Section B ran. When it isn't, both are omitted. Likewise include the `### Architecture` sub-block only when `docs/agents/architecture.md` exists or Section D drafted it.

When Section B ran on GitHub or GitLab, create each configured label the tracker lacks (`gh label create` / `glab label create`).

Then write the docs files using the seed templates in this skill folder as a starting point:

- [issue-tracker-github.md](./issue-tracker-github.md): GitHub issue tracker
- [issue-tracker-gitlab.md](./issue-tracker-gitlab.md): GitLab issue tracker
- [issue-tracker-local.md](./issue-tracker-local.md): local-markdown issue tracker
- [triage-labels.md](./triage-labels.md): label mapping (only if `triage` is installed)
- [domain.md](./domain.md): domain doc consumer rules + layout
- [architecture.md](./architecture.md): architecture doc consumer rules + structure (only if Section D drafted it)

For "other" issue trackers, write `docs/agents/issue-tracker.md` from scratch using the user's description.

### 5. Done

Tell the user the setup is complete and which engineering skills will now read from these files. Mention they can edit `docs/agents/*.md` directly later; re-running this skill is only necessary if they want to switch issue trackers, re-survey the architecture after it has moved on, or restart from scratch.
