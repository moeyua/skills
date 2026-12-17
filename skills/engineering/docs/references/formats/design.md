# Design format — `DESIGN.md`

The project's **visual system and UI discipline**, kept thin (aim for under 80 lines) so it neither drifts from code nor bloats agent context. Only for projects with a UI or visual identity; a library, CLI, or backend doesn't need one.

Code holds exact token values and component definitions. `DESIGN.md` points to those live files and records what code alone doesn't express: visual intent, scale limits, top-level layout shells, and visual bans.

## Sections

Use only the sections the project needs:

- **代码真源与门禁 / Source of truth & gates** — file paths to the canonical theme/token stylesheet(s) (e.g. `@theme` / `globals.css`), UI primitive directory (`components/ui/`), single icon entrypoint, and any static UI verification command (e.g. `pnpm ui:verify`, Stylelint). Point to the files; never copy hex tables, spacing maps, or YAML token blocks once code exists. (Before any stylesheet exists in a brand-new project, note only the chosen base palette and scales briefly, then replace them with file pointers as soon as the theme file lands.)
- **视觉原则 / Visual principles** — visual positioning, mood, and cross-screen invariants: color roles (structural neutrals vs. interactive accents, light/dark policy), typography scale limits and numeric/CJK rules, spatial and surface hierarchy (whitespace and surface tint before borders), radius/material rules, icon and motion restraint.
- **顶层版式模式 / Layout shells** — the 2–4 top-level page shells or layout archetypes, when each applies, and which shell component implements it. Stop at top-level shells; do not catalog every feature page or dialog.
- **(可选) 平台差异与视觉禁令 / Platform differences & Do's/Don'ts** — visual or window-chrome differences across targets (macOS vs. Windows, desktop vs. mobile/mini-program) and explicit visual bans (e.g. no nested bordered cards, no decorative icons on text buttons, no arbitrary CSS utility escapes).

## Source

The maintainer's stated visual decisions and the live theme/primitive files in the repository. Never invent aesthetic rules or positioning the maintainer didn't set; omit or ask about unsupported claims. When a rule can be checked mechanically (banning arbitrary font sizes, raw hex values, or direct icon-library imports), prefer enforcing it in a static gate script and linking that command under _Source of truth & gates_ rather than stacking micro-rules in prose.

## Boundary

- **No duplicated token tables or component inventories.** Restating hex values, pixel scales, or a full list of feature components creates a second source of truth that drifts from CSS and TypeScript.
- **Visual identity and top-level layout shells only.** Feature-specific interaction rules, state thresholds, menu contents, and window lifecycle behavior belong in `specs/`.
- **Not technical architecture or build pipelines.** Bundler plugins, hook internals, and module dependency layers belong in `ARCHITECTURE.md`.
- **Current state only.** Edit in place; never append migration history ("removed X in favor of Y") or decision logs—why a trade-off was made belongs in an ADR (`docs/adr/`). Deferred design ideas belong in `ROADMAP.md`.
