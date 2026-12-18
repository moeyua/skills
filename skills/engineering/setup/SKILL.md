---
name: setup
description: "Initialize or realign a project for these skills: audit and reshape long-lived docs, clean up CLAUDE.md and AGENTS.md (including ## Skills), and align RELEASE.md with CI."
disable-model-invocation: true
---

# Setup

Three parts covering both first-time onboarding and drift correction (when these skills evolve or a project drifts off course). Run all three unless the user names a narrower target (such as `/setup docs`, `/setup DESIGN.md`, `/setup AGENTS.md`, or `/setup release`). Each part looks first, shows the user what it found and what it proposes, and writes only after they agree.

Run the `explore` skill first if you haven't explored this project in this session.

## 1. Project docs

For each kind of doc in the `docs` skill's catalog except RELEASE (part 3 covers it)—or just the doc the user named—decide one of:

- **Fine**: matches its current `docs` format, keeps a clean boundary (no content belonging to another doc, no cross-doc duplication), carries no migration history or prose-wall sediment, and agrees with the live codebase (paths, commands, structure). Leave it untouched.
- **Reshape**: exists, but lags behind the current format, mixes in other docs' concerns, accumulated sediment, or contradicts the code:
  - **Route and deduplicate**: propose moving misplaced facts to the doc that owns them (behavior to `specs/`, structure and build pipelines to `ARCHITECTURE.md`, visual identity to `DESIGN.md`, deferred work to `ROADMAP.md`, decision records or standalone `DECISIONS.md` entries into `docs/adr/` after asking which decisions to record as ADRs). Deduplicate facts already covered in the target doc; drop no uncovered true statement silently.
  - **Clear sediment**: rewrite in place to current truth—strip migration logs ("removed X in favor of Y"), semicolon-packed prose walls, and copied token or component inventories that duplicate live code.
  - **Surface doc-vs-code conflicts**: when a doc contradicts live code, report both sides and ask whether the doc is stale (update the doc) or the code drifted off-spec (keep the rule and list the code drift in the report instead of overwriting good rules with drifted code).
- **Write**: missing, and the project clearly needs it (an ARCHITECTURE for anything non-trivial, a DESIGN for a UI project, a GLOSSARY once there are domain terms). Draft what the code can establish; ask the user for product intent, visual positioning, rationale, and future plans rather than guessing.
- **Skip**: missing, and the project doesn't need it (no DESIGN for a CLI, no ROADMAP with nothing deferred).

Show one line per kind of doc checked with its verdict and a concrete one-line reason. After the user agrees, do the work.

## 2. CLAUDE.md and AGENTS.md

The `## Skills` section of `CLAUDE.md` and `AGENTS.md` is the one place a project's skill settings are listed. Each line is either a short setting or a pointer to the file that holds a larger one. The skills read it before guessing.

```markdown
## Skills

- Plans: local `plans/` | GitHub issues | both
- Release rules: `RELEASE.md`
- Coding standards: `CONTRIBUTING.md` | none documented
```

- **Plans**: ask where the `plan` skill should put plans (or confirm the existing setting). Recommend local unless the project already tracks work in issues.
- **Release rules**: the file part 3 maintains, normally `RELEASE.md`.
- **Coding standards**: list the files that say how code here should be written (`CONTRIBUTING.md`, `CODING_STANDARDS.md`, a style guide), confirm every listed file exists, or write "none documented" if none exist; don't invent a standards doc.

Audit the rest of `CLAUDE.md` and `AGENTS.md` for drift at the same time:

- Flag stale commands, dead file paths, or unintended divergence between `CLAUDE.md` and `AGENTS.md`.
- Flag passages that duplicate `ARCHITECTURE.md`, `DESIGN.md`, or `RELEASE.md`, and propose replacing the duplicate prose with a short pointer (or letting the owning doc hold it). Never delete rules the user wrote without their explicit agreement.

Write into both files (create whichever is missing). If one just imports the other (for example `@AGENTS.md`), write it once in the imported file. Keep lines the user added; a new setting another skill needs goes here as one more line.

## 3. RELEASE.md

`implement` pushes and `release` cuts versions only the way `RELEASE.md` says, so every project that pushes changes gets one, even one that never ships versions (its versions section then says so).

- When `RELEASE.md` already exists, audit it against the live `.github/workflows/*`, manifest scripts, and branch protection: flag any check command, landing rule, tag format, or workflow trigger where `RELEASE.md` and actual CI or repo settings disagree, and propose aligning whichever side drifted.
- If it's missing, out of date, or the user asks to connect releases to CI, follow [references/release.md](references/release.md).

## Report

One line per part run: what was already fine, what was reshaped or fixed, any code drift spotted against documented rules, and what's still waiting on the user.
