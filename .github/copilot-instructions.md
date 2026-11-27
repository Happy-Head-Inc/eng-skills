# Copilot instructions

This repo is a collection of agent skills (Markdown `SKILL.md` files plus small supporting docs and scripts), shipped as the `mattpocock-skills` plugin. There is no application code. `CLAUDE.md` is the canonical rules file (`AGENTS.md` just points to it); this file summarises it. Read `GLOSSARY.md` for the repo's vocabulary and `SCOPE.md` for what belongs here.

## Commands

- `npm ci` then `npm run check-frontmatter`: parses every `SKILL.md` frontmatter with the same `yaml` parser the `skills` installer uses (strict, unique keys, non-empty `name` and `description`). This is the only CI check. It fails on native Windows (the script resolves the root via `URL.pathname`), so run it under WSL or Linux. Quote any frontmatter value containing `: ` or starting with a YAML indicator character.
- `npm run check-plugin-version`: verifies `.claude-plugin/plugin.json`'s version matches `package.json`.
- `claude plugin validate . --strict`: run after touching `.claude-plugin/plugin.json` or `.claude-plugin/marketplace.json`.
- `scripts/link-skills.sh`: symlinks every skill outside `deprecated/` and `misc/` into `~/.claude/skills` and `~/.agents/skills`. Re-run after adding, removing, or renaming a skill.
- `scripts/list-skills.sh`: lists every `SKILL.md`.

## Releases

Versioning uses Changesets. Any user-visible skill change needs a changeset in `.changeset/` (package name `"mattpocock-skills"`, usually `patch`, one plain sentence naming the skill in backticks). On `main`, the release workflow runs `npm run version` (`changeset version` plus `scripts/sync-plugin-version.mjs`), so never bump versions in `package.json` or `plugin.json` by hand.

## Architecture: buckets and the files that must stay in sync

Skills live in `skills/<bucket>/<skill-name>/SKILL.md`, each with an `agents/openai.yaml` beside it (Codex UI metadata: `interface.display_name`, `interface.short_description`). Buckets:

- `engineering/` and `productivity/` are **promoted**.
- `misc/` (rarely used), `in-progress/` (public beta, not in the plugin), `deprecated/` are **not promoted**.

Adding, renaming, moving, removing, or changing the behaviour of a skill touches several files at once:

| Location | Promoted skills | Non-promoted skills |
| --- | --- | --- |
| Top-level `README.md` (name linked to its `SKILL.md`) | Required, grouped into **User-invoked** / **Model-invoked** | Must not appear |
| `.claude-plugin/plugin.json` `skills` array | Required | Must not appear |
| Bucket `README.md` (one-line description, name linked to `SKILL.md`) | Required, grouped User/Model-invoked | Required, flat list (`misc/`, `in-progress/`) |
| `docs/<bucket>/<skill-name>.md` docs page | Required, follow `.agents/writing-docs.md` | None |
| `skills/engineering/ask-matt/SKILL.md` router | Update whenever a user-reachable skill is added, renamed, removed, or changes how it fits the flows | Same |

Docs pages are published at `https://aihero.dev/skills-<skill-name>`: no H1, every link absolute (other skills as `https://aihero.dev/skills-<name>`, repo files as full `https://github.com/mattpocock/skills/...` URLs), no install commands. A finished page has **What it does**, **When to reach for it**, **Common questions**, and **It's working if**. A renamed skill moves its docs file; a promoted skill removed outright keeps its page with a `> **Archived.** ...` notice.

Install commands anywhere are copied verbatim from `.agents/install-block.md`.

## Invocation conventions (`.agents/invocation.md`)

- **User-invoked**: `disable-model-invocation: true` in `SKILL.md` frontmatter **and** `policy.allow_implicit_invocation: false` in `agents/openai.yaml`. Keep both in sync. Description is a short human-facing summary with no trigger lists.
- **Model-invoked** (default): omit both. Description is model-facing with rich trigger phrasing ("Use when the user...").
- A skill invokes another by an explicit instruction to call the Skill tool, one skill per call: `Call the Skill tool with "grilling"`. Not `../other-skill/FILE.md` links and not bare `/skill` mentions. Shared reference docs live inside the skill that owns them.
- A user-invoked skill can never be called by another skill. When one is a precondition, tell the user to run it (e.g. "tell the user to run `/setup-happyhead-skills`").
- Router prose (`ask-matt`, bucket `README.md`s) keeps `/skill`-style names as plain labels.
- Only hard-dependency skills (`to-tickets`, `to-spec`, `triage`) carry the explicit `/setup-happyhead-skills` pointer; soft-dependency skills refer to the glossary and ADRs in vague prose (ADR 0001).
- Every skill that dispatches a subagent must say to start it with a fresh context window.

## Prose rules

- No em-dashes anywhere (skills, docs, READMEs, CHANGELOG, ADRs, changesets, code comments). Rewrite the sentence with a comma, colon, period, parentheses, or conjunction; never blindly substitute the character.
- Use `GLOSSARY.md` terms and respect its `_Avoid_` lists (e.g. "issue", not "ticket").
- Decisions are recorded as ADRs in `.agents/adr/`; rejected directions are recorded in `.out-of-scope/`. Check both before proposing structural changes.

## Issues

Issues are judged against `SCOPE.md`; triage labels use the canonical names in `docs/agents/triage-labels.md`. Pull requests are collaborators only.
