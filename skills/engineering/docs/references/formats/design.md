# Design format — `DESIGN.md`

The project's **visual system and UI discipline**, written for fast scanning so it neither drifts from code nor turns into a dense wall of prose. Only for projects with a UI or visual identity; a library, CLI, or backend doesn't need one.

Code holds exact token values, low-level CSS properties, and component definitions. `DESIGN.md` points to those live files and organizes cross-screen visual rules by dimension, keeping each bullet to **one rule in 1–2 short sentences** (never stitch multiple topics together with semicolons to save line count).

## Sections

Use only the sections and subheadings the project needs:

- **代码真源与门禁 / Source of truth & gates** — a compact two-column table (`职责 / Role` | `唯一入口 / Entrypoint`) pointing to the theme/token stylesheet(s) (`@theme` / `globals.css`), material or font stylesheets, UI primitive directory (`components/ui/`), single icon entrypoint, and static UI verification command (e.g. `pnpm ui:verify`). **Point, don't inventory**: once a file or gate is linked here, don't list its internal CSS class names, OpenType flags, or linter checks in parentheses. (In a brand-new repo before any stylesheet exists, note the chosen base palette and scales briefly, then replace them with file pointers once the theme file lands.)
- **总体原则 / Core principles** — 3–5 one-sentence product-wide visual invariants: overall mood, content-vs-chrome priority, and subtraction rules (e.g. whitespace and `·` separators instead of nested borders and explanatory subtitles). Keep dimension-specific specs under _Visual dimensions_ below.
- **视觉维度 / Visual dimensions** — group detailed rules under `###` subheadings so each topic is easy to locate (omit unused subheadings):
  - `### 色彩与材质 / Color & surfaces` — light/dark policy, canvas and foreground roles, contrast floor, surface/material treatment, action emphasis tiers.
  - `### 排版 / Typography` — font roles, allowed size and weight tiers, numeric/CJK rules (`tabular-nums`, letter-spacing).
  - `### 几何与图标 / Geometry & icons` — corner-radius tiers (e.g. capsule chrome vs. concentric canvas radii), icon family/weights/size tiers, button icon restraint.
  - `### 交互与无障碍 / Interaction & accessibility` — `:focus-visible` ring conventions, motion restraint, `prefers-reduced-motion` / `prefers-reduced-transparency` behavior.
- **顶层版式 / Layout shells** — a compact table of the 2–4 top-level page shells (`场景 / Archetype` | `版式约定 / Layout` | `入口 / Shell`), one concise sentence per cell with no revision history. Stop at top-level shells; do not catalog every feature page or dialog.
- **(可选) 平台窗口差异 / Platform chrome** — visual and window-chrome differences across targets only (titlebar inset, caption-button clearance, menubar/tray icon appearance).

## Source

The maintainer's stated visual decisions and the live theme/primitive files in the repository. Never invent aesthetic rules or positioning the maintainer didn't set; omit or ask about unsupported claims. When a rule can be checked mechanically (banning arbitrary font sizes, raw hex values, or direct icon-library imports), prefer enforcing it in a static gate script and linking that command under _Source of truth & gates_ rather than stacking micro-rules in prose.

## Boundary

- **One rule per bullet, no prose walls.** Keep each bullet to one concept in 1–2 sentences; never pack unrelated rules into semicolon-chained paragraphs or parenthetical dumps.
- **No duplicated token tables, CSS property dumps, or component inventories.** Restating hex tables, pixel maps, internal utility lists, or every feature component creates a second source of truth that drifts from CSS and TypeScript.
- **Global rules only; single-component exceptions live in code.** An optical tweak or OS-companion exception that applies to one specific component belongs in a comment inside that component's source file, not in `DESIGN.md`.
- **Clean present state, no inline decision citations.** Edit in place; do not sprinkle `[D-YYYYMMDD-NN]` / ADR links across prose sentences or append migration history ("removed X in favor of Y"). Trade-off rationale and history belong in `docs/adr/`.
- **Visual identity and window chrome only.** Feature interaction rules, state thresholds, menu items, and window close / Dock / tray persistence behavior belong in `specs/`; build pipelines, bundler plugins, and module dependency layers belong in `ARCHITECTURE.md`; deferred ideas belong in `ROADMAP.md`.
