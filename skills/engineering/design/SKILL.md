---
name: design
description: "Critique existing UI (screenshots, live pages, Figma frames, frontend code) or guide building and refining interfaces against project visual tokens and a 10-lens design baseline. Use when reviewing UI quality, designing or styling a screen or component, or fixing generic AI-looking UI."
---

# Design

Two branches sharing one 10-lens visual baseline: **Critique** (evaluating an existing screen without jumping straight into code edits) and **Build** (creating or refining UI in code). Reply in the user's language.

## 1. Ground in the project's visual system

Before critiquing or writing UI inside a repository, check for `DESIGN.md`:

- **`DESIGN.md` exists**:
  - Read it first, then inspect the live code files it points to—or, if an older `DESIGN.md` lacks file pointers, locate the repo's theme/token stylesheets (`@theme`, `globals.css`, CSS variables), UI primitive directory (`components/ui/`), single icon entrypoint, and any static UI verification script yourself.
  - Documented project rules and live code tokens override the generic baseline below whenever they conflict. When hardcoded values or class names in `DESIGN.md` contradict the live code, report both and ask the user which is authoritative instead of trusting a drifted doc.
  - If `DESIGN.md` deviates from the `docs` skill's thin format (semicolon-packed prose walls without dimension subheadings, copied token/CSS-property dumps, feature component inventories, single-component exceptions, inline decision citations, business behavior, or migration history), finish the requested UI task without adding more bloat to it, then note the drift in one line and offer to reshape `DESIGN.md` (or run `/setup` to route misplaced content into `specs/`, `ARCHITECTURE.md`, and `docs/adr/`).
- **`DESIGN.md` is missing**:
  - Inside a UI repository, ask the user whether to create a thin `DESIGN.md` (following the `docs` skill's `DESIGN.md` format: code-entrypoint table + core principles + dimension subheadings + top-level layout shells, one rule per short bullet, never copied token tables or feature behavior). If they decline or defer, inspect the repo's existing theme stylesheets and UI primitives directly and proceed without blocking.
  - For a standalone external screenshot or URL outside a UI repository, skip asking about `DESIGN.md`.

## 2. Take the branch that fits the request

### Critique (screenshots, live pages, Figma frames, or existing UI code)

Hold back code edits until the user responds and directs what to change.

- **Only what is observable.** Label claims honestly: token usage, pixel values, and contrast ratios read from source or live DOM are **measured**; values judged from a raster screenshot are **estimates** (state assumed viewport scale, such as `~1440px desktop 1x` or `~390px mobile 3x`, and write `looks below 4.5:1 (estimate)`).
- **Separate facts from judgement calls.** State clear breaches of `DESIGN.md` or the baseline plainly along with what they cost the user; frame genuine trade-offs as pointed questions.
- **Rank by leverage.** Scan all 10 lenses silently and surface only what most improves the next iteration, starting with anything that blocks reading or acting.

On a first pass, use this structure (omit any section with nothing worth saying; at most **5 facts** and **3 questions**):

```markdown
### Screen job

[One line: who this screen serves, its single primary job, and its primary action. Invite correction if your read is off.]

### What's off

- [Observable issue and what it costs the user — measured or estimate.] `[Lens]`

### Questions to push it

1. [Specific trade-off question that makes the user re-examine a choice.] `[Lens]`

### Next 10-minute experiment

[One small, concrete change worth trying right away.]

### Holding up well

[One specific strength and why it works — include only when genuinely earned.]
```

On follow-up answers or revised versions, drop the template: reply in a few short paragraphs noting what improved (and which lens it serves), what still drags, and one next-layer question.

### Build (creating or modifying screens and components)

1. **Align skeleton before styling.** Before writing UI code, state in 2–3 lines: (a) the screen's single primary job and action hierarchy, (b) which existing layout shell and UI primitives from the codebase you will reuse, and (c) which existing typography, surface, and accent tokens apply. Reuse project primitives and semantic classes; never introduce raw hex colors, arbitrary font-size utilities, one-off border radii, or direct icon-library imports that bypass the project's icon entrypoint.
2. **Design real states, not happy-path demos.** Cover empty, loading, error, partial, and long-text/dense-data overflow states alongside the default view. Give every empty, blocked, or error state a clear action forward, and verify layout resilience against uneven, realistic strings rather than uniform placeholder words.
3. **Audit and verify the real result.**
   - Check your change against `DESIGN.md` and all 10 lenses below, stripping decorative clutter that fails `[Restraint & Anti-Slop]`.
   - Run the project's static UI gate (if one exists) alongside typecheck and lint. When a codebase has no UI gate and you see recurring mechanical escapes (arbitrary utilities, raw colors, bypassed primitive imports), suggest codifying the rule in a static check script rather than appending micro-rules to `DESIGN.md`.
   - Open and inspect the rendered UI in a browser when runnable (checking target viewports and `prefers-reduced-motion`); if live rendering isn't possible, state plainly that visual checks were inferred from source.

## 3. Design baseline (10 lenses)

Project rules in `DESIGN.md` override any conflicting default below. Tag findings and self-checks with the lens name.

- **`[Intent & Hierarchy]`**: One screen, one primary job, one unmistakable primary action (peer-metric dashboards may need zero primary CTA). Build hierarchy through position, whitespace, contrast, and surface tint rather than inflating font sizes everywhere; the screen's purpose should still read clearly with color and effects stripped back.
- **`[Typography]`**: Use **3 font sizes or fewer** per screen or section (add a 4th only when dense multi-tier data truly requires it); differentiate roles with weight, contrast, spacing, and alignment before adding another size. Keep reading measure comfortable (~45–75 Latin chars or ~22–38 CJK chars), apply `tabular-nums` to counts, prices, versions, and timestamps, and style each text role (title, body, label, value, action, metadata) identically across the product.
- **`[Layout & Spacing]`**: Align edges to an explicit or implicit column grid so lines of continuation connect related sections. Keep spacing tighter within a group than between groups. Separate regions in strict order—**whitespace first, subtle surface tint second, hairline border last**—and eliminate box-inside-box nested cards.
- **`[Color & Contrast]`**: Separate structural neutrals (surfaces, body copy, dividers) strictly from interactive accents (links, primary actions, active states); never reuse an interactive accent hue for static decoration. Anchor product UI on one coherent neutral ramp (matched warm or cool) reserving extra hues for semantic status (success, warning, danger). Meet **≥ 4.5:1** contrast for body, helper, and placeholder text, **≥ 3:1** for large text (≥ 24px or ≥ 18.7px bold), essential icons, and control borders, and **~1.1–1.5:1** for quiet dividers.
- **`[Affordance & States]`**: Save the highest-contrast fill for the single next step; cap actions at 2–3 tiers whose visual weight matches consequence, isolating destructive actions clearly. Make interactive elements look clickable/tappable and static elements look static. Cover `default`, `hover`, `focus-visible`, `active`, `disabled`, `loading`, and `error` states with clear progress and outcome feedback.
- **`[Copy & Real Content]`**: Let copy carry structure: headings name the subject or outcome (cut filler taglines and explanatory subtitles that narrate an obvious UI), buttons lead with specific verbs (never vague "OK" or "Submit"), helper text explains _why_, and placeholders never repeat labels. Hold up under long names, translated strings, empty fields, dense tables, and pure-white, pure-black, or missing dynamic media.
- **`[Precision & Visuals]`**: Eliminate 1–2px near-misses and one-off paddings or radii; nest concentric corners (`outer radius = inner radius + padding`). Optically adjust elements whose geometric center looks off (play triangles in circles, icon-plus-label padding). Keep icons in one family, stroke weight, and size scale—prefer a plain text label whenever an icon isn't faster to parse than a word—and align shadows/highlights to one top light source.
- **`[Motion]`**: Animate only to clarify state transitions, causality, or spatial origin and destination. Keep task-flow transitions brisk and quiet (~120–220ms), save expressive motion for signature moments, and keep every flow instant and intelligible under `prefers-reduced-motion: reduce`.
- **`[Platform & Accessibility]`**: Respect the target platform's navigation placement, window chrome, and native interaction patterns (desktop web, macOS/Windows desktop app, mobile app, mini-program) so nothing basic has to be relearned. Never rely on color alone to signal state (must read in greyscale via label, icon, or shape), and keep hit targets **≥ 24×24 CSS px** (**≥ 44×44 CSS px** on touch screens).
- **`[Restraint & Anti-Slop]`**: Subtract before adding; every border, shadow, blur, badge, or gradient needs a clear job. Reject generic AI-generated UI tells: unmotivated purple/neon gradients and glowing glassmorphism, uppercase monospace eyebrow labels above every heading, colored left-accent borders on rounded cards, stacked multi-border containers, decorative emojis or redundant icons on ordinary text buttons, and uniform pills/badges scattered across every item.
